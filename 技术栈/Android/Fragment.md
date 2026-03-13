### Fragment的生命周期
```
onAttach → onCreate → onCreateView → onViewCreated → 
onActivityCreated → onStart → onResume → 
onPause → onStop → onDestroyView → onDestroy → onDetach
```
### Fragment的静态name属性创建
```
在activity中使用fragment标签中的name属性绑定对应的fragement的java文件
```
### 动态创建
```
使用FragementContainerView标签，指定name绑定对应的fragment的java文件
getSupportFragmentManager()动态创建
```
### 静态创建和动态创建的小细节
```
静态创建必须声明id或者tag
动态创建必须声明id
name可以用class属性代替绑定
```
```
Fragment的静态name属性创建.
getSupportFragmentManager()动态创建.
FragmentTransaction方法:
add()、
addToBackStack()、
replace()、
remove()、
detach()、
attach()、
show()、
hide()
```

### Activity与Fragment如何实现数据通信的
```
fragment向activity通信:
(1).add()的第三个参数传递bundle、
(2).构造方法传参数、
(3).通过findFragmentById()+setArgument()方法. 

fragment和activity双向传递：
(1).通过观察者模式使用接口的方式传递
(2).actvity通过findFragmentById()拿到fragment对象,fragment通过getActivity()拿到activity对象.再使用自定义get，set方法传递数据.
```