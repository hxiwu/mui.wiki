# uniapp基础
uni-app 是一个使用 Vue.js 开发所有前端应用的框架，开发者编写一套代码，可发布到iOS、Android、Web（响应式）、以及各种小程序（微信/支付宝/百度/头条/飞书/QQ/快手/钉钉/淘宝）、快应用等多个平台。
https://uniapp.dcloud.io/README

## 环境搭建
安装nodejs  
安装编辑器HbuilderX [下载地址](https://www.dcloud.io/hbuilderx.html)  
注册HbuilderX开发者账号

## 新建项目
* 点击HbuilderX菜单栏文件>项目>新建
* 选择uni-app,填写项目名称，项目创建的目录
* 项目运行  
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
uni.getStorageSync获取本地数据缓存, 同步 类似localStorage.setItem(key,value)
uni.setStorage	设置本地数据缓存
uni.setStorageSync设置本地数据缓存   localStorage.getItem(key)
uni.getLocation	获取当前位置
uni.getSystemInfo 获取系统信息
uni.getSystemInfoSync 获取系统信息
uni.scanCode	扫码
uni.showToast	显示提示框
uni.showLoading	显示加载提示框
...
```
* 数据绑定及事件处理同 Vue.js 规范，同时补充了App及页面的生命周期

* 使用flex布局进行开发 [Flex 布局教程](http://www.ruanyifeng.com/blog/2015/07/flex-grammar.html?^%$)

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
**pages数组数组中第一项表示应用启动页**
```
"pages": [
        {
    	"path": "pages/sys/login/index",
    	"style": {
    		"navigationBarTitleText": "登录"
    	}
    },
    {
    	"path": "pages/sys/home/index",
    	"style": {
    		"navigationBarTitleText": "工作台"
    	}
    },
]
```
通过style修改页面的标题和导航栏背景色，并且设置h5下拉刷新的特有样式  
```
"pages": [ //pages数组中第一项表示应用启动页，参考：https://uniapp.dcloud.io/collocation/pages
        {
            "path":"pages/message/message",
            "style": {
                "navigationBarBackgroundColor": "#007AFF",
                "navigationBarTextStyle": "white",
                "enablePullDownRefresh": true,
                "disableScroll": true,
                "h5": {
                    "pullToRefresh": {
                        "color": "#007AFF"
                    }
                }
            }
        }
    ]
```
** 配置tabbar**
多 tab 应用，可以通过 tabBar 配置项指定 tab 栏的表现，以及 tab 切换时显示的对应页。   
```
"tabBar": {
		"color": "#909399",
		"selectedColor": "#303133",
		"backgroundColor": "#ffffff",
		"borderStyle": "white",
		"list": [{
				"pagePath": "pages/sys/msg/index",
				"iconPath": "static/jeesite/tabbar/msg_1.png",
				"selectedIconPath": "static/jeesite/tabbar/msg_2.png",
				"text": "消息"
			},
			{
				"pagePath": "pages/sys/home/index",
				"iconPath": "static/jeesite/tabbar/home_1.png",
				"selectedIconPath": "static/jeesite/tabbar/home_2.png",
				"text": "工作台"
			},
			{
				"pagePath": "pages/sys/user/index",
				"iconPath": "static/jeesite/tabbar/my_1.png",
				"selectedIconPath": "static/jeesite/tabbar/my_2.png",
				"text": "我的"
			}
		]
	}
```
## 数据绑定

在页面中需要定义数据，和vue一样，直接在data中定义数据即可
```
export default {
  data () {
    return {
      msg: 'hello-uni'
    }
  }
}
```
* 利用插值表达式渲染基本数据  
`<view>{{msg}}</view>`  

* 在插值表达式中使用三元运算  
`<view>{{ flag ? '我是真的':'我是假的' }}</view>`  

* 基本运算  
`<view>{{1+1}}</view>`  

**v-for的使用**  
记得绑定key值  

`<view v-for="(item,i) in arr" :key="i">名字：{{item.name}}---年龄：{{item.age}}</view>`  

## uni-app的生命周期
**应用生命周期：**
uni-app 支持如下应用生命周期函数：  
函数名|说明
--|--:
onLaunch|当uni-app 初始化完成时触发（全局只触发一次）
onShow|当 uni-app 启动，或从后台进入前台显示
onHide|当 uni-app 从前台进入后台
onError|当 uni-app 报错时触发

```
<script>
    // 只能在App.vue里监听应用的生命周期
    export default {
        onLaunch() {
            console.log('App Launch')
        },
        onShow() {
            console.log('App Show')
        },
        onHide() {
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

onHide	监听页面隐藏		

onUnload监听页面卸载
...
```
**组件生命周期同vue**
```
beforeCreate 在实例初始化之后被调用。	
	
created	在实例创建完成后被立即调用【在模板渲染成html前】。
		
beforeMount 在挂载开始之前被调用。	
	
mounted	挂载到实例上去之后调用【在模板渲染成html后】
```
## 网络请求

在uni中可以调用uni.request方法进行请求网络请求  [详细文档](https://uniapp.dcloud.io/api/request/request)

**data 数据说明**

最终发送给服务器的数据是 String 类型，如果传入的 data 不是 String 类型，会被转换成 String。转换规则如下：

* 对于 GET 方法，会将数据转换为 query string。例如 { name: 'name', age: 18 } 转换后的结果是 name=name&age=18。  
  
* 对于 POST 方法且 header['content-type'] 为 application/json 的数据，会进行 JSON 序列化。  

* 对于 POST 方法且 header['content-type'] 为 application/x-www-form-urlencoded 的数据，会将数据转换为 query string。  


**发送get请求**  
```
<template>
    <view>
        <button @click="sendGet">发送请求</button>
    </view>
</template>
<script>
    export default {
        methods: {
            sendGet () {
                uni.request({
                    url: 'http://localhost:8082/api/getlunbo',
                    data: {
                      text: 'uni.request'
                    },
                    success(res) {
                        console.log(res)
                    }
                })
            }
        }
    }
</script>
```
**Tips**  
* 请求的 header 中 content-type 默认为 application/json。
* 避免在 header 中使用中文，或者使用 encodeURIComponent 进行编码，否则在百度小程序报错。（来自：快狗打车前端团队）
* 网络请求的 超时时间 可以统一在 manifest.json 中配置 networkTimeout。
* H5 端本地调试需注意跨域问题
...

## 组件
`注：按照vue单文件组件规范，每个vue文件的根节点必须为 <template>，且这个 <template> 下只能且必须有一个根 <view> 组件`
* 基础组件  

基础组件在uni-app框架中已经内置，无需将内置组件的文件导入项目，也无需注册内置组件，随时可以直接使用，比如<view>组件。  

除了**基础组件**，都称为**扩展组件**。扩展组件需要将组件导入项目中才可以使用。  

uni-app为开发者提供了一系列基础组件，类似HTML里的基础标签元素。  

但uni-app的组件与HTML不同，而是与小程序相同，可更好的满足手机端的使用习惯。  

虽然不推荐使用HTML标签，但实际上如果开发者写了div等标签，在编译到非H5平台时也会被编译器转换为view标签，类似的还有span转text、a转navigator等，包括css里的元素选择器也会转。但为了管理方便、策略统一，新写代码时仍然建议使用view等组件。  

开发者可以通过组合这些基础组件进行快速开发。在需要复用的情况下可封装成扩展组件。  
 ```
<picker mode="date" :value="date" start="2015-09-01" end="2020-09-01" @change="bindDateChange">
  <view class="picker">
    当前选择: {{date}}
  </view>
</picker>
```
组件名|说明
--|--
view|视图容器，类似于HTML中的div
icon|图标
text|文字
rich-text|富文本显示组件
progress|进度条
button|按钮
checkbox|多项选择器
editor|富文本输入框
form|表单
input|输入框
label|标签
picker|弹出式列表选择器
picker-view|窗体内嵌式列表选择器
radio|单项选择器
slider|滑动选择器
switch|开关选择器
textarea|多行文本输入框
navigator|页面链接。类似于HTML中的a标签
等等|

* 扩展组件  
扩展组件符合uni-app的easycom组件规范，则可以免注册，直接使用。比如uni-ui扩展组件就符合easycom组件规范。  

如果组件不符合easycom规范，则需要在代码里手动import和注册组件，然后才能使用。  

**easycom组件规范**

传统vue组件，需要安装、引用、注册，三个步骤后才能使用组件。easycom将其精简为一步。  

只要组件安装在项目的components目录下或uni_modules目录下，并符合components/组件名称/组件名称.vue目录结构。就可以不用引用、注册，直接在页面中使用。  

比如前述举例的uni-rate组件，它导入到uni-app项目后，存放在了目录/components/uni-rate/uni-rate.vue  

同时它的组件名称也叫uni-rate，所以这样的组件，不用在script里注册和引用。 如下：  
```
<template>
        <view>
            <uni-rate></uni-rate><!-- 这里会显示一个五角星，并且点击后会自动亮星 -->
        </view>
    </template>
<script>
    // 这里不用import引入，也不需要在components内注册uni-list组件。template里就可以直接用
    export default {
        data() {
            return {

            }
        }
    }
</script>
```
不管components目录下安装了多少组件，easycom打包后会自动剔除没有使用的组件，对组件库的使用尤为友好。  

***


**如果不使用easycom，手动引用和注册vue组件，则需要分3步写如下代码：**

1. import导入组件
2. components里注册组件
3. template中使用组件

```
<template>
        <view>
            <uni-rate text="1"></uni-rate><!-- 3.使用组件 -->
        </view>
    </template>
    <script>
        import uniRate from '@/components/uni-rate/uni-rate.vue';//1.导入组件
        export default {
            components:{uniRate }//2.注册组件
        }
    </script>
```
## 组件传值

**父组件给子组件传值**
通过props来接受外界传递到组件内部的值  
```
<template>
    <view>
        这是一个自定义组件 {{msg}}
    </view>
</template>

<script>
    export default {
        props: ['msg']
    }
</script>
```
其他组件在使用login组件的时候传递值
```
<template>
    <view>
        <test :msg="msg"></test>
    </view>
</template>
<script>
    export default {
        data () {
            return {
                msg: 'hello'
            }
        },
    }
</script>
```
**子组件给父组件传值**
通过$emit触发事件进行传递参数
```
<template>
    <view>
        这是一个自定义组件 {{msg}}
        <button type="primary" @click="sendMsg">给父组件传值</button>
    </view>
</template>

<script>
    export default {
        data () {
            return {
                status: '打篮球'
            }
        },
        props: {
            msg: {
                type: String,
                value: ''
            }
        },
        methods: {
            sendMsg () {
                this.$emit('myEvent',this.status)
            }
        }
    }
</script>
```
**父组件定义自定义事件并接收参数**
```
<template>
    <view>
        <test :msg="msg" @myEvent="getMsg"></test>
    </view>
</template>
<script>
    export default {
        data () {
            return {
                msg: 'hello'
            }
        },
        methods: {
            getMsg (res) {
                console.log(res)
            }
        },
        
    }
</script>
```
---
**.sync  相当于上面的父子组件传值简写 父子双向传值语法糖**

父组件(在传入子组件的数据后.sync  不需要在对子组件的$emit进行接收)
```
<template>
  <div class="content">
     <btn :btnName.sync='num' ></btn>
  </div>
</template>
```
子组件($emit传回的不再是函数 而是 update:父组件传过来的变量名称 )
```
<script>
export default {
  name: 'btn',
  props: {
    btnName:{
        type : [String,Number],
        required: true
    }
  },
  methods: {
      changeNum(){
          this.$emit('update:btnName',888)
      }
  },
}
</script>
```
---
**$refs及$parent传值**

* 父组件通过$refs获取子组件的数据和方法  

1. 调用子组件的时候调用一个ref
<v-fgsheader ref="header"></v-fgsheader>
2. 在父组件中通过
this.$refs.header.属性
this.$refs.header.方法

* 子组件通过$parent获取父组件的数据和方法，这种传值方式实际上类似于上边的属性传值中父组件给子组件的传递了子类对象this,只不过Vue官方给封装好了。

`直接在子组件中使用this.$parent.XX，不需要做任何多余操作。`

---
**通知传值(广播传值)**

1. 新建一个js文件 然后引入vue 实例化vue 最后暴露这个实例

2. 在要广播的地方引入刚才定义的实例

3. 通过 VueEmit.$emit('名称','数据')传播数据

4. 接收收数据的地方通过 $on接收广播的数据
VueEmit.$on('名称',function(){})  

_兄弟组件C(广播者)_
```
sendEmit(){
      uni.$emit('notifyToNew', '通知');
 }
```
兄弟组件D(接收者)
```
onReady(){
     uni.$on("notifyToNew",(data) => {
           console.log(data);
    })
}
```

## uni-app中样式

* rpx 即响应式px，一种根据屏幕宽度自适应的动态单位。以750宽的屏幕为基准，750rpx恰好为屏幕宽度。屏幕变宽，rpx 实际显示效果会等比放大。

设计稿 1px / 设计稿基准宽度 = 框架样式 1rpx / 750rpx

* 使用@import语句可以导入外联样式表，@import后跟需要导入的外联样式表的相对路径，用;表示语句结束

* 支持基本常用的选择器class、id、element等

* 在 uni-app 中不能使用 * 选择器。

* page 相当于 body 节点

* 定义在 App.vue 中的样式为全局样式，作用于每一个页面。在 pages 目录下 的 vue 文件中定义的样式为局部样式，只作用在对应的页面，并会覆盖 App.vue 中相同的选择器。

* 如何使用scss或者less
`使用方法：在vue文件下的style标签添加lang="scss"属性即可`
1. 可以直接使用scss文件那边对应的变量值，比如单位大小、颜色，单位大小可以使用运算符进行基本运算。

2. 使用scss后，对于同一个父元素下的元素，可以直接在该父元素选择器下，以层级嵌套来使用。

3. 可以使用“&”符号来拼接选择器，“&”相当于父选择器占位符，如下解析为：   .top_block_word

4. 在scss中使用@mixin定义方法，用@include调用单个页面引用scss文件：@import './style/mixin.scss';

## 条件注释跨端兼容

条件编译是用特殊的注释作为标记，在编译时根据这些特殊的注释，将注释里面的代码编译到不同平台。  

**写法：以 #ifdef 加平台标识 开头，以 #endif 结尾。 ** 

* #ifdef：if defined 仅在某平台存在
* #ifndef：if not defined 除了某平台均存在  

条件编译写法及说明

* #ifdef APP-PLUS需条件编译的代码#endif|仅出现在 App 平台下的代码  
* #ifndef H5需条件编译的代码#endif|除了 H5 平台，其它平台均存在的代码  
* #ifdef H5 || MP-WEIXIN需条件编译的代码#endif在 H5 平台或微信小程序平台存在的代码（这里只有||，不可能出现&&，因为没有交集）

平台标识  

值|平台|参考文档
--|--|--
APP-PLUS|5+App|HTML5+ 规范
H5|H5	
MP-WEIXIN|微信小程序|微信小程序
MP-ALIPAY|支付宝小程序|支付宝小程序
MP-BAIDU|百度小程序|百度小程序
MP-TOUTIAO|头条小程序|头条小程序
MP-QQ|QQ小程序|（目前仅cli版支持）
MP|微信小程序/支付宝小程序/百度小程序/头条小程序/QQ小程序	

**组件的条件注释**
代码演示
```
<!-- #ifdef H5 -->
<view>
  h5页面会显示
</view>
<!-- #endif -->
<!-- #ifdef MP-WEIXIN -->
<view>
  微信小程序会显示
</view>
<!-- #endif -->
<!-- #ifdef APP-PLUS -->
<view>
  app会显示
</view>
<!-- #endif -->
```
**api的条件注释**
代码演示
```
onLoad () {
  //#ifdef MP-WEIXIN
  console.log('微信小程序')
  //#endif
  //#ifdef H5
  console.log('h5页面')
  //#endif
}
```
**样式的条件注释**

代码演示
```

/* #ifdef H5 */
view{
  height: 100px;
  line-height: 100px;
  background: red;
}
/* #endif */
/* #ifdef MP-WEIXIN */
view{
  height: 100px;
  line-height: 100px;
  background: green;
}
/* #endif */
```
## uni中的事件
**事件绑定**  
在uni中事件绑定和vue中是一样的，通过v-on进行事件的绑定，也可以简写为@  

`<button @click="tapHandle">点我啊</button>`  

事件函数定义在methods中
```
methods: {
  tapHandle () {
    console.log('真的点我了')
  }
}
```
**事件传参**  
默认如果没有传递参数，事件函数第一个形参为事件对象  
``
// template
<button @click="tapHandle">点我啊</button>
// script
methods: {
  tapHandle (e) {
    console.log(e)
  }
}
``

如果给事件函数传递参数了，则对应的事件函数形参接收的则是传递过来的数据  
```
// template
<button @click="tapHandle(1)">点我啊</button>
// script
methods: {
  tapHandle (num) {
    console.log(num)
  }
}
```

如果获取事件对象也想传递参数  
```
// template
<button @click="tapHandle(1,$event)">点我啊</button>
// script
methods: {
  tapHandle (num,e) {
    console.log(num,e)
  }
}
```

## 导航跳转

**利用navigator标签进行跳转**
navigator详细文档：[详细文档](https://uniapp.dcloud.io/component/navigator)  
open-type 有效值
值|说明
--|--
navigate|对应 uni.navigateTo 的功能	
redirect|对应 uni.redirectTo 的功能	
switchTab|对应 uni.switchTab 的功能	
reLaunch|对应 uni.reLaunch 的功能
navigateBack|对应 uni.navigateBack 的功能

示例：
```
<template>
    <view>
        <view class="page-body">
            <view class="btn-area">
                <navigator url="navigate/navigate?title=navigate" hover-class="navigator-hover">
                    <button type="default">跳转到新页面</button>
                </navigator>
                <navigator url="redirect/redirect?title=redirect" open-type="redirect" hover-class="other-navigator-hover">
                    <button type="default">在当前页打开</button>
                </navigator>
                <navigator url="/pages/tabBar/extUI/extUI" open-type="switchTab" hover-class="other-navigator-hover">
                    <button type="default">跳转tab页面</button>
                </navigator>
            </view>
        </view>
    </view>
</template>
```
---
**通过API方式跳转**
API|说明
--|--
uni.navigateTo|保留当前页面，跳转到应用内的某个页面，使用uni.navigateBack可以返回到原页面
uni.redirectTo|关闭当前页面，跳转到应用内的某个页面
uni.reLaunch|关闭所有页面，打开到应用内的某个页面
uni.switchTab|跳转到 tabBar 页面，并关闭其他所有非 tabBar 页面
uni.navigateBack|关闭当前页面，返回上一页面或多级页面

**利用navigateTo进行导航跳转**

保留当前页面，跳转到应用内的某个页面，使用uni.navigateBack可以返回到原页面。

`<button type="primary" @click="goAbout">跳转到关于页面</button>`

* 通过navigateTo方法进行跳转到普通页面
```
goAbout () {
  uni.navigateTo({
    url: '/pages/about/about',
  })
}
```
* 通过switchTab跳转到tabbar页面

跳转到tabbar页面

`<button type="primary" @click="goMessage">跳转到message页面</button>`

* 通过switchTab方法进行跳转

_注意：跳转到 tabBar 页面只能使用 switchTab 跳转_

```
goMessage () {
  uni.switchTab({
    url: '/pages/message/message'
  })
}
```
* 通过redirectTo进行跳转

关闭当前页面，跳转到应用内的某个页面。
```
uni.redirectTo({
  url: 'test?id=1'
});
```

* 通过onUnload测试当前组件确实卸载
```
onUnload () {
  console.log('组件卸载了')
}
```

**导航跳转传递参数**  

在导航进行跳转到下一个页面的同时，可以给下一个页面传递相应的参数，接收参数的页面可以通过onLoad生命周期进行接收  

传递参数的页面
```
goAbout () {
  uni.navigateTo({
    url: '/pages/about/about?id=80',
  });
}
```
接收参数的页面
```
<script>
    export default {
        onLoad (options) {
            console.log(options)
        }
    }
</script>
```
## uni-app中使用阿里矢量图标

[阿里图库](https://www.iconfont.cn/?spm=a313x.7781069.1998910419.d4d0a486a)  

1. 查询查要的图标，选择添加至项目【如果没有项目则新建】
2. 添加好所有图标后，进入项目，把图标下载到本地
3. 在本地项目common目录下新建icon目录
4. 把下载的iconfont.css、iconfont.woff2复制到这个目录
5. 修改iconfont.css
```
@font-face {
  font-family: "fjzc"; /* Project id 2921658 */
  src: url('iconfont.woff2?t=1642406695637') format('woff2'),
       url('iconfont.woff?t=1642406695637') format('woff'),
       url('iconfont.ttf?t=1642406695637') format('truetype');
}

把url改为实际目录：

@font-face {
  font-family: "fjzc"; /* Project id 2921658 */
  src: url('common/icon/iconfont.woff2?t=1642406695637') format('woff2');
}
```
6. 在app.vue中增加引入iconfont.css
```
<style lang="scss">
  @import './common/icon/iconfont.css';
</style>
```
7. 使用
`<u-icon size="40" name="search" color="#2979ff" />`

## uni-app中使用uview库

通过HbuilderX在uni-app插件市场通过uni_modules的形式进行安装，此安装方式可以方便您后续在uni_modules对uView进行一键升级。  
安装完成后会在根目录生成目录uni_modules，及uni_modules/uView

**配置**

1. 引入uView主JS库
在项目根目录中的main.js中，引入并使用uView的JS库，注意这两行要放在import Vue之后。
```
// main.js
import uView from '@/uni_modules/uview-ui'
Vue.use(uView)
```
2. 在引入uView的全局SCSS主题文件
在项目根目录的uni.scss中引入此文件。
```
/* uni.scss */
@import '@/uni_modules/uview-ui/theme.scss';
```
3. 引入uView基础样式
**注意！**
在App.vue中首行的位置引入，注意给style标签加入lang="scss"属性
```
<style lang="scss">
	/* 注意要写在第一行，同时给style标签加入lang="scss"属性 */
	@import "@/uni_modules/uview-ui/index.scss";
</style>
```
4. 配置easycom组件模式  

此配置需要在项目根目录的pages.json中进行。
```
// pages.json
{
	// 如果您是通过uni_modules形式引入uView，可以忽略此配置
	"easycom": {
		"^u-(.*)": "@/uni_modules/uview-ui/components/u-$1/u-$1.vue"
	},
	
	// 此为本身已有的内容
	"pages": [
		// ......
	]
}
```
使用
```
<u-grid class="grid u-m-t-20" :col="4" :border="true">
  <u-grid-item v-for="(child, index2) in menu.childList" :key="child.menuCode" @click="navTo(child.url)">
    <u-icon class="grid-icon" :name="child.menuIcon != '' ? child.menuIcon : 'order'" :size="60" :custom-prefix="child.prefix" />
    <view class="grid-text">{{child.menuName}}</view>
  </u-grid-item>
</u-grid>
```

## 在线打包
## 热更新