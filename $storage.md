### Storage（本地化存储）

我们在 app 端**异步的存储**一些数据信息，并已经为您封装并返回`Promise`。

注意：**只支持存字符串 或者 json对象，widget 会自动把数字变为字符串存储**

#### set
> 异步设置存储信息。

示例：

```js
this.$storage.set('name', 'weex-eros')
.then(resData => {}, error => {})

this.$storage.set('info', {
    name: 'weex-eors'
})
.then(resData => {}, error => {})
```
#### setSync
> 同步设置存储信息。

示例：

```js
this.$storage.setSync('name', 'weex-eros')
```

#### get

> 异步获取存储信息。

示例：

```js
this.$storage.get('name').then(resData => {
    console.log(resData) // weex-eros
})
```
#### getSync
> 同步获取存储信息。

示例：

```js
var result = this.$storage.getSync('name')
```

#### delete

> 异步删除一条信息。

示例：

```js
this.$storage.delete('name').then(resData => {
    console.log("删除成功") 
})
```
#### deleteSync
> 同步删除一条信息。

示例：

```js
var result = this.$storage.deleteSync('name')
```

#### removeAll

> 异步删除所有本地信息。

示例：

```js
this.$storage.removeAll().then(resData => {
    console.log('本地所有持久化存储的数据都已被清空。')
})
```
#### removeAllSync
> 同步删除所有本地信息。

示例：

```js
var result = this.$storage.removeAllSync('name')
```



