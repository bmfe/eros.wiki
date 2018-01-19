### 弹窗组件

#### 简介：

> `<bmmask>` 和 `<bmpop>` 是一套组合组件，`<bmmask>` 对应背景遮罩，`<bmpop>` 对应弹出的视图，自带动画，不需要 js 处理。
注意：
`<bmpop>` 应作为 `<bmmask>` 的子组件;


#### bmmask

注：只支持子组件 `bmpop`

##### 属性：
- duration {number} : 动画时间 单位毫秒，可选 默认300毫秒；
- animation {string}: 可选，默认没动画； 动画类型  1.transition（位移效果） 2. scale（缩放效果）;
- position {string}: 可选，默认在底部；1.top（从页面上方开始动画）2.center（页面中间开始动画，center的时候只能是缩放效果）3.bottom（从页面底部开始动画）;
- disableMaskEvent {bool}: 取消背景遮罩的点击事件 可选；（当值为 true 时，背景遮罩不响应点击事件，默认响应 可以不传）;

##### 样式

- 通用样式：支持所有通用样式

##### 事件

- show ：显示组件·淡入效果（组件创建完默认是隐藏的）；
- hide ：隐藏组件·淡出效果;

注：show 和 hide 都会带动 <bmpop> 组件一起显示或隐藏

#### bmpop

##### 子组件

- 所有组件

##### 特性 

- 无

##### 样式

- 通用样式：支持所有通用样式

##### 事件

无

#### 示例

```javascript
  <bmmask class="mask" animation="transition" position="top" :duration="300" ref="bmmask">
      <bmpop class="modal-top">
          <image style="width:550px; height:550px; top:300px; left:100px;" src="bmlocal://assets/demo.jpg"></image>
      </bmpop>
  </bmmask>

 .mask {
   position: absolute;
   top: 0;
   left: 0;
   right: 0;
   bottom: 0;
   background-color: rgba(0, 0, 0, .4);
 }

 .modal-top {
   align-items: flex-start;
   justify-content: flex-start;
 }
```