## 요약 (Summary)

- 소스 충돌과 속도 면에서 완전 해소가 되겠지만, 장단점이 명확해서 이전 else if 방식이 좋은지, 아니면 이 방법이 좋은지는 생각좀 해봐야 합니다.
- 개인적으로 소스 충돌과 속도면에서 엄청나게 해소가 되어 이 방법이 좀더 나아보입니다.

## 배경 (Background)

- 이전에 충돌이 자주 발생하는 DiffUtil Class 에서 inline 함수를 만들어서 좀더 소스 충돌로부터 자유롭도록 했습니다. 
하지만, 이또한 완벽하게 소스 충돌을 막는 방법은 아니라서 100% 해소되진 않았습니다. 또한 기본적으로 else if 의 지옥으로 부터 벗어나지 못했습니다.

## 학습한 내용 정리

- 우선 첫번째로 생각한 방법이 Enum Class 로 각 모델마다  `areItemsTheSame` 와 `areContentsTheSame` 함수를 처리할수 있지 않을까 고민을 했습니다.
    
    
    ```kotlin
    enum.kt
    enum class DiffEnum(
        val areItemsTheSame: (oldItem: Any, newItem: Any) -> Boolean,
        val areContentsTheSame: (oldItem: Any, newItem: Any) -> Boolean
    ) {
        GOODS_ONE(
            areItemsTheSame = ({ oldItem, newItem ->
                if (oldItem is GoodsOneUiModel && newItem is GoodsOneUiModel) {
                    oldItem.item.id == newItem.item.id
                } else {
                    false
                }
            }), areContentsTheSame = ({ oldItem, newItem ->
                if (oldItem is GoodsOneUiModel && newItem is GoodsOneUiModel) {
                    oldItem.item == newItem.item
                } else {
                    false
                }
            })
        ),
        GOODS_TWO(
            areItemsTheSame = ({ oldItem, newItem ->
                if (oldItem is GoodsTwoUiModel && newItem is GoodsTwoUiModel) {
                    oldItem.item.id == newItem.item.id
                } else {
                    false
                }
            }), areContentsTheSame = ({ oldItem, newItem ->
                if (oldItem is GoodsTwoUiModel && newItem is GoodsTwoUiModel) {
                    oldItem.item == newItem.item
                } else {
                    false
                }
            })
        )
    }
    
    DiffUtil.kt
    class DiffUtil() : DiffUtil.Callback(){
    	...
    	override fun areItemsTheSame(oldPos: Int, newPos: Int): Boolean {
    		val oldItem = oldList[oldPos]
        val newItem = newList[newPos]
    		putDiffMap(oldItem, newItem)
    		// 어떤 Item Model 인지 맵에서 가져와서 
        val diffEnum = diffEnumMap[oldItem.getClassName()]
        return diffEnum?.areItemsTheSame?.invoke(oldItem, newItem) ?: false	
    }
    
    	// 정적 맵에다가 Enum 들을 추가합니다. 
    	private fun putDiffMap(oldItem: BaseUiModel) {
            if(!diffEnumMap.containsKey(oldItem.getClassName())) {
                if (oldItem is GoodsOneUiModel) {
                    diffEnumMap["GoodsOneUiModel"] = DiffEnum.GOODS_ONE
                } else if (oldItem is GoodsTwoUiModel) {
                    diffEnumMap["GoodsTwoUiModel"] = DiffEnum.GOODS_TWO
                }
            }
    
    				if (!diffEnumMap.containsKey(newItem.getClassName())) {
                if (newItem is GoodsOneUiModel) {
                    diffEnumMap["GoodsOneUiModel"] = DiffEnum.GOODS_ONE
                } else if (newItem is GoodsTwoUiModel) {
                    diffEnumMap["GoodsTwoUiModel"] = DiffEnum.GOODS_TWO
                }
            }
        }
    }
    ```
    
    - 이렇게 했을때 물론 속도면에서도 좋습니다만, 결국 DiffUtil 에서 비교하던걸 DiffEnum 에서 비교하는거라서 어찌됐던 소스 충돌은 일어나기 마련입니다. 😭
    
    > 과연 Enum 으로 처리하는게 맞는건가 이 생각이들어 그냥 BaseUiModel 을 ‘추상화' 로 바꾸고 각 모델별로 `areItemsTheSame` , `areContentsTheSame` 처리를 넘기는게 좀더 나을거 같다는 생각이들었습니다.
    > 
    
- BaseUiModel abstract 방식

```kotlin
BaseUiModel.kt
abstract class BaseUiModel(@LayoutRes val layoutId: Int) {

    abstract fun getClassName(): String

    abstract fun areItemsTheSame(diffItem: Any): Boolean

    abstract fun areContentsTheSame(diffItem: Any): Boolean
}

GoodsOneUiModel.kt
data class GoodsOneUiModel(
    val item: GoodsEntity
) : BaseUiModel(R.layout.vh_simple_like_recyclerview_1) {

    override fun getClassName() = "GoodsOneUiModel"

    override fun areItemsTheSame(diffItem: Any): Boolean {
        return if (diffItem is GoodsOneUiModel) {
            item.id == diffItem.item.id
        } else {
            false
        }
    }

    override fun areContentsTheSame(diffItem: Any): Boolean {
        return if(diffItem is GoodsOneUiModel) {
            item == diffItem.item
        } else {
            false
        }
    }
}

DiffUtil.kt
class DiffUtil : DiffUtil.Callback(){ 

	override fun areItemsTheSame(oldPos: Int, newPos: Int): Boolean {
        val oldItem = oldList[oldPos]
        val newItem = newList[newPos]

        // BaseUiModel abstract 방식
        return if (oldItem.getClassName() == newItem.getClassName()) {
            oldItem.areItemsTheSame(newItem)
        } else {
            false
        }
    }
}
```

- 위 방식으로 할때 가장 중요한 점은 getClassName 은 위와 같이 “리터널" 상수로 해야합니다. ‘javaClass.simpleName’ 으로 하지 않는 이유는 난독화 과정에서 해당 UiModel 명은 a,b,c 로 되어 원하는 동작이 안될수 있습니다. (proguard 문으로 keep Class 해도 되지만, 스타일차이일거 같습니다.)
- 위 방식의 장점과 단점은 명확합니다.
    - 장점으로는 퍼포먼스 테스트는 아직 안했지만, 이전 else if ( instanceof ) 에 비해서 빠를거 같다 (?) 문법으로 봤을때는 훨씬 빠를거 같다는 장점이 있겠습니다. 그리고 같은 UiModel 을 수정하지 않는한 소스 충돌은 절대 일어나지 않을거 같다는 생각이 들었습니다.
    - 단점으로는 각각 모델별로 Diff 처리하는 로직을 따로따로 두어야 합니다. 장점일수도, 단점일수도 있는게 UiModel 들을 사용안해서 ‘제거' 하는 경우에는 쉽게 추가 제거 할수 있다는 장점이 될수 있지만, 각각 모델별로 비교하는게 어떤건지 한눈에 안보이는 단점(?) 이 될수가 있습니다.

## 마무리

---

- 한번 퍼포먼스 테스트를 해보고 나서 어떤게 더 베스트인지 체크해보겠습니다.