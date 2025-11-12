## 요약 (Summary)

- ViewModel 내에 액티비티 or 프레그먼트에서 호출되는 생명주기 패턴에 따라서 호출해야 하는 부분을 간단하게 사용할수 있도록 합니다.

## 배경 (Background)

- 액티비티나 프레그먼트에 동작하는 생명주기의 따라서 비즈니스 로직을 수행해야하는 경우가 많습니다. 예를 들면 onStop → onResume 왔을때 또는 startActivityResult 를 호출후 이전 페이지로 돌아왔을때 처리 등등 MVVM 패턴에서 어쩔수 없이 액티비티나 프레그먼트쪽에 로직을 처리해야 하는 부분들이 있습니다. 하지만 이렇게 되면 점점 비즈니스 로직은 액티비티와 ViewModel 2군데에서 관리해야 하는 경우가 생깁니다.
- 정말 특정 경우일때 빼고는 웬만해서는 액티비티에 코드를 ‘0’를 만들기 위해 고민을 했습니다.
- 또한, appcompat v1.3.0 이후로 onActivityResult 과 onPermissionResult API 가 전면 수정 되면서 그 내용과 함께 처리 해보려고 합니다..

## 학습한 내용 정리

- 처음에는 RxLifecycle로 처리 했습니다. 아래처럼 oprator fun 을 이용해서 Activity or Fragment 에 각각 생명 주기에 맞게 onInit, onVisible 함수를 호출해서 viewModel init 하는 부분에서 알맞게 처리를 하려고 했지만.. 사실 ViewModel 에서 init 을 한다는 거는 ViewModel 이 inject 할때 한다는 뜻과 같아서 해당 방식을 지우고 다른 방법으로 접근 했습니다.

```kotlin
ex.)
@Deprecated(message = "ViewModel 에서 Annotation 으로 처리하는것으로 변경했습니다.")
class LifecycleController : RxLifecycleDelegate {
    private val observers = mutableListOf<LifecycleObserver>()
    private var state: LifecycleState = LifecycleState.Unknown
    override fun LifecycleObserver.unaryPlus() {
        this@LifecycleController += this
    }
}
```

### Activity or Fragment Lifecycle

---

- Annotation Class 사용자가 원하는 생명주기에 함수를 여러개로 작은 단위로 함수를 만들어서 관리 할수 있게 구현해봤습니다.

```kotlin
ViewModel.kt
@OnResumed
fun checkLogin(){
	// Do Something..
}

@OnResumed
fun refreshCart(){
	// Do Something..
}
```

- Activity 와 Fragment 생명주기에 따라서 호출되는 Annotation Class 정의
    - OnCraeted
        - Activity or Fragment 에서 `onCreate` 상태인 경우 `onDestroy` → `onCreate` 일때도 호출
    - onResumed
        - Activity or Fragment 에서 처음 `onCreate` → `onResume` 이후 Return to `onResume` 되는 경우
    - onStop
        - Activity or Fragment 에서 onStop 이 되는 경우
    - onViewCreated
        - Fragment 에서 `onViewCreated` 이 되는 경우 (주로 ViewModel 에서 로직을 처음 수행할때 사용)
    - onFragmentShown
        - Fragment 에서 `onHiddenChanged` hidden = false 이되는 경우 (Fragment 가 hidden or show 할때 `onHiddenChanged` 를 호출함)
- BaseActivity 와 BaseFragment 생명주기에 따라 Annotation 이 추가 되어 있는 함수를 호출하게 되는데 좀더 빠르게 처리 하기위해 ReactiveX 를 이용해서 처리했습니다.

```kotlin
BaseViewModel.kt

// legacy
inline fun <reified T : Annotation> performLifecycle() {
	javaClass.methods.forEach { method ->
	  if (method.isAnnotationPresent(T::class.java)) {
	    runCatching {
	      method.invoke(this)
      }
   }
 }
}

// new
inline fun <reified T : Annotation> performLifecycleRx(): Disposable {
	return Flowable.fromIterable(javaClass.methods.toList())
	  .filter { it.isAnnotationPresent(T::class.java) }
	  .subscribeOn(Schedulers.io())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe({
	    it.invoke(this)
     }, {
	     Timber.e("PerformLifecycleRx Error $it")
	   })
}

ex.)
viewModel.runCatching {
	 addDisposable(performLifecycleRx<OnCreated>())
}
```

### ActivityResult or PermissionResult

---

- AndroidX AppCompat 1.3.0 이후 onActivityResult 와 onPermissionResult API 가 전면 수정이 되었습니다..
(느낌상 작은 단위로 콜백을 받도록 바뀐거 같다는 생각이 들었습니다..) 😭😭😭
- 간단하게 주요 함수와 클래스들 보여드리겠습니다.

```kotlin
@Target(AnnotationTarget.FUNCTION)
@Retention(AnnotationRetention.RUNTIME)
annotation class OnActivityResult(val requestCode: Int)

@Target(AnnotationTarget.FUNCTION)
@Retention(AnnotationRetention.RUNTIME)
annotation class OnPermissionResult(val permissions: Array<String>)

@OnActivityResult(200)
fun onActivity200(data: Bundle?) {
	// Do Something.. 
}

// MovePageEvent Data Model
data class MovePageEvent(
    val target: Class<out FragmentActivity>,
    val bundle: Bundle = Bundle(),
    val flags: Int? = null,
    val requestCode: Int? = null
)

// BaseActivity.kt
startActivityResult.observe(this@BaseActivity) { entity ->
entity.requestCode?.let { code ->
	activityResult.launch(
	Intent(
		this@BaseActivity,
    entity.target
  ).apply {
	  entity.flags?.let { flags = it }
    entity.bundle.putInt(BaseViewModel.REQ_CODE, code)
    putExtras(entity.bundle)
   })
  }
}

// Activity Result Impl
fun performActivityResultRx(code: Int, data: Bundle?) {
        Flowable.fromIterable(javaClass.methods.toList())
            .filter { it.isAnnotationPresent(OnActivityResult::class.java) }
            .subscribeOn(Schedulers.io())
            .observeOn(AndroidSchedulers.mainThread())
            .subscribe({ method ->
                method.getAnnotation(OnActivityResult::class.java)?.let { annotation ->
                    // RequestCode 와 같은 함수만 호출
                    if (annotation.requestCode == code) {
                        method.invoke(this, data)
                    }
                }
            }, {
                Timber.e("performActivityResultRx Error $it")
            }).addTo(compositeDisposable)
    }

// Permission Result Impl
fun performPermissionResultRx(resultPermissionMap: Map<String, Boolean>) {
        Flowable.fromIterable(javaClass.methods.toList())
            .filter { it.isAnnotationPresent(OnPermissionResult::class.java) }
            .map { method ->
                return@map method.getAnnotation(OnPermissionResult::class.java)?.let {
                    method to it
                } ?: run {
                    throw NullPointerException("Annotation is Null")
                }
            }
            .map { pair ->
                val map = ConcurrentHashMap<String, Boolean>()
                pair.second.permissions.forEach { permission ->
                    resultPermissionMap[permission]?.let { isGranted ->
                        map[permission] = isGranted
                    }
                }
                if (map.size > 0) {
                    return@map pair.first to map
                } else {
                    throw NullPointerException("Map is Null")
                }
            }
            .subscribeOn(Schedulers.computation())
            .observeOn(AndroidSchedulers.mainThread())
            .subscribe({ pair ->
                pair.first.invoke(this, pair.second)
            }, {

            })

    }
```

- 간략히 설명을 드리면 onActivityResult 에서 사용되는 Request Code 값은 OnActivityResult → requestCode 값으로 인식하면 되겠습니다. 특정 ViewModel 에서 onActivityResult 의 코드 값을 받고 싶다면 아래와 같이 사용하면 되겠습니다.

```kotlin
@OnActivityResult(200)
fun onActivity200(data: Bundle?) {
	// Do Something.. 
}
```

- 권한도 마찬가지로 동작 하게 됩니다. 아래처럼 사용하면 되겠습니다.

```kotlin
@OnPermissionResult([Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.CAMERA])
fun onPermissionResult1(map: Map<String, Boolean>) {
// key -> 해당 권한 String, value -> 승인 여부
	Timber.d("Permission1 Map $map")
}
```

### 마무리

---

- 제가 지금까지 개발하면서 예전에는 4년전까지는 onActivityResult or onPermissionResult 에 대허서 중요도가 높았습니다. 예를 들면 비로그인 → 로그인 했을때 갱신 처리를 진행 할때 onActivityResult 를 이용해서 로그인 성공 유무에 따라서 처리를 합니다. 하지만, 요새? 라고 하기엔 좀 나온지 꽤된 라이브러리인 ReactiveX 와 ViewModel 를 이용해서 알맞게 처리 할수 있습니다. onPermissionResult 같은 경우에도 Activity 나 Fragment 에서 바로 콜백 받을수 있는 제 라이브러리도 있어서 점점 중요도가 떨어지는거 같습니다만.. 제가 일하고 있는 곳 말고 다른 서비스에서는 중요할수 있기 때문에 한번 고민해보고 만들어 보았습니다.. 잘못된 정보나 피드백 환영입니다. 긴글 읽어주셔서 고맙습니다.

## 회고

- 우선 2021 드로이드나이츠에서 유명하신 정승욱님이 발표한 액티비티 코드 제로라는 세션을 보고 저렇게 하면 좋겠다 라는 생각이 들어서 Annotation 클래스에 대해서 공부를 하고 구현을 해보았습니다...만,막상 Lifecycle 은 차라리 Annotation 으로 하지 말고 그냥 open 함수를 하는게 좀더 빠르지 않을까...? 라는 생각을 가지게 되었습니다. 그래서 이번 글 끝내고 open 함수로 변경해야 겠다는 생각을 가지게 되었습니다.
- startActivityResult 에 대한 처리를 viewModel 에서만 할수 있게 되어 있는데 이렇게 되면 뎁스가 많은 RecyclerView 환경에서 viewModel 를 추적해면서 사용하기에는 문제가 있다는것을 감지 했습니다. 이것도 역시 다음 시간에 한번 고민을 해봐야 겠다는 생각이 들었습니다..
- 요번 시간을 가지면서 귀찮지만(?) BaseViewModel, BaseFragment, BaseActivity 를 만들어 봤는데 뭔가 깔끔해 보이지 않아 요번 시간에 배운 Annotation Class 지식을 토대로 한번 리펙토링을 진행해보려고 합니다..

## 앞으로 할일

- BaseFragment, BaseActivity → Annotation 으로 여러개 제네릭 최소화 하기
- MVVM Lifecycle Annotation 으로 되어 있는거 그냥 함수로 바꾸기 (오히려 작은 단위로 하는게 더 안좋아보이고 느릴수 있다는 생각이 듦)

## 참고

- [드로이드나이츠 2021-액티비티 코드 제로](https://www.youtube.com/watch?v=lkrEfYO54xU)