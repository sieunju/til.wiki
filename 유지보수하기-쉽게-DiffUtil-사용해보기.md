## 요약 (Summary)

- 공통 DiffUtil Class 를 두면서 생기는 이슈들을 해결하고자 각 페이지 별로 DiffUtill을 사용할수 있게 고민해봤습니다.
- 공통 어댑터와 함께 사용해서 시너지 효과를 최대화 했습니다.

## 배경 (Background)

- 공통으로 사용하는 DiffUtill Class 를 사용하게 되면 여러 아이템들을 해당 클래스내에서 비교를 하게 됩니다. 많은 사용자가 해당 클래스에 추가를 하게 되면 else if 문 지옥과 반영 했을때 엄청난 충돌이 발생하게 됩니다..
- ex.)

```kotlin
override fun areItemsTheSame(oldPos: Int, newPos: Int): Boolean {
val oldItem = oldList[oldPos]
val newItem = newList[newPos]
return if(oldItem is GoodsUiModel && newItem is GoodsUiModel) {
		oldItem.id == newItem.id
	} else if(oldItem is FoodUiModel && newItem is FoodUiModel) {
		oldItem.id == newItem.id
	} 
	...
	else {
		false
	}
}
```

## 학습한 내용 정리

- BindingAdapter 함수를 만들어서 비교적 간단히 풀어냈습니다.

```kotlin
BindingAdapter.kt

interface DiffIdTheSameListener {
        fun callback(oldItem: Any, newItem: Any): Boolean
    }

    interface DiffContentsTheSameListener {
        fun callback(oldItem: Any, newItem: Any): Boolean
    }

    @JvmStatic
    @BindingAdapter(value = ["dataList", "itemTheSame", "contentsTheSame"], requireAll = false)
    fun setDataListAndAdapter(
        rv: RecyclerView,
        dataList: List<BaseUiModel>?,
        itemTheSame: DiffIdTheSameListener?,
        contentsTheSame: DiffContentsTheSameListener?
    ) {
        if (rv.adapter == null) {
            rv.adapter = ItemListAdapter()
        }

        (rv.adapter as ItemListAdapter).run {
            if (itemTheSame != null && contentsTheSame != null) {
                submitList(dataList, itemTheSame, contentsTheSame)
            }
        }
    }

ViewModel.kt
/**
 * 간단한 아이디 값정보만 비교처리하는 함수
*/
fun onItemTheSame(oldItem: Any, newItem: Any): Boolean {
return if (oldItem is GoodsOneUiModel && newItem is GoodsOneUiModel) {
		oldItem.item.id == newItem.item.id
  } else if (oldItem is GoodsTwoUiModel && newItem is GoodsTwoUiModel) {
	  oldItem.item.id == newItem.item.id
  } else {
	  false
  }
}

/**
* 좀더 디테일 하게 비교처리하는 함수
*/
fun onContentsTheSame(oldItem: Any, newItem: Any): Boolean {
	return if (oldItem is GoodsOneUiModel && newItem is GoodsOneUiModel) {
	  oldItem.item == newItem.item
  } else if (oldItem is GoodsTwoUiModel && newItem is GoodsTwoUiModel) {
	  oldItem.item == newItem.item
  } else {
	  false
  }
}

Layout.xml
<androidx.recyclerview.widget.RecyclerView
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:focusable="false"
            android:overScrollMode="always"
            android:splitMotionEvents="false"
            app:contentsTheSame="@{(old,new)->vm.onContentsTheSame(old,new)}"
            app:dataList="@{vm.dataList}"
            app:itemTheSame="@{(old,new)->vm.onItemTheSame(old,new)}"
            app:layoutManager="androidx.recyclerview.widget.LinearLayoutManager"
            app:onLoadNextPage="@{()->vm.onLoadNextPage()}"
            app:pagingModel="@{vm.pagingModel}"
            tools:listitem="@layout/vh_simple_like_recyclerview_1" />
```

## 마치며

- 비교적 간단하게 해결되서 다행이였습니다. 🙏
- 사실 단점도 존재합니다. 만약에 모든 페이지에 ‘모든 콘텐츠' 를 표시할때는 제가 고안해낸 방법은 좋지가 않습니다. 하지만, 제가 이방법을 생객해낸 의도는 명확합니다. 충돌이 자주 발생할거 같은 Class 들을 작은 단위로 나누는 것이라 뭐가 좋다 뭐가 나쁘다 이런건 아닌거 같습니다.