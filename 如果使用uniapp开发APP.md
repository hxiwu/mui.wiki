# uniapp基础
## 环境搭建
安装nodejs  
安装编辑器HbuilderX [下载地址](https://www.dcloud.io/hbuilderx.html)  
注册HbuilderX开发者账号

## 新建项目
* 点击HbuilderX菜单栏文件>项目>新建
* 选择uni-app,填写项目名称，项目创建的目录
运行项目
### 项目运行  
1. 点击运行 -> 运行到浏览器 -> 选择相应浏览器
2. 点击运行 -> 运行到手机或模拟器 -> 选择调式的手机 `手机需要相接电脑，并安装对应版本基座`

## 目录结构  
`pages.json` 文件用来对 uni-app 进行全局配置，决定页面文件的路径、窗口样式、原生的导航栏、底部的原生tabbar 等  

`manifest.json` 文件是应用的配置文件，用于指定应用的名称、图标、权限等。<font color=red>【真机模拟和打包时用到】</font>  

`App.vue` 是我们的跟组件，所有页面都是在App.vue下进行切换的，是页面入口文件，可以调用应用的生命周期函数。    

`main.js` 是我们的项目入口文件，主要作用是初始化vue实例并使用需要的插件。  

`uni.scss` 文件的用途是为了方便整体控制应用的风格。比如按钮颜色、边框风格，uni.scss文件里预置了一批scss变量预置。  

`unpackage` 就是打包目录，在这里有各个平台的打包文件  

`pages` 所有的页面存放目录  

`static` 静态资源目录，例如图片等  

`components` 组件存放目录  

`uni_modules` 通过HbuilderX安装的插件目录  


**为了实现多端兼容，综合考虑编译速度、运行性能等因素，uni-app 约定了如下开发规范：**

* 页面文件遵循 Vue 单文件组件
```
<template>
  <view>
  </view>
</template>
<script>
  export default {
    data() {
      return {
      }
    },
    methods: {
    }
  }
</script>
<style>
</style>

```
* 组件标签靠近小程序规范 [uniapp基础组件列表](https://uniapp.dcloud.io/component/README)
```
视图容器  
view  相当于div  

scroll-view 可滚动视图容器，直持上拉、下拉刷新  

navigator 页面跳转链接。类似于a标签和router-link
```
* 接口能力（JS API）靠近微信小程序规范，但需将前缀 wx 替换为 uni [API地址](https://uniapp.dcloud.io/api/README?id=api-%e5%88%97%e8%a1%a8)
**部分API：**
```
uni.request	发起网络请求
uni.uploadFile	上传文件
uni.downloadFile下载文件
uni.chooseImage	从相册选择图片，或者拍照
uni.previewImage预览图片
uni.getStorage	获取本地数据缓存
uni.getStorageSync获取本地数据缓存
uni.setStorage	设置本地数据缓存
uni.setStorageSync设置本地数据缓存
uni.getLocation	获取当前位置
uni.getSystemInfo 获取系统信息
uni.getSystemInfoSync 获取系统信息
uni.scanCode	扫码
uni.showToast	显示提示框
uni.showLoading	显示加载提示框
...
```
* 数据绑定及事件处理同 Vue.js 规范，同时补充了App及页面的生命周期
**应用生命周期：**
```
<script>
    // 只能在App.vue里监听应用的生命周期
    export default {
        onLaunch: function() {
            console.log('App Launch')
        },
        onShow: function() {
            console.log('App Show')
        },
        onHide: function() {
            console.log('App Hide')
        }
    }
</script>
```
**页面生命周期**
页面生命周期函数执行顺序
`beforeCreate => onLoad => onShow => created => beforeMount => onReady => mounted`
```
onLoad	监听页面加载，其参数为上个页面传递的数据，参数类型为 Object（用于页面传参）	

onShow	监听页面显示。页面每次出现在屏幕上都触发，包括从下级页面点返回露出当前页面		

onReady	监听页面初次渲染完成。注意如果渲染速度快，会在页面进入动画完成前触发
...
```
**组件生命周期同vue**
```
beforeCreate 在实例初始化之后被调用。	
	
created	在实例创建完成后被立即调用。
		
beforeMount 在挂载开始之前被调用。	
	
mounted	挂载到实例上去之后调用
```
* 使用flex布局进行开发 [Flex 布局教程--阮一峰](http://www.ruanyifeng.com/blog/2015/07/flex-grammar.html?^%$)

## 页面外观配置
**通过pages.json的globalStyle属性进行全局配置**
可以设置应用的状态栏、导航条、标题、窗口背景色等。[详细文档](https://uniapp.dcloud.io/collocation/pages?id=globalstyle)
属性|类型|默认值|描述
--|:--:|--:|--:
navigationBarBackgroundColor|HexColor|#F7F7F7|导航栏背景颜色（同状态栏背景色）
navigationBarTextStyle|String|white|导航栏标题颜色及状态栏前景颜色，仅支持 black/white
navigationBarTitleText|String|	|导航栏标题文字内容
backgroundColor|HexColor|#ffffff|窗口的背景色
backgroundTextStyle|String|dark|下拉 loading 的样式，仅支持 dark / light
enablePullDownRefresh|Boolean|false|是否开启下拉刷新，详见页面生命周期。
onReachBottomDistance|Number|50|页面上拉触底事件触发时距页面底部距离，单位只支持px，详见页面生命周期

```
"globalStyle": {
  "navigationBarTextStyle": "black",
  "navigationBarTitleText": "广东腾越",
  "navigationBarBackgroundColor": "#F3F4F6"
},
```

## 数据绑定
## uni-app的生命周期
## 组件的使用
## uni-app中样式学习
## 在uni-app中使用字体图标和开启scss
## 条件注释跨端兼容
## uni中的事件
## 导航跳转
## 组件创建和通讯，及组件的生命周期
## uni-app中使用uview库
## 在线打包
## 热更新：wgt包