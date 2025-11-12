## 요약 (Summary)
- 기존 앱 서비스에서 Rx를 사용하고 있는경우 점진적으로 코루틴으로 넘어가는 방법에 대해서 고민해보고 제시해봅니다.
- 기존에 네트워크 통신하던거에 영향도가 없어야 하며 신규 API를 만들거나 기존에 있던거 조금씩 Rx에서 코루틴으로 넘어가는 방향으로 구현합니다.

## 계획 (Plan)
- Rx CallAdapter 와 Coroutine CallAdapter 클래스를 구현합니다.
- 네트워크 구성하는 곳에 RxCallAdapter, CoroutineCallAdapter 클래스를 ```Add``` 해서 둘다 받을수 있도록 설정합니다.
- Coroutine 으로 넘어가는 단계니까 Rx 스타일에서 Coroutine 으로 변환 할 수 있는 함수를 구현합니다.

## 설계 (Architecture)
- 네트워크 통신시 중간에 에러에 대한 중간에 공통으로 처리하는 ```CallAdapter.Factory```가 있습니다. 저같은 경우에는 내부 코드가 아래와 같이 되어 있습니다.
```kotlin
class RxErrorHandlingCallAdapter : CallAdapter.Factory() {
    private val original = RxJava3CallAdapterFactory.createWithScheduler(Schedulers.io())

    companion object {
        fun create(): CallAdapter.Factory {
            return RxErrorHandlingCallAdapter()
        }
    }

    override fun get(
        returnType: Type,
        annotations: Array<out Annotation>,
        retrofit: Retrofit
    ): CallAdapter<*, *>? {
        val adapter = original.get(returnType, annotations, retrofit)
        Timber.d("ReturnType $returnType $adapter")
        return if (adapter != null) {
            RxJavaCallAdapterWrapper(adapter)
        } else {
            null
        }
    }
...Do Something...
}
```
- Rx 전용 CallAdapter.Factory 기반으로 이루어졌기 때문에 ```Single```, ```Flowable```, 등등 ApiService 단에서 Rx 로 리턴하는 타입이라면 ```original.get(returnType, annotations, retrofit)``` 리턴값은 Not Null 을 보장합니다. 그 이외에는 Null 로 러턴하면서 해당 클래스에서 처리하지 않는다고 보시면 되겠습니다.
- 이점을 이용하여 저는 코루틴 전용 CallAdapter.Factory 를 만듭니다. 코루틴의 경우 ```suspend``` 키워드로 이루어져 있기 때문에 Rx와는 다르게 코루틴 타입인지 명시적으로 보긴 힘들다는 단점이 있습니다. ```OkHttp3```를 사용하는 경우 API Call 할때 ```Call``` 을 사용하기 때문에 해당 함수로 구분지어서 처리 했습니다.

```kotlin
RxJava3CallAdapterFactory.kt 참고해서 만들었습니다.
class CoroutineErrorHandlingCallAdapter(
    private val coroutineScope: CoroutineScope = CoroutineScope(Dispatchers.IO)
) : CallAdapter.Factory() {

    companion object {
        fun create(): CallAdapter.Factory {
            return CoroutineErrorHandlingCallAdapter()
        }
    }

    override fun get(
        returnType: Type,
        annotations: Array<out Annotation>,
        retrofit: Retrofit
    ): CallAdapter<*, *>? {
        return when (getRawType(returnType)) {
            Call::class.java -> {
                // ApiResponse<JSend...> -> Original (Call<ApiResponse<JSend...>)
                val callType = getParameterUpperBound(0, returnType as ParameterizedType)

                // ApiResponse 으로 감싸져 있는지 확인
                if (getRawType(callType) == ApiResponse::class.java) {
                    // ApiResponse Find {<JSend...>}
                    val jsendType = getParameterUpperBound(0, callType as ParameterizedType)
                    // Do Something... 코루틴 Wrapper
                } else {
                    null
                }
            }
            else -> null
        }
    }
}
```

- 위와 같이 Rx CallAdapter, Coroutine CallAdapter 를 구성한후 실제 네트워크 모듈을 구성할때 아래와 같이 구성합니다.

```kotlin
Retrofit.Builder()
            .baseUrl(NetworkConfig.BASE_URL)
            .client(httpClient)
            .addCallAdapterFactory(RxErrorHandlingCallAdapter.create())
            .addCallAdapterFactory(CoroutineErrorHandlingCallAdapter.create())
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()
```

## 변환 함수 구현 (Converter)
- 기존에 Rx 스타일에서 Coroutine 으로 넘어가는 단계이기 때문에 Rx -> Coroutine 변환 하는 함수만 만들었습니다.
- 어차피 둘다 비동기로 이루어진 라이브러리 이기 때문에 ```Request```를 했으면 ```Response``` 를 받는 콜백방식이기 때문에 이점을 이용해서 변환 하는 함수를 만들었습니다.
- 기본적으로 Rx은 ```subscribe()``` 함수를 호출하면 nonblocking 방식이지만, 테스트 코드 작성하거나 블로킹방식으로 해야 하는 경우 ```blockingGet```함수를 지원합니다. 
- Rx blockingGet 함수를 이용해서 아래와 같이 Rx에서 Coroutine 으로 변환 하는 함수를 구현했습니다.

```kotlin
package com.hmju.async_migrate

/**
 * Rx Single to Coroutine 으로 변환 하는 함수
 * @param dispatcher Dispatcher 설정 기본값은 IO
 *
 */
suspend inline fun <reified T : Any> Single<T>.toCoroutine(
    dispatcher: CoroutineDispatcher = Dispatchers.IO
): T {
    return coroutineScope {
        val work = async(dispatcher) { this@toCoroutine.blockingGet() }
        work.await()
    }
}
```

## 예제 (Example)
- Rx와 Coroutine을 동시에 사용해야 하는 경우가 있습니다. 이럴때는 Rx -> Coroutine 으로 변환 하는 함수를 사용해서 처리 할 수 있겠습니다.
- 간단한 UseCase 예제입니다.

```kotlin
class GetGoodsUseCaseCo @Inject constructor(
    private val apiService: ApiService
) {
    suspend operator fun invoke(queryMap: GoodsParamMap): List<GoodsEntity> {
        return coroutineScope {
            val work1 = async { apiService.fetchCoGoods(queryMap) }
            val work2 = apiService.fetchGoods(queryMap).toCoroutine()
            val res1 = work1.await()
            val res2 = work2
            val list = mutableListOf<GoodsEntity>()
            list.addAll(res1.getOrDefault(JSendListWithMeta()).payload)
            list.addAll(res2.payload)
            list
        }
    }
}

viewModelScope.launch {
    val list = getGoodsUseCaseCo(queryMap)
    Timber.d("List ${list.size}")
}
```

## 회고
- 서비스를 운영하다 보면 어떤 라이브러리를 점차 버리고 새로운 라이브러리로 교체 하는 경우가 더러 있습니다.
- 개발자 입장에서는 한번에 바꾸는게 가장 베스트이지만, 서비스 입장에서는 그러한 경우는 거의 없기 때문에 점진적으로 리펙토링해야 하기 때문에 "어떻게 하면 현재 환경에서 자연스럽게 새로운 환경을 입힐수 있을까?" 라는 생각을 하면서 공부를 해본 계기가 된거 같습니다.
- 이런 경우는 아주 자연스럽게 녹아드는 경우라 리펙토링하는데 ```충돌 이슈```로 부터 해소 된 경우라 다행인거 같습니다.
- 단순하게 Rx에서 Coroutine 으로 변환하고 데이터 리턴하는 것까지만 확인 해서 디테일하게 확인은 안했지만, 큰 이슈는 없을거라고 생각이 듭니다.
- 자세한 소스코드는 프로젝트 ```/feature/async_migrate```, ```core``` 모듈에 있습니다. :)