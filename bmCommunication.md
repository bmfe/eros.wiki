### bmCommunication

> 调用原生通讯相关方法 打电话、发短信，打开通讯录获取联系人信息；

<br>

**引用方式**

```js
var bmCommunication = weex.requireModule('bmCommunication')
```
<br>

**API**

* 打电话 `call('phoneNumber')`

```js
// 示例
bmCommunication.call('110')
```
<br>

* 发短信 `sms(recipients,content,callback)` 

 > recipients：收件人数组 <br>
 content: 短信内容 <br>
 callback: 回调方法 

```js
// 示例 
bmCommunication.sms(['18601949015','10086'],'短信内容',data=> {
   		console.log(data);
});
```
<br>

* 打开通讯录获取联系人信息 `contacts(callback)`

```js
// 示例
bmCommunication.contacts(data=> {
       console.log(data);
       // {"status":0,"data":{"name":"啊龙","phone":"13331100308"},"errorMsg":""}
});
```



