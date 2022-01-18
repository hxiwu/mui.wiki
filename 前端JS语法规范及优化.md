* 编辑器的代码缩进量统一为2个空格

* 大多数情况行末不加分号

* 计算精度

大多数情况计算使用四舍五入保留两位小数.toFixed(2)  
```
const total = (amount - event).toFixed(2)
```
* 数组求和
```
const total = arr.reduce((n,m) => n + m); //good

let total = 0 // bad
for (let i=arr.length-1; i>=0; i--) {
  total += arr[i];
}
```

* 定义常量使用const关键字，包括object和array类型，会被重新赋值的变量使用let关键字。例如：
```
const formValue = {};
const users = [];
let isActive = false;
let number = 0;
```
- 各类型命名规范
1. 采用驼峰命名
2. 命名应明确其含义（语义化），不允许使用毫无意义的名称，例如：
```
const aList = []; // bad
const data1 = []; // bad

const userList = []; // good

// boolean，以is/has/use等开头
let isCurrent = false; // good
let hasChildNode = false; // good
let flag; // bad
let a1 = false; // bad

// 函数，以动词get/set/del/calc等开头
function getFormatDate() {} // good 获取格式化的日期
function calcDataLength() {} // good 计算数据长度
```
- 多利用对象（包含数组）的解构赋值来创建变量并设置默认值。例如对数据列表（服务器分页）的处理：
```
const { data = [], pageVo = {} } = this.props.response.data || {};
const { currentPage = 1, pageSize = 10, totalRecord = 0 } = pageVo || {};
```
- 数组遍历
1. 如果要使用break、continue关键字，使用for循环
2. 如果要遍历数组并返回一些结果，使用map()
3. 如有特殊需要，可以使用for-of
4. 数组过滤用filter()
5. 其余情况使用forEach
- 对象遍历
1. 如果对象来源可靠，确定没有原型链上的属性，使用for-in遍历
2. 否则应使用hasOwnProperty来排除原型链上的属性，或使用Object.keys/Object.values/Object.entries来处理
- 单层对象深拷贝
```
// bad
const a = { a: 'a', b: 'b'}
const b = JSON.parse(JSON.stringify(a))

// good
const a = { a: 'a', b: 'b'}
const b = { ...a }
```
- 判断相等时，尽可能的使用 === ，不推荐使用 ==
- 判断true|false
```
let bool = 0 || undefined || null || '';
let message = ''
// bad
if (bool !== 0 && bool !== undefined && bool !== null && bool !== '') {
  message = 'bool为true'
}

// good
if (!bool) { message = 'bool为false' }
message = !bool ? 'bool为false' : 'bool为true';
```
- number与string-number的转换
1. string-number => number
```
const age = '20';
const realAge = Number(age); // bad
const realAge = +age; // good
```
2. number => string-number
```
const total = 10;
const showTotal = total + ''; // bad
const showTotal = `${total}`; // good
```
* 在标签中的属性默认都是true  
```
<Input disabled={true} /> // bad
<Input disabled /> // good

<Input disabled={false} /> // bad
<Input /> // good
```

* 使用箭头函数 =>
```
function func(state) { //bad
return state.count;
}

let func = state => state.count  //good
```

* 对象赋值
```
const obj = { //bad
  name: name,
  password: password
}

const obj = { //good
  name,password
}
```

* 多层级取值判断【es2020】
```
var a = {}
console.log(a.b.c)
//则会报a.b undefined的错误。
//这种情况很常见，以前常用做法是用短路语法一层层过滤下去
a && a.b && a.b.c //bad

a?.b?.c  //good
```
* 减少if、switch+case判断
```
//bad
if (color === 'black') {
  printBlackBackground();
} else if (color === 'red') {
  printRedBackground();
} else if (color === 'blue') {
  printYellowBackground();
}

//good
var colorObj = {
  'black': printBlackBackground,
  'red': printRedBackground,
  'blue': printBlueBackground,
}
if (color in colorObj) {
  colorObj[color]()
}

// bad
if(x === 'abc' || x === 'def' || x === 'ghi' || x === 'jkl'){}

// good
if(['abc', 'def', 'ghi', 'jkl'].includes(x)){}
```
* 函数参数默认值
```
// bad
function( items ) {
  items = items || {}
}

// good
function( items = {} ) {
  // ...
}

```
* 连接字符串``
```
// bad
const str = 'world';
const newStr = 'hello' + str;

// good
const str = 'world';
const newStr = `hello ${str}`;
```
* 使用对象方法的简写
```
// bad
// bad
const obj = {
  val: 1,
  fn: function() {
  return obj.val + 1;
  }
}

// good
const obj = {
  val: 1,
  fn(){
    return obj.val++;
  }
}

```
* 连接数组
```
// bad
const arr = arr1.concat(arr2);

// good
const arr = [...arr1, ...arr2];
```
* null/undefined/’'检查
```
// bad
if(data !== null || data !== undefined || data !== ''){
  let arr = data;
}

// good
let arr = data || '';
```
* 空对象{}检查
```
// bad
const data = {};
if(JSON.stringify(data) == "{}"){}

// good
const data = {};
if(Object.keys(data).length){}
```
* 函数隐式返回
```
// bad
function fn(a) {
  return Math.PI * a;
}

// good
const fn = a => (
  Math.PI * a
)
```
* 非布尔值类型转化成布尔值类型
```
// bad
Boolean(data)

// good
!!data
```
* 删除对象某个属性
```
let {_internal, tooBig, ...cleanObject} = {el1: '1', _internal:"secret", tooBig:{}, el2: '2', el3: '3'};
 
console.log(cleanObject);
```