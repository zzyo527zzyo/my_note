### ArrayAdpter
``` java
ArrayAdapter<String> mArrayAdapter = new ArrayAdapter<>(
context: this, 
android.R.layout.simple_list_item_1,
data);
mListView.setAdapter(mArrayAdapter);
mListView.setOnItemClickListener(new AdapterView.OnItemClickListener() {
    @Override
    public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
        // 获取点击项的内容
        String selectedItem = (String) parent.getItemAtPosition(position);
        
        // 示例：弹出提示或跳转页面
        Toast.makeText(MainActivity.this, "点击了：" + selectedItem, Toast.LENGTH_SHORT).show();
    }
});
```
### SimpleAdpter
``` java
SimpleAdapter mSimpleAdapter = new SimpleAdapter(
    context: this,
    mList, // 数据源：List<Map<String, Object>>
    R.layout.list_item_layout,
    new String[]{"img", "title", "content"}, // Map 中的键名
    new int[]{R.id.iv_img, R.id.tv_title, R.id.tv_content} // 布局中对应 View 的 ID
);
mListView.setAdapter(mSimpleAdapter);
```
### BaseAdpter
``` java
@Override
public View getView(int position, View convertView, ViewGroup parent) {
    // 创建视图控件
    convertView = mLayoutInflater.inflate(R.layout.list_item_layout, parent, false);

    // 获取子控件
    ImageView imageView = convertView.findViewById(R.id.iv_img);
    TextView tvTitle = convertView.findViewById(R.id.tv_title);
    TextView tvContent = convertView.findViewById(R.id.tv_content);

    // 为控件赋值
    ItemBean itemBean = mBeanList.get(position);
    imageView.setImageResource(itemBean.getImgResId());
    tvTitle.setText(itemBean.getTitle());
    tvContent.setText(itemBean.getContent());

    return convertView;
}
重写getview方法，执行绑定xml，获取控件，绑定数据
```
### RecycleView
```
就是把第三种BaseAdpter中的viewHolder封装起来了
内部类viewholder负责拿到控件
重写OncreatViewHolder，绑定xml文件，并返回内部类viewholder
重写OnBindViewHolder，赋值
```