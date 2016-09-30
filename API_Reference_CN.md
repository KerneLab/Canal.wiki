# API指引

## 术语引入

### Pair、Key与Value

Pair在Canal中特指长度为2的数组，其中首个元素为Key，第二个为Value。<br />
注：目前，Canal仅支持将基础类型作为Key。

## 常用方法

> Canal.of(source)

使用一个数组作为数据源构造一个Canal实例。<br />
`source: Array`，数据源。

```js
var a = Canal.of([ 0, 1, 2 ]);
```

## 中间转换

