### 基本数据类型

| Smali 符号    | Java 类型      |
| ----------- | ------------ |
| B           | byte         |
| S           | short        |
| I           | int          |
| J           | long         |
| F           | float        |
| D           | double       |
| C           | char         |
| Z           | boolean      |
| V           | void         |
| [           | 数组（Array）    |
| L+全类名路径用/分割 | object（对象引用） |
### 创建对象
```  smali
# 声明实例
new-instance +变量名, 对象全包名路径;

# 调用构造方法（如果构造方法内还定义了成员变量，那么在调用之前需要提前声明，然后在invoke的时候当作参数一并传入）
invoke-direct {变量名}, 对象全包名路径;-><init>(参数)返回类型
```
### 方法调用
**但是私有方法或者构造方法的调用 统统使用 invoke-direct**

|Smali 指令|说明|
|---|---|
|`invoke-virtual`|用于非私有实例方法的调用|
|`invoke-direct`|用于构造方法以及私有方法的调用|
|`invoke-static`|调用静态方法|
|`invoke-super`|调用父类的方法|
|`invoke-interface`|调用接口方法|
### 判断语句
```
# Smali 条件跳转指令对照表

## 1. 两个寄存器比较 (VA vs VB)

"if-eq VA, VB, :cond_**"   如果 VA 等于 VB 则跳转到 :cond_**    # equal (相等)
"if-ne VA, VB, :cond_**"   如果 VA 不等于 VB 则跳转到 :cond_**  # not equal (不相等)
"if-lt VA, VB, :cond_**"   如果 VA 小于 VB 则跳转到 :cond_**     # less than (小于)
"if-ge VA, VB, :cond_**"   如果 VA 大于等于 VB 则跳转到 :cond_** # greater equal (大于等于)
"if-gt VA, VB, :cond_**"   如果 VA 大于 VB 则跳转到 :cond_**     # greater than (大于)
"if-le VA, VB, :cond_**"   如果 VA 小于等于 VB 则跳转到 :cond_** # less equal (小于等于)

## 2. 与零比较 (VA vs 0)
# 注：z 代表 zero (零)

"if-eqz VA, :cond_**"      如果 VA 等于 0 则跳转到 :cond_**
"if-nez VA, :cond_**"      如果 VA 不等于 0 则跳转到 :cond_**
"if-ltz VA, :cond_**"      如果 VA 小于 0 则跳转到 :cond_**
"if-gez VA, :cond_**"      如果 VA 大于等于 0 则跳转到 :cond_**
"if-gtz VA, :cond_**"      如果 VA 大于 0 则跳转到 :cond_**
"if-lez VA, :cond_**"      如果 VA 小于等于 0 则跳转到 :cond_**
```
### lamda表达式匿名内部类的命名方式
```
  private final void loadAd() {
      new Handler().post(new ExternalSyntheticLambda0(this, 3000)); // 👈 延迟 3 秒后执行 lambda
   }
   private static final void m0loadAd$lambda-0(AdActivity adActivity) {
      adActivity.jump(); // 👈 最终跳转到 ChallengeThird
   }
```

```
ExternalSyntheticLambda0就是lambda表达式中重写接口逻辑的匿名对象，由编译器赋予了名字，
m0loadAd$lambda-0()就是实际调用的时候的方法名
```