## 요약 (Summary)

- MVVM 패턴에 맞게 BaseClass 를 설계합니다.
- Activity, Fragment, BottomSheetDialog 범위 안에서 구성합니다.

## 배경 (Background)

- 이전에 공부했던 MVVM + Lifecycle 기반으로 BaseClass 들을 구성했습니다.
- 최대한 보일러 코드를 제거 하기 위해 설계했습니다.
- 제가 추구하는 Activity Code Zero 에 가깝게 할수 있도록 설계를 했습니다.

## 학습한 내용 정리

- 편의를 위해 BaseClass 의 도식화를 보시겠습니다.
    ![BaseClass 도식화](https://user-images.githubusercontent.com/33802191/164957888-3bc12774-7b37-4539-9c44-8fb10e5c4ec8.jpg)
- ViewModel 에서 Lifecycle 에 대한 처리를 할수 있도록 작업 했습니다.
- Annotation 으로 할수 있는 것들은 Annotation 으로 처리했습니다.
- 실제로 테스트를 할때 Rx로 Annotation 선언된 함수를 실행할때 약간의 텀이 있는데 다이렉트로 Lifecycle 을 호출해야 하는 경우가 있었습니다. ex.) TabLayout 에서 Tab을 추가를 해야 하는 경우
- onDirectLifecycle 함수를 만들어서 바로 처리해야 하는 경우 사용할수 있도록 처리 했습니다.

```kotlin
ViewModel.kt

@OnCreated
fun onCreated() {

}

override fun onDirectCreate() {
        super.onDirectCreate()
}
```

- ViewModel 에서 제공하는 SavedStateHandle 을 최대한 사용하여 상태값을 저장해서 사용합니다.
    
    ```kotlin
    ActivityViewModel.kt
    @HiltViewModel
    open class ActivityViewModel @Inject constructor() : BaseViewModel() {
    
        @Inject
        lateinit var savedStateHandle: SavedStateHandle
    
        protected val _startActivityPage: MutableLiveData<ActivityResult> by lazy { MutableLiveData() }
        val startActivityPage: LiveData<ActivityResult> get() = _startActivityPage
    
        fun getBundleData(): Bundle {
            val bundle = Bundle()
            savedStateHandle.keys().forEach { key ->
                when (val value = savedStateHandle.get<Any>(key)) {
                    is String -> bundle.putString(key, value)
                    is Int -> bundle.putInt(key, value)
                    is Long -> bundle.putLong(key, value)
                    is Double -> bundle.putDouble(key, value)
                    is Boolean -> bundle.putBoolean(key, value)
                    is Float -> bundle.putFloat(key, value)
                    is Array<*>,
                    is Parcelable,
                    is Serializable -> {
                        putBundle(key, value, bundle)
                    }
                }
            }
            return bundle
        }
    
        /**
         * 특정 Bundle 들을 저장하기 위한 함수
         * @param key Put Key
         * @param value Array, Parcelable, Serializable Type.
         * @param bundle 저장할 Bundle 데이터
         */
        private inline fun <reified T> putBundle(key: String, value: T, bundle: Bundle) {
            try {
                when (value) {
                    is Array<*> -> bundle.putStringArray(key, savedStateHandle.get<Array<String>>(key))
                    is Parcelable -> bundle.putParcelable(key, savedStateHandle.get(key))
                    is Serializable -> bundle.putSerializable(key, savedStateHandle.get(key))
                }
            } catch (ex: Exception) {
                Timber.e("ERROR $ex")
            }
        }
    }
    
    FragmentViewModel.kt
    @HiltViewModel
    open class FragmentViewModel @Inject constructor() : BaseViewModel() {
    
        @Inject
        lateinit var savedStateHandle: SavedStateHandle
    
        protected val _startActivityPage: MutableLiveData<ActivityResult> by lazy { MutableLiveData() }
        val startActivityPage: LiveData<ActivityResult> get() = _startActivityPage
    }
    ```
    
- 변경된 StartActivityResult, Permission API는 RxBus 로 처리합니다.
    - RxBus Style
    
    ```kotlin
    RxBus.kt
    
    object RxActivityResultEvent {
        private val publisher = PublishSubject.create<ActivityResult>()
    
        fun publish(data: ActivityResult) {
            publisher.onNext(data)
        }
    
        fun listen(): Observable<ActivityResult> = publisher
    }
    
    data class ActivityResult(
        val requestCode: Int,
        val targetActivity: KClass<out FragmentActivity>,
        val flags: Int = -1,
        val data: Bundle = Bundle()
    )
    
    object RxPermissionEvent {
        private val publisher = PublishSubject.create<List<String>>()
        fun publish(data: List<String>) {
            publisher.onNext(data)
        }
    
        fun listen(): Observable<List<String>> = publisher
    }
    ```
    
    - ActivityViewModel.kt
    - ActivityResult or PermissionResult 에 경우 ActivityViewModel 에서만 결과값을 받습니다.
    
    ```kotlin
    
    @OnActivityResult(3000, Activity.RESULT_OK)
    fun onActivityResult(data: Bundle?) {
    
    }
    
    @OnPermissionResult([Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.CAMERA])
    fun onPermissionResult(map: Map<String, Boolean>) {
    
    }
    ```
    
    - StartActivityResult or PermissionResult
    
    ```kotlin
    Any.kt
    RxActivityResultEvent.publish(
                ActivityResult(
                    3000,
                    MvvmLifecycleTestActivity::class,
                    data = Bundle().apply {
    									putString(IntentKey.TOKEN, "RefactorTestViewModel Random Token")
                    }
                ))
    
    RxPermissionEvent.publish(
                listOf(
                    Manifest.permission.ACCESS_FINE_LOCATION,
                    Manifest.permission.CAMERA
                )
            )
    ```
    
- ViewModel 에서 StartActivity 하는 경우에 간단히 처리할수 있게 startActivityPage 를 기본적으로 제공해서 처리합니다.

```kotlin
ViewModel.kt
_startActivityPage.value = ActivityResult(
            targetActivity = MvvmLifecycleTest3Activity::class,
            flags = Intent.FLAG_ACTIVITY_CLEAR_TOP,
            data = bundleOf(
                "TIT" to "qwe"
            )
)
```

## 마무리

---

- Activity 나 Fragment 같은 경우에는 자주 사용해봐서 Lifecycle 에 대해서 익숙한 반면에 BottomSheetDialog 같은 경우에는 Lifecycle 이 조금 복잡했던거 같습니다.
- 예를 들어 BottomSheetDialogFragment → Fragment → Fragment 가 있는 구조에서 Dialog ViewModel 데이터를 공유해야 하는 경우가 안되는 이슈가 있었고, Show 할때 onViewCreated 에서 이전에 있던 ViewModel LiveData 를 호출하는 경우가 있었습니다.  해당 이슈는 BottomSheet 가 onCreate 할때마다 새로 initViewModel 하는 걸로 처리 했습니다. 물론 dismiss 할때 ViewModel 에 있는 LiveData 를 초기화 할수 있겠지만, 그렇게 되면 코드 관리하는 측면에서 복잡해질것으로 생각이 들어서 onCreate 할때마다 ViewModel 를 새로 만드는 것으로 처리 했습니다.
- 이번에 설계 하면서 Fragment Lifecycle 에 대해서 좀더 알게되어 뿌듯했습니다.🤩

- 구현한 코드 위치는 [링크](https://github.com/sieunju/TIL/tree/develop/android/presentation/src/main/java/com/hmju/presentation/base)