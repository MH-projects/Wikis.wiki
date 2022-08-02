## RecyclerView
```gradle
implementation 'androidx.recyclerview:recyclerview:x.y.z'
```

```xml
<androidx.recyclerview.widget.RecyclerView
    android:id="@+id/rvRecyclerView"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    tools:listitem="@layout/item_custom" />
```

```kotlin
rvRecyclerView.layoutManager = LinearLayoutManager(requireContext())
val adapter = Adapter()
rvRecyclerView.adapter = adapter
```

### Add divider 
```kotlin
rvRecyclerView.addItemDecoration(DividerItemDecoration(Context, DividerItemDecoration.VERTICAL))
```

## SwipeRefreshLayout
```gradle
implementation 'androidx.swiperefreshlayout:swiperefreshlayout:x.y.z'
```

```xml
<androidx.swiperefreshlayout.widget.SwipeRefreshLayout
    android:id="@+id/swipeRefresh"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/rvRecyclerView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        tools:listitem="@layout/item_custom" />

</androidx.swiperefreshlayout.widget.SwipeRefreshLayout>
```

```kotlin
swipeRefresh.setOnRefreshListener {
    // to do anything
}

swipeRefresh.isRefreshing = false
```

## Adapter
```kotlin
class Adapter(private val list: List<Model>) : RecyclerView.Adapter<Adapter.ViewHolder>() {

    override fun getItemCount(): Int {
        return list.size
    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ViewHolder {
        val view = LayoutInflater.from(parent.context).inflate(R.layout.item_list, parent, false)
        return ViewHolder(view)
    }

    override fun onBindViewHolder(holder: ViewHolder, position: Int) {

        holder.tvTitle.text = list[position].title
        holder.tvDesc.text = list[position].description
    }

    inner class ViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {

        val tvTitle: TextView = itemView.findViewById(R.id.tvTitle)
        val tvDesc: TextView = itemView.findViewById(R.id.tvDesc)
    }
}
```


***
TODO
1. Swipe Item
