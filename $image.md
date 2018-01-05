### image（图片相关）
---
#### pickAndUpload

> 选择本地图片并上传图片。

**项目根目录下 eros.native.js 中 url.image 图片上传的地址为默认上传地址。**

示例：

```js
this.$image.pickAndUpload({
    url: '',                     // 自定义图片上传地址，默认上传地址是 eros.native.js 中的 image 地址
    maxCount: 9,                 // 一次最多可选择图片数量 最大支持9张 默认是1
    imageWidth: 1000,            // 图片宽度（根据宽度按比例裁剪）可以不传默认为 800px
    allowCrop: true,             // 是否允许编辑（只有当 maxCount == 1时 此参数才会生效） 默认是false
    params: {},                  // 传递的参数
    header: {}                   // 自定义请求 header
})
.then(resData => {
    console.log(data)    // [url1, url2...]
}, error => {
    console.log(error)
})
```

参数：
* **url**（**String**）：自定义图片上传地址，默认上传地址是 eros.native.js 中的 image 地址。
* **maxCount**（**Number**）：一次最多可选择图片数量 最大支持`9`张 默认是`1`。
* **imageWidth**（**Number**）：图片宽度（根据宽度按比例裁剪）可以不传默认为 `800px` 默认是`0`。
* **allowCrop**（**Boolean**）：是否允许编辑（只有当 `maxCount == 1`时 此参数才会生效） 默认是 `false`。
* **params**（**Object**）：删除图片的时候传递的参数。
* **header**（**Object**）：上传图片自定义请求 header，可以放 token 之类的值。
---

#### upload

> 上传图片

**项目根目录下 eros.native.js 中 url.image 图片上传的地址为默认上传地址。**

示例：

```js
this.$image.upload({
    url: '',                     // 自定义图片上传地址，默认上传地址是 eros.native.js 中的 image 地址
    params: {},                  // 传递的参数
    header: {},                  // 自定义请求 header
    source: []                   // 图片路径
})
.then(resData => {
    console.log(data)    // [url1, url2...]
}, error => {
    console.log(error)
})
```

参数：
* **url**（**String**）：自定义图片上传地址，默认上传地址是 eros.native.js 中的 image 地址。
* **params**（**Object**）：删除图片的时候传递的参数。
* **header**（**Object**）：上传图片自定义请求 header，可以放 token 之类的值。
* **source**（**Array[String]**）：图片的路径，本地图片通过`pick`可以获取到本地路径。
---
#### camera

> 拍照并获取图片地址。


示例：

```js
this.$image.camera({
    imageWidth: '800',                  
    allowCrop: true                  
})
.then(resData => {
    console.log(data)   
}, error => {
    console.log(error)
})
```

参数：
* **imageWidth**（**Number**）：图片宽度（根据宽度按比例裁剪）可以不传默认为 `800px` 默认是`0`。
* **allowCrop**（**Boolean**）：是否允许编辑（只有当 `maxCount == 1`时 此参数才会生效） 默认是 `false`。
---
#### pick

> 选取本地图片并处理。


示例：

```js
this.$image.pick({
    maxCount: 9,
    imageWidth: '800',                  
    allowCrop: true                  
})
.then(resData => {
    console.log(data)   
}, error => {
    console.log(error)
})
```

参数：
* **maxCount**（**Number**）：一次最多可选择图片数量 最大支持`9`张 默认是`1`。
* **imageWidth**（**Number**）：图片宽度（根据宽度按比例裁剪）可以不传默认为 `800px` 默认是`0`。
* **allowCrop**（**Boolean**）：是否允许编辑（只有当 `maxCount == 1`时 此参数才会生效） 默认是 `false`。
---

#### preview 

> 调用图片浏览器，浏览本地或者远端图片，输入本地地址或者远端地址即可。

示例：

```js
this.$image.preview({
    index: 2,                     // 所点击图片下标
    images: ['1','2','3'],        // 图片的网络地址
})
```

参数：

* **index**（**Number**）：所点击图片下标。
* **images**（**Array**）：图片的网络地址集合。
---


#### borwser （下个大版本会抛弃，请使用 `preview`）

> 调用图片浏览器，只能浏览远端图片。

示例：

```js
this.$image.browser({
    index: 2,                     // 所点击图片下标
    images: ['1','2','3'],        // 图片的网络地址
    type: 'network'               // 图片的来源,目前只支持网络图片 
})
```

参数：

* **index**（**Number**）：所点击图片下标。
* **images**（**Array**）：图片的网络地址集合。
* **type**（**String**）：图片的来源,目前只支持网络图片。



