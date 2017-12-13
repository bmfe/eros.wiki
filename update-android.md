# 2.0.5
1. 图片上传增加传递head 参数 默认为null
2. 修改loading 实现，并做了微小修改

# 2.0.4
1. 修改 EventFetch patch 方法
2. 修改 pages.zip 改成 bundle.zip

# 2.0.3
1. 增加第一个页面的 物理返回按钮监听抛出事件'homeBack'
2. 增加 finish 方法 给前端调用。
3. eros.native.json 增加配置 isListentHomeBack 等于1时 监听HomeBack

# 2.0.2
1. 修改 AbstractWeexActivity 基类，删除 基类里返回和销毁 时检查是否开启dialog代码。
2. 修改 bmRouter callPhone方法，增加 int型 nowCall参数，如果传递并且 等于1时 不弹出dialog 直接跳转拨打电话页面


# 2.0.1
1. 更新编译gradle版本
2. 打开jsbundle更新逻辑
3. 修复上传问题 上传图片可附带参数
4. 支持BMChart
5. 集成weex-amap
6. 增加bmAuth moudle 支持微信授权登陆

# 2.0.0
1. 目录调整
2. 集成了个推推送
3. 集成日历控件
5. iconfont加载逻辑优化
6. 集成bmGeo模块
