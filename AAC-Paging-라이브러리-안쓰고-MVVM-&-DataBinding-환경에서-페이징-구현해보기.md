## 요약 ( Summary)

- AAC Paging 사용하지 않고삭제에 용이한 페이지네이션을 구현합니다.

## 배경 (Background)

- AAC 에서 지원하는 Paging 라이브러리는 정말 유용하게 쓰입니다.
- 하지만 사용자 입장에서 해당 아이템을 지워야 할때가 있는데  페이징 라이브러리는 이를 지원하지 않습니다.
- 아이템을 지우거나 처리하는 과정에서 좀더 자유로운 페이징 처리가 필요했습니다.

## 학습한 내용 정리

- RecyclerView 의 ScrollListener 처리에 대해서 알아야 합니다.

```kotlin
rv.addOnScrollListener(object : RecyclerView.OnScrollListener() {
	override fun onScrolled(recyclerView: RecyclerView, dx: Int, dy: Int) {
	// How To ViewHolder Position? Soluction ⬇️⬇️⬇️⬇️⬇️⬇️⬇️⬇️⬇️⬇️
	val itemCount = recyclerView.adapter?.itemCount ?: 0
	var pos = 0
	when (val lm = recyclerView.layoutManager) {
		is GridLayoutManager -> pos = lm.findLastVisibleItemPosition() / lm.spanCount
		is LinearLayoutManager -> pos = lm.findLastVisibleItemPosition()
	}
}
})
```

- DataBinding 시 LiveData 를 사용하지 않고 일반 데이터 모델로 Scroll 이벤트시 해당 데이터 주소값으로 페이징 처리를 구현했습니다.

```kotlin
package com.hmju.presentation.custompaging

/**
 * Description : 페이징 처리 관련 데이터 모델
 * @param isLoading 로드 API 중인지 유무
 * @param isLast 더이상 페이징처리를 할수 없는 상태인지 유무 Flag
 * Created by juhongmin on 2022/01/21
 */
data class PagingModel(
    var isLoading: Boolean = false,
    var isLast: Boolean = false
)

ViewModel.kt
val pagingModel: PagingModel by lazy { PagingModel() }

.xml

<androidx.recyclerview.widget.RecyclerView
            android:id="@+id/rvContents"
            android:layout_width="match_parent"
            android:layout_height="0dp"
            android:focusable="false"
            android:orientation="vertical"
            android:scrollbars="vertical"
            android:splitMotionEvents="false"
            app:layoutManager="androidx.recyclerview.widget.LinearLayoutManager"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/tvTitle"
            app:onLoadNextPage="@{()->vm.onLoadNextPage()}"
            **app:pagingModel="@{vm.pagingModel}"** />
```

- 위 처럼 LiveData 를 사용하지 않는 이유는 BindingAdapter 로 LiveData 를 ViewModel 에서 setValue 하게 되면  LiveData 특성상 해당 BindingAdapter 를 계속해서 호출하기 때문에 addScrollListener 를 계속해서 추가 될수 있습니다. 그리고 굳이 LiveData 를 사용하지 않아도 되기 때문에 LiveData 로 데이터 모델을 구성하지 않고 처리했습니다.

## 테스트 (Test)

- [x]  스크롤이 절반 이상 왔을때 페이징 처리하는지 확인
- [x]  리스너 한번만 호출하는지 확인

## 회고의 시간 (😆)

- 비교적 아주 간단하고 생각대로 잘되서 좋았습니다.