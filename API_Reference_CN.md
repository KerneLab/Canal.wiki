# API指引

## 符号术语

### Pair、Key与Value

Pair在Canal中特指长度为2的数组，其中第一个元素为Key，第二个为Value。<br />
注：目前，Canal仅支持将基础类型作为Key。

### Lambda表达式

本文采用如下记法来表示一个lambda表达式
> `(in) -> out`，表示接受一个参数，并返回一个值。<br />
> `(in1,in2) -> Void`，表示接受两个参数，但不返回任何值。<br />
> `() -> out`，表示不接受任何参数，但返回一个值。<br />

### 可选参数

一些函数为了使用上的方便，允许在调用时不指定具体取值，下文中使用[]表示其为可选。<br />
> `(data[,index]) -> Value`，表示该lambda表达式至少接受一个参数，第二个参数index为可选。

## 常用方法

### Canal.of(source)

> 使用一个数组作为数据源构造一个Canal实例。

`source: Array`，数据源。

```js
var a = Canal.of([ 1, 2, 3 ]);
a.collect();
```
```js
1
2
3
```

## 中间转换

### map(fn)

>对数据进行映射转换。

`fn: (data[,index]) -> Value`，映射函数。
* `data`，数据本身；
* `index`，数据的序号（从0开始计）；
* `Value`，转换后的数据。

```js
Canal.of([ 1, 2, 3 ]).map(function(d, i){
  return [i, d]; // 将每一个数据转换为一个Pair，Key为序号，Value为数据本身。
}).collect()
```
```js
[0, 1]
[1, 2]
[2, 3]
```