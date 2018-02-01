> 使用过 echart 的同学都知道，我们在传递 options 配置的时候，可以传入方法，但 weex 内部的机制，当我们传递带有方法的 options 到底层 sdk 的时候，便被自动 JSON.stringify 了一下，所有含有 function 的属性全部都会被过滤掉，为此我们在全局提供了一个 **$format** 方法，来帮助我们传递参数，使用起来也非常简单，直接上 eros-demo 中的实例。

```js
   <bmchart ref="chart" :options="$format(options)" style="width:750; height:520;"  @finish='finish'></bmchart>
```

只要在使用的时候加个 $format 就行。

如果您想还原 echart 原本的开发感觉，自然可以把我们的 bmchart 组件在包装成一个组件，使用即可。

这样以来，eros 便能运行绝大部分 echart 的实例( 前提是手机 hold 的住 )。