### node-weixing-settings作用
* 用于保存appId相关的数据信息的机制

### 使用node-weixing-settings的原因
* node-weixin-api在执行过程中需要使用相关的appId信息
* node-weixin-api在执行过程中需要保存更新与appId相关的数据
* 用户的app需要有一个统一的地方获取这些信息

### 使用node-weixing-settings的注意事项
* 需要注意的是这些信息的获取与保存必须是同步的。
* 通过registerSet设置信息保存的方法。
   registerSet是用来保存信息，settings有参考的实现方法，你必须自己根据实际实现一个方法。
   格式：
```js
   function set(id, key, value)
```
* 通过registerGet设置信息获取的方法。
   由于设置了你自己的保存方法后，node-weixing-settings.get方法也需要使用最新的获取方法，所以必须同时更新get数据的方法。
   所以这个函数用于注册数据获取保存的数据。
   格式：
```js
   function get(id, key)
```
* 所有与appId相关的保存与使用需要在这里实现，在没有自已定义好之前，不建立进入生产环境。
