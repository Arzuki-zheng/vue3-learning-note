# 1. Vue3簡介

## 1.3. 【擁抱TypeScript】

- `Vue3`可以更好的支援`TypeScript`。

  
## 1.4. 【新的特性】

1. `Composition API`（組合`API`）：
   - `setup`
   - `ref`與`reactive`
   - `computed`與`watch`
   
     ......
   
2. 新的內建群組件：
   - `Fragment`
   - `Teleport`
   - `Suspense`

     ......

3. 其他改變：
   - 新的生命週期鉤子
   - `data` 選項應始終被聲明為一個函數
   - 移除`keyCode`支持作為` v-on` 的修飾符

     ......


# 2. 創建Vue3工程

## 2.1. 【基於 vue-cli 創建】
點擊查看[官方文檔](https://cli.vuejs.org/zh/guide/creating-a-project.html#vue-create)

> 備註：目前`vue-cli`已處於維護模式，官方推薦基於 `Vite` 創建專案。

```powershell
## 查看@vue/cli版本，確保@vue/cli版本在4.5.0以上
vue --version

## 安裝或者升級你的@vue/cli 
npm install -g @vue/cli

## 執行創建命令
vue create vue_test

##  隨後選擇3.x
##  Choose a version of Vue.js that you want to start the project with (Use arrow keys)
##  > 3.x
##    2.x

## 啟動
cd vue_test
npm run serve
```

---

## 2.2. 【基於 vite 創建】(推薦)
`vite` 是新一代前端構建工具，官網地址：[https://vitejs.cn](https://vitejs.cn/)，`vite`的優勢如下：

- 輕量快速的熱重載（`HMR`），能實現極速的服務啟動。
- 對 `TypeScript`、`JSX`、`CSS` 等支持開箱即用。
- 真正的按需編譯，不再等待整個應用編譯完成。
- `webpack`構建 與 `vite`構建對比圖如下：
<img src="images/1683167182037-71c78210-8217-4e7d-9a83-e463035efbbe.png" alt="webpack構建" title="webpack構建" style="zoom:20%;box-shadow:0 0 10px black" />  <img src="images/1683167204081-582dc237-72bc-499e-9589-2cdfd452e62f.png" alt="vite構建" title="vite構建" style="zoom: 20%;box-shadow:0 0 10px black" />
* 具體操作如下（點擊查看[官方文檔](https://cn.vuejs.org/guide/quick-start.html#creating-a-vue-application)）

```powershell
## 1.創建命令
npm create vue@latest

## 2.具體配置
## 配置專案名稱
√ Project name: vue3_test
## 是否添加TypeScript支持
√ Add TypeScript?  Yes
## 是否添加JSX支持
√ Add JSX Support?  No
## 是否添加路由環境
√ Add Vue Router for Single Page Application development?  No
## 是否添加pinia環境
√ Add Pinia for state management?  No
## 是否添加單元測試
√ Add Vitest for Unit Testing?  No
## 是否添加端到端測試方案
√ Add an End-to-End Testing Solution? » No
## 是否添加ESLint語法檢查
√ Add ESLint for code quality?  Yes
## 是否添加Prettiert代碼格式化
√ Add Prettier for code formatting?  No
```
自己動手編寫一個App元件

```vue
<template>
  <div class="app">
    <h1>你好啊！</h1>
  </div>
</template>

<script lang="ts">
  export default {
    name:'App' //組件名
  }
</script>

<style>
  .app {
    background-color: #ddd;
    box-shadow: 0 0 10px;
    border-radius: 10px;
    padding: 20px;
  }
</style>
```

安裝官方推薦的`vscode`外掛程式：

<img src="images/volar.png" alt="Snipaste_2023-10-08_20-46-34" style="zoom:50%;" /> 

<img src="images/image-20231218085906380.png" alt="image-20231218085906380" style="zoom:42%;" /> 

總結：

- `Vite` 項目中，`index.html` 是專案的入口檔，在專案最外層。
- 載入`index.html`後，`Vite` 解析 `<script type="module" src="xxx">` 指向的`JavaScript`。
- `Vue3`**中是通過 **`createApp` 函數創建一個應用實例。
## 2.3. 【一個簡單的效果】

`Vue3`向下相容`Vue2`語法，且`Vue3`中的範本中可以沒有根標籤

```vue
<template>
  <div class="person">
    <h2>姓名：{{name}}</h2>
    <h2>年齡：{{age}}</h2>
    <button @click="changeName">修改名字</button>
    <button @click="changeAge">年齡+1</button>
    <button @click="showTel">點我查看聯繫方式</button>
  </div>
</template>

<script lang="ts">
  export default {
    name:'App',
    data() {
      return {
        name:'張三',
        age:18,
        tel:'13888888888'
      }
    },
    methods:{
      changeName(){
        this.name = 'zhang-san'
      },
      changeAge(){
        this.age += 1
      },
      showTel(){
        alert(this.tel)
      }
    },
  }
</script>
```

# 3. Vue3核心語法
## 3.1.  【OptionsAPI 與 CompositionAPI】

- `Vue2`的`API`設計是`Options`（配置）風格的。
- `Vue3`的`API`設計是`Composition`（組合）風格的。
###  Options API 的弊端

`Options`類型的 `API`，資料、方法、計算屬性等，是分散在：`data`、`methods`、`computed`中的，若想新增或者修改一個需求，就需要分別修改：`data`、`methods`、`computed`，不便於維護和複用。

<img src="images/1696662197101-55d2b251-f6e5-47f4-b3f1-d8531bbf9279.gif" alt="1.gif" style="zoom:70%;border-radius:20px" /><img src="images/1696662200734-1bad8249-d7a2-423e-a3c3-ab4c110628be.gif" alt="2.gif" style="zoom:70%;border-radius:20px" />

### Composition API 的優勢

可以用函數的方式，更加優雅的組織代碼，讓相關功能的代碼更加有序的組織在一起。

<img src="images/1696662249851-db6403a1-acb5-481a-88e0-e1e34d2ef53a.gif" alt="3.gif" style="height:300px;border-radius:10px"  /><img src="images/1696662256560-7239b9f9-a770-43c1-9386-6cc12ef1e9c0.gif" alt="4.gif" style="height:300px;border-radius:10px"  />

> 說明：以上四張動圖原創作者：大帥老猿

## 3.2. 【拉開序幕的 setup】
### setup 概述
`setup`是`Vue3`中一個新的配置項，值是一個函數，它是 `Composition API` **“表演的舞臺**_**”**_，組件中所用到的：資料、方法、計算屬性、監視......等等，均配置在`setup`中。

特點如下：

- `setup`函數返回的物件中的內容，可直接在範本中使用。
- `setup`中訪問`this`是`undefined`。
- `setup`函數會在`beforeCreate`之前調用，它是“領先”所有鉤子執行的。
```vue
<template>
  <div class="person">
    <h2>姓名：{{name}}</h2>
    <h2>年齡：{{age}}</h2>
    <button @click="changeName">修改名字</button>
    <button @click="changeAge">年齡+1</button>
    <button @click="showTel">點我查看聯繫方式</button>
  </div>
</template>

<script lang="ts">
  export default {
    name:'Person',
    setup(){
      // 資料，原來寫在data中（注意：此時的name、age、tel資料都不是回應式資料）
      let name = '張三'
      let age = 18
      let tel = '13888888888'

      // 方法，原來寫在methods中
      function changeName(){
        name = 'zhang-san' //注意：此時這麼修改name頁面是不變化的
        console.log(name)
      }
      function changeAge(){
        age += 1 //注意：此時這麼修改age頁面是不變化的
        console.log(age)
      }
      function showTel(){
        alert(tel)
      }

      // 返回一個物件，物件中的內容，範本中可以直接使用
      return {name,age,tel,changeName,changeAge,showTel}
    }
  }
</script>
```
### setup 的返回值

- 若返回一個**物件**：則物件中的：屬性、方法等，在範本中均可以直接使用**（重點關注）。**
- 若返回一個**函數**：則可以自訂渲染內容，代碼如下：
```jsx
setup(){
  return ()=> '你好啊！'
}
```
### setup 與 Options API 的關係

- `Vue2` 的配置（`data`、`methos`......）中**可以訪問到** `setup`中的屬性、方法。
- 但在`setup`中**不能訪問到**`Vue2`的配置（`data`、`methos`......）。
- 如果與`Vue2`衝突，則`setup`優先。
### setup 語法糖
`setup`函數有一個語法糖，這個語法糖，可以讓我們把`setup`獨立出去，代碼如下：

```vue
<template>
  <div class="person">
    <h2>姓名：{{name}}</h2>
    <h2>年齡：{{age}}</h2>
    <button @click="changName">修改名字</button>
    <button @click="changAge">年齡+1</button>
    <button @click="showTel">點我查看聯繫方式</button>
  </div>
</template>

<script lang="ts">
  export default {
    name:'Person',
  }
</script>

<!-- 下麵的寫法是setup語法糖 -->
<script setup lang="ts">
  console.log(this) //undefined
  
  // 資料（注意：此時的name、age、tel都不是回應式資料）
  let name = '張三'
  let age = 18
  let tel = '13888888888'

  // 方法
  function changName(){
    name = '李四'//注意：此時這麼修改name頁面是不變化的
  }
  function changAge(){
    console.log(age)
    age += 1 //注意：此時這麼修改age頁面是不變化的
  }
  function showTel(){
    alert(tel)
  }
</script>
```
擴展：上述代碼，還需要編寫一個不寫`setup`的`script`標籤，去指定元件名字，比較麻煩，我們可以借助`vite`中的外掛程式簡化

1. 第一步：`npm i vite-plugin-vue-setup-extend -D`
2. 第二步：`vite.config.ts`
```jsx
import { defineConfig } from 'vite'
import VueSetupExtend from 'vite-plugin-vue-setup-extend'

export default defineConfig({
  plugins: [ VueSetupExtend() ]
})
```

3. 第三步：`<script setup lang="ts" name="Person">`
## 3.3. 【ref 創建：基本類型的回應式資料】

- **作用：**定義回應式變數。
- **語法：**`let xxx = ref(初始值)`。
- **返回值：**一個`RefImpl`的實例物件，簡稱`ref物件`或`ref`，`ref`物件的`value`**屬性是響應式的**。
- **注意點：**
   - `JS`中運算元據需要：`xxx.value`，但範本中不需要`.value`，直接使用即可。
   - 對於`let name = ref('張三')`來說，`name`不是回應式的，`name.value`是回應式的。
```vue
<template>
  <div class="person">
    <h2>姓名：{{name}}</h2>
    <h2>年齡：{{age}}</h2>
    <button @click="changeName">修改名字</button>
    <button @click="changeAge">年齡+1</button>
    <button @click="showTel">點我查看聯繫方式</button>
  </div>
</template>

<script setup lang="ts" name="Person">
  import {ref} from 'vue'
  // name和age是一個RefImpl的實例物件，簡稱ref物件，它們的value屬性是響應式的。
  let name = ref('張三')
  let age = ref(18)
  // tel就是一個普通的字串，不是響應式的
  let tel = '13888888888'

  function changeName(){
    // JS中操作ref物件時候需要.value
    name.value = '李四'
    console.log(name.value)

    // 注意：name不是回應式的，name.value是回應式的，所以如下代碼並不會引起頁面的更新。
    // name = ref('zhang-san')
  }
  function changeAge(){
    // JS中操作ref物件時候需要.value
    age.value += 1 
    console.log(age.value)
  }
  function showTel(){
    alert(tel)
  }
</script>
```
## 3.4. 【reactive 創建：物件類型的回應式資料】

- **作用：**定義一個**響應式物件**（基本類型不要用它，要用`ref`，否則報錯）
- **語法：**`let 響應式物件= reactive(源物件)`。
- **返回值：**一個`Proxy`的實例物件，簡稱：響應式物件。
- **注意點：**`reactive`定義的回應式資料是“深層次”的。
```vue
<template>
  <div class="person">
    <h2>汽車資訊：一台{{ car.brand }}汽車，價值{{ car.price }}萬</h2>
    <h2>遊戲列表：</h2>
    <ul>
      <li v-for="g in games" :key="g.id">{{ g.name }}</li>
    </ul>
    <h2>測試：{{obj.a.b.c.d}}</h2>
    <button @click="changeCarPrice">修改汽車價格</button>
    <button @click="changeFirstGame">修改第一遊戲</button>
    <button @click="test">測試</button>
  </div>
</template>

<script lang="ts" setup name="Person">
import { reactive } from 'vue'

// 數據
let car = reactive({ brand: '賓士', price: 100 })
let games = reactive([
  { id: 'ahsgdyfa01', name: '英雄聯盟' },
  { id: 'ahsgdyfa02', name: '王者榮耀' },
  { id: 'ahsgdyfa03', name: '原神' }
])
let obj = reactive({
  a:{
    b:{
      c:{
        d:666
      }
    }
  }
})

function changeCarPrice() {
  car.price += 10
}
function changeFirstGame() {
  games[0].name = '流星蝴蝶劍'
}
function test(){
  obj.a.b.c.d = 999
}
</script>
```
## 3.5. 【ref 創建：物件類型的回應式資料】

- 其實`ref`接收的資料可以是：**基本類型**、**物件類型**。
- 若`ref`接收的是物件類型，內部其實也是調用了`reactive`函數。
```vue
<template>
  <div class="person">
    <h2>汽車資訊：一台{{ car.brand }}汽車，價值{{ car.price }}萬</h2>
    <h2>遊戲列表：</h2>
    <ul>
      <li v-for="g in games" :key="g.id">{{ g.name }}</li>
    </ul>
    <h2>測試：{{obj.a.b.c.d}}</h2>
    <button @click="changeCarPrice">修改汽車價格</button>
    <button @click="changeFirstGame">修改第一遊戲</button>
    <button @click="test">測試</button>
  </div>
</template>

<script lang="ts" setup name="Person">
import { ref } from 'vue'

// 數據
let car = ref({ brand: '賓士', price: 100 })
let games = ref([
  { id: 'ahsgdyfa01', name: '英雄聯盟' },
  { id: 'ahsgdyfa02', name: '王者榮耀' },
  { id: 'ahsgdyfa03', name: '原神' }
])
let obj = ref({
  a:{
    b:{
      c:{
        d:666
      }
    }
  }
})

console.log(car)

function changeCarPrice() {
  car.value.price += 10
}
function changeFirstGame() {
  games.value[0].name = '流星蝴蝶劍'
}
function test(){
  obj.value.a.b.c.d = 999
}
</script>
```
## 3.6. 【ref 對比 reactive】
宏觀角度看：

> 1. `ref`用來定義：**基本類型資料**、**物件類型資料**；
>
> 2. `reactive`用來定義：**物件類型資料**。

- 區別：

> 1. `ref`創建的變數必須使用`.value`（可以使用`volar`外掛程式自動添加`.value`）。
>
>    <img src="images/自動補充value.png" alt="自動補充value" style="zoom:50%;border-radius:20px" /> 
>
> 2. `reactive`重新分配一個新物件，會**失去**響應式（可以使用`Object.assign`去整體替換）。

- 使用原則：
> 1. 若需要一個基本類型的回應式資料，必須使用`ref`。
> 2. 若需要一個響應式物件，層級不深，`ref`、`reactive`都可以。
> 3. 若需要一個響應式物件，且層級較深，推薦使用`reactive`。

## 3.7. 【toRefs 與 toRef】

- 作用：將一個響應式物件中的每一個屬性，轉換為`ref`物件。
- 備註：`toRefs`與`toRef`功能一致，但`toRefs`可以批量轉換。
- 語法如下：
```vue
<template>
  <div class="person">
    <h2>姓名：{{person.name}}</h2>
    <h2>年齡：{{person.age}}</h2>
    <h2>性別：{{person.gender}}</h2>
    <button @click="changeName">修改名字</button>
    <button @click="changeAge">修改年齡</button>
    <button @click="changeGender">修改性別</button>
  </div>
</template>

<script lang="ts" setup name="Person">
  import {ref,reactive,toRefs,toRef} from 'vue'

  // 數據
  let person = reactive({name:'張三', age:18, gender:'男'})
  
  // 通過toRefs將person物件中的n個屬性批量取出，且依然保持回應式的能力
  let {name,gender} =  toRefs(person)
  
  // 通過toRef將person物件中的gender屬性取出，且依然保持回應式的能力
  let age = toRef(person,'age')

  // 方法
  function changeName(){
    name.value += '~'
  }
  function changeAge(){
    age.value += 1
  }
  function changeGender(){
    gender.value = '女'
  }
</script>
```
## 3.8. 【computed】

作用：根據已有資料計算出新資料（和`Vue2`中的`computed`作用一致）。

<img src="images/computed.gif" style="zoom:20%;" />  

```vue
<template>
  <div class="person">
    姓：<input type="text" v-model="firstName"> <br>
    名：<input type="text" v-model="lastName"> <br>
    全名：<span>{{fullName}}</span> <br>
    <button @click="changeFullName">全名改為：li-si</button>
  </div>
</template>

<script setup lang="ts" name="App">
  import {ref,computed} from 'vue'

  let firstName = ref('zhang')
  let lastName = ref('san')

  // 計算屬性——唯讀取，不修改
  /* let fullName = computed(()=>{
    return firstName.value + '-' + lastName.value
  }) */

  // 計算屬性——既讀取又修改
  let fullName = computed({
    // 讀取
    get(){
      return firstName.value + '-' + lastName.value
    },
    // 修改
    set(val){
      console.log('有人修改了fullName',val)
      firstName.value = val.split('-')[0]
      lastName.value = val.split('-')[1]
    }
  })

  function changeFullName(){
    fullName.value = 'li-si'
  } 
</script>
```
## 3.9.【watch】

- 作用：監視資料的變化（和`Vue2`中的`watch`作用一致）
- 特點：`Vue3`中的`watch`只能監視以下**四種資料**：
> 1. `ref`定義的資料。
> 2. `reactive`定義的資料。
> 3. 函數返回一個值（`getter`函數）。
> 4. 一個包含上述內容的陣列。

我們在`Vue3`中使用`watch`的時候，通常會遇到以下幾種情況：
### * 情況一
監視`ref`定義的【基本類型】資料：直接寫資料名即可，監視的是其`value`值的改變。

```vue
<template>
  <div class="person">
    <h1>情況一：監視【ref】定義的【基本類型】資料</h1>
    <h2>當前求和為：{{sum}}</h2>
    <button @click="changeSum">點我sum+1</button>
  </div>
</template>

<script lang="ts" setup name="Person">
  import {ref,watch} from 'vue'
  // 數據
  let sum = ref(0)
  // 方法
  function changeSum(){
    sum.value += 1
  }
  // 監視，情況一：監視【ref】定義的【基本類型】資料
  const stopWatch = watch(sum,(newValue,oldValue)=>{
    console.log('sum變化了',newValue,oldValue)
    if(newValue >= 10){
      stopWatch()
    }
  })
</script>
```
### * 情況二
監視`ref`定義的【物件類型】資料：直接寫資料名，監視的是物件的【位址值】，若想監視物件內部的資料，要手動開啟深度監視。

> 注意：
>
> * 若修改的是`ref`定義的物件中的屬性，`newValue` 和 `oldValue` 都是新值，因為它們是同一個物件。
>
> * 若修改整個`ref`定義的物件，`newValue` 是新值， `oldValue` 是舊值，因為不是同一個對象了。

```vue
<template>
  <div class="person">
    <h1>情況二：監視【ref】定義的【物件類型】資料</h1>
    <h2>姓名：{{ person.name }}</h2>
    <h2>年齡：{{ person.age }}</h2>
    <button @click="changeName">修改名字</button>
    <button @click="changeAge">修改年齡</button>
    <button @click="changePerson">修改整個人</button>
  </div>
</template>

<script lang="ts" setup name="Person">
  import {ref,watch} from 'vue'
  // 數據
  let person = ref({
    name:'張三',
    age:18
  })
  // 方法
  function changeName(){
    person.value.name += '~'
  }
  function changeAge(){
    person.value.age += 1
  }
  function changePerson(){
    person.value = {name:'李四',age:90}
  }
  /* 
    監視，情況一：監視【ref】定義的【物件類型】資料，監視的是物件的位址值，若想監視物件內部屬性的變化，需要手動開啟深度監視
    watch的第一個參數是：被監視的資料
    watch的第二個參數是：監視的回檔
    watch的第三個參數是：配置物件（deep、immediate等等.....） 
  */
  watch(person,(newValue,oldValue)=>{
    console.log('person變化了',newValue,oldValue)
  },{deep:true})
  
</script>
```
### *  情況三
監視`reactive`定義的【物件類型】資料，且預設開啟了深度監視。
```vue
<template>
  <div class="person">
    <h1>情況三：監視【reactive】定義的【物件類型】資料</h1>
    <h2>姓名：{{ person.name }}</h2>
    <h2>年齡：{{ person.age }}</h2>
    <button @click="changeName">修改名字</button>
    <button @click="changeAge">修改年齡</button>
    <button @click="changePerson">修改整個人</button>
    <hr>
    <h2>測試：{{obj.a.b.c}}</h2>
    <button @click="test">修改obj.a.b.c</button>
  </div>
</template>

<script lang="ts" setup name="Person">
  import {reactive,watch} from 'vue'
  // 數據
  let person = reactive({
    name:'張三',
    age:18
  })
  let obj = reactive({
    a:{
      b:{
        c:666
      }
    }
  })
  // 方法
  function changeName(){
    person.name += '~'
  }
  function changeAge(){
    person.age += 1
  }
  function changePerson(){
    Object.assign(person,{name:'李四',age:80})
  }
  function test(){
    obj.a.b.c = 888
  }

  // 監視，情況三：監視【reactive】定義的【物件類型】資料，且預設是開啟深度監視的
  watch(person,(newValue,oldValue)=>{
    console.log('person變化了',newValue,oldValue)
  })
  watch(obj,(newValue,oldValue)=>{
    console.log('Obj變化了',newValue,oldValue)
  })
</script>
```
### * 情況四
監視`ref`或`reactive`定義的【物件類型】資料中的**某個屬性**，注意點如下：

1. 若該屬性值**不是**【物件類型】，需要寫成函數形式。
2. 若該屬性值是**依然**是【物件類型】，可直接編，也可寫成函數，建議寫成函數。

結論：監視的要是物件裡的屬性，那麼最好寫函數式，注意點：若是物件監視的是位址值，需要關注物件內部，需要手動開啟深度監視。

```vue
<template>
  <div class="person">
    <h1>情況四：監視【ref】或【reactive】定義的【物件類型】資料中的某個屬性</h1>
    <h2>姓名：{{ person.name }}</h2>
    <h2>年齡：{{ person.age }}</h2>
    <h2>汽車：{{ person.car.c1 }}、{{ person.car.c2 }}</h2>
    <button @click="changeName">修改名字</button>
    <button @click="changeAge">修改年齡</button>
    <button @click="changeC1">修改第一台車</button>
    <button @click="changeC2">修改第二台車</button>
    <button @click="changeCar">修改整個車</button>
  </div>
</template>

<script lang="ts" setup name="Person">
  import {reactive,watch} from 'vue'

  // 數據
  let person = reactive({
    name:'張三',
    age:18,
    car:{
      c1:'賓士',
      c2:'寶馬'
    }
  })
  // 方法
  function changeName(){
    person.name += '~'
  }
  function changeAge(){
    person.age += 1
  }
  function changeC1(){
    person.car.c1 = '奧迪'
  }
  function changeC2(){
    person.car.c2 = '大眾'
  }
  function changeCar(){
    person.car = {c1:'雅迪',c2:'愛瑪'}
  }

  // 監視，情況四：監視回應式物件中的某個屬性，且該屬性是基本類型的，要寫成函數式
  /* watch(()=> person.name,(newValue,oldValue)=>{
    console.log('person.name變化了',newValue,oldValue)
  }) */

  // 監視，情況四：監視響應式物件中的某個屬性，且該屬性是物件類型的，可以直接寫，也能寫函數，更推薦寫函數
  watch(()=>person.car,(newValue,oldValue)=>{
    console.log('person.car變化了',newValue,oldValue)
  },{deep:true})
</script>
```
### * 情況五
監視上述的多個資料
```vue
<template>
  <div class="person">
    <h1>情況五：監視上述的多個資料</h1>
    <h2>姓名：{{ person.name }}</h2>
    <h2>年齡：{{ person.age }}</h2>
    <h2>汽車：{{ person.car.c1 }}、{{ person.car.c2 }}</h2>
    <button @click="changeName">修改名字</button>
    <button @click="changeAge">修改年齡</button>
    <button @click="changeC1">修改第一台車</button>
    <button @click="changeC2">修改第二台車</button>
    <button @click="changeCar">修改整個車</button>
  </div>
</template>

<script lang="ts" setup name="Person">
  import {reactive,watch} from 'vue'

  // 數據
  let person = reactive({
    name:'張三',
    age:18,
    car:{
      c1:'賓士',
      c2:'寶馬'
    }
  })
  // 方法
  function changeName(){
    person.name += '~'
  }
  function changeAge(){
    person.age += 1
  }
  function changeC1(){
    person.car.c1 = '奧迪'
  }
  function changeC2(){
    person.car.c2 = '大眾'
  }
  function changeCar(){
    person.car = {c1:'雅迪',c2:'愛瑪'}
  }

  // 監視，情況五：監視上述的多個資料
  watch([()=>person.name,person.car],(newValue,oldValue)=>{
    console.log('person.car變化了',newValue,oldValue)
  },{deep:true})

</script>
```
## 3.10. 【watchEffect】

* 官網：立即運行一個函數，同時回應式地追蹤其依賴，並在依賴更改時重新執行該函數。

* `watch`對比`watchEffect`

  > 1. 都能監聽回應式資料的變化，不同的是監聽資料變化的方式不同
  >
  > 2. `watch`：要明確指出監視的資料
  >
  > 3. `watchEffect`：不用明確指出監視的資料（函數中用到哪些屬性，那就監視哪些屬性）。

* 示例代碼：

  ```vue
  <template>
    <div class="person">
      <h1>需求：水溫達到50℃，或水位達到20cm，則聯繫伺服器</h1>
      <h2 id="demo">水溫：{{temp}}</h2>
      <h2>水位：{{height}}</h2>
      <button @click="changePrice">水溫+1</button>
      <button @click="changeSum">水位+10</button>
    </div>
  </template>
  
  <script lang="ts" setup name="Person">
    import {ref,watch,watchEffect} from 'vue'
    // 數據
    let temp = ref(0)
    let height = ref(0)
  
    // 方法
    function changePrice(){
      temp.value += 10
    }
    function changeSum(){
      height.value += 1
    }
  
    // 用watch實現，需要明確的指出要監視：temp、height
    watch([temp,height],(value)=>{
      // 從value中獲取最新的temp值、height值
      const [newTemp,newHeight] = value
      // 室溫達到50℃，或水位達到20cm，立刻聯繫伺服器
      if(newTemp >= 50 || newHeight >= 20){
        console.log('聯繫伺服器')
      }
    })
  
    // 用watchEffect實現，不用
    const stopWtach = watchEffect(()=>{
      // 室溫達到50℃，或水位達到20cm，立刻聯繫伺服器
      if(temp.value >= 50 || height.value >= 20){
        console.log(document.getElementById('demo')?.innerText)
        console.log('聯繫伺服器')
      }
      // 水溫達到100，或水位達到50，取消監視
      if(temp.value === 100 || height.value === 50){
        console.log('清理了')
        stopWtach()
      }
    })
  </script>
  ```
  
  

## 3.11. 【標籤的 ref 屬性】

作用：用於註冊範本引用。

> * 用在普通`DOM`標籤上，獲取的是`DOM`節點。
>
> * 用在元件標籤上，獲取的是元件實例物件。

用在普通`DOM`標籤上：

```vue
<template>
  <div class="person">
    <h1 ref="title1">尚矽谷</h1>
    <h2 ref="title2">前端</h2>
    <h3 ref="title3">Vue</h3>
    <input type="text" ref="inpt"> <br><br>
    <button @click="showLog">點我列印內容</button>
  </div>
</template>

<script lang="ts" setup name="Person">
  import {ref} from 'vue'
  
  let title1 = ref()
  let title2 = ref()
  let title3 = ref()

  function showLog(){
    // 通過id獲取元素
    const t1 = document.getElementById('title1')
    // 列印內容
    console.log((t1 as HTMLElement).innerText)
    console.log((<HTMLElement>t1).innerText)
    console.log(t1?.innerText)
    
    /************************************/
    
    // 通過ref獲取元素
    console.log(title1.value)
    console.log(title2.value)
    console.log(title3.value)
  }
</script>
```

用在組件標籤上：

```vue
<!-- 父組件App.vue -->
<template>
  <Person ref="ren"/>
  <button @click="test">測試</button>
</template>

<script lang="ts" setup name="App">
  import Person from './components/Person.vue'
  import {ref} from 'vue'

  let ren = ref()

  function test(){
    console.log(ren.value.name)
    console.log(ren.value.age)
  }
</script>

<!-- 子組件Person.vue中要使用defineExpose暴露內容 -->
<script lang="ts" setup name="Person">
  import {ref,defineExpose} from 'vue'
  // 數據
  let name = ref('張三')
  let age = ref(18)
  /****************************/
  /****************************/
  // 使用defineExpose將元件中的資料交給外部
  defineExpose({name,age})
</script>
```


## 3.12. 【props】

> ```js
>// 定義一個介面，限制每個Person物件的格式
> export interface PersonInter {
>  id:string,
>  name:string,
>     age:number
>    }
>    
> // 定義一個自訂類型Persons
> export type Persons = Array<PersonInter>
> ```
> 
> `App.vue`中代碼：
>
> ```vue
><template>
>   <Person :list="persons"/>
> </template>
>   
> <script lang="ts" setup name="App">
>   import Person from './components/Person.vue'
>   import {reactive} from 'vue'
>     import {type Persons} from './types'
>   
>     let persons = reactive<Persons>([
>      {id:'e98219e12',name:'張三',age:18},
>       {id:'e98219e13',name:'李四',age:19},
>        {id:'e98219e14',name:'王五',age:20}
>      ])
>    </script>
>   
> ```
> 
> `Person.vue`中代碼：
>
> ```Vue
><template>
> <div class="person">
>  <ul>
>      <li v-for="item in list" :key="item.id">
>         {{item.name}}--{{item.age}}
>       </li>
>     </ul>
>    </div>
>    </template>
>   
> <script lang="ts" setup name="Person">
> import {defineProps} from 'vue'
> import {type PersonInter} from '@/types'
>   
>   // 第一種寫法：僅接收
> // const props = defineProps(['list'])
>   
>   // 第二種寫法：接收+限制類型
> // defineProps<{list:Persons}>()
>   
>   // 第三種寫法：接收+限制類型+指定預設值+限制必要性
> let props = withDefaults(defineProps<{list?:Persons}>(),{
>      list:()=>[{id:'asdasg01',name:'小豬佩奇',age:18}]
>   })
>    console.log(props)
>   </script>
>   ```
> 

## 3.13. 【生命週期】

* 概念：`Vue`元件實例在創建時要經歷一系列的初始化步驟，在此過程中`Vue`會在合適的時機，調用特定的函數，從而讓開發者有機會在特定階段運行自己的代碼，這些特定的函數統稱為：生命週期鉤子

* 規律：

  > 生命週期整體分為四個階段，分別是：**創建、掛載、更新、銷毀**，每個階段都有兩個鉤子，一前一後。

* `Vue2`的生命週期

  > 創建階段：`beforeCreate`、`created`
  >
  > 掛載階段：`beforeMount`、`mounted`
  >
  > 更新階段：`beforeUpdate`、`updated`
  >
  > 銷毀階段：`beforeDestroy`、`destroyed`

* `Vue3`的生命週期

  > 創建階段：`setup`
  >
  > 掛載階段：`onBeforeMount`、`onMounted`
  >
  > 更新階段：`onBeforeUpdate`、`onUpdated`
  >
  > 卸載階段：`onBeforeUnmount`、`onUnmounted`

* 常用的鉤子：`onMounted`(掛載完畢)、`onUpdated`(更新完畢)、`onBeforeUnmount`(卸載之前)

* 示例代碼：

  ```vue
  <template>
    <div class="person">
      <h2>當前求和為：{{ sum }}</h2>
      <button @click="changeSum">點我sum+1</button>
    </div>
  </template>
  
  <!-- vue3寫法 -->
  <script lang="ts" setup name="Person">
    import { 
      ref, 
      onBeforeMount, 
      onMounted, 
      onBeforeUpdate, 
      onUpdated, 
      onBeforeUnmount, 
      onUnmounted 
    } from 'vue'
  
    // 數據
    let sum = ref(0)
    // 方法
    function changeSum() {
      sum.value += 1
    }
    console.log('setup')
    // 生命週期鉤子
    onBeforeMount(()=>{
      console.log('掛載之前')
    })
    onMounted(()=>{
      console.log('掛載完畢')
    })
    onBeforeUpdate(()=>{
      console.log('更新之前')
    })
    onUpdated(()=>{
      console.log('更新完畢')
    })
    onBeforeUnmount(()=>{
      console.log('卸載之前')
    })
    onUnmounted(()=>{
      console.log('卸載完畢')
    })
  </script>
  ```

## 3.14. 【自訂hook】

- 什麼是`hook`？—— 本質是一個函數，把`setup`函數中使用的`Composition API`進行了封裝，類似於`vue2.x`中的`mixin`。

- 自訂`hook`的優勢：複用代碼, 讓`setup`中的邏輯更清楚易懂。

示例代碼：

- `useSum.ts`中內容如下：

  ```js
  import {ref,onMounted} from 'vue'
  
  export default function(){
    let sum = ref(0)
  
    const increment = ()=>{
      sum.value += 1
    }
    const decrement = ()=>{
      sum.value -= 1
    }
    onMounted(()=>{
      increment()
    })
  
    //向外部暴露資料
    return {sum,increment,decrement}
  }   
  ```
  
- `useDog.ts`中內容如下：

  ```js
  import {reactive,onMounted} from 'vue'
  import axios,{AxiosError} from 'axios'
  
  export default function(){
    let dogList = reactive<string[]>([])
  
    // 方法
    async function getDog(){
      try {
        // 發請求
        let {data} = await axios.get('https://dog.ceo/api/breed/pembroke/images/random')
        // 維護資料
        dogList.push(data.message)
      } catch (error) {
        // 處理錯誤
        const err = <AxiosError>error
        console.log(err.message)
      }
    }
  
    // 掛載鉤子
    onMounted(()=>{
      getDog()
    })
    
    //向外部暴露資料
    return {dogList,getDog}
  }
  ```

- 元件中具體使用：

  ```vue
  <template>
    <h2>當前求和為：{{sum}}</h2>
    <button @click="increment">點我+1</button>
    <button @click="decrement">點我-1</button>
    <hr>
    <img v-for="(u,index) in dogList.urlList" :key="index" :src="(u as string)"> 
    <span v-show="dogList.isLoading">載入中......</span><br>
    <button @click="getDog">再來一隻狗</button>
  </template>
  
  <script lang="ts">
    import {defineComponent} from 'vue'
  
    export default defineComponent({
      name:'App',
    })
  </script>
  
  <script setup lang="ts">
    import useSum from './hooks/useSum'
    import useDog from './hooks/useDog'
    
    let {sum,increment,decrement} = useSum()
    let {dogList,getDog} = useDog()
  </script>
  ```

    

---

# 4. 路由

## 4.1. 【對路由的理解】

<img src="images/image-20231018144351536.png" alt="image-20231018144351536" style="zoom:20%;border-radius:40px" /> 

## 4.2. 【基本切換效果】

- `Vue3`中要使用`vue-router`的最新版本，目前是`4`版本。

- 路由設定檔代碼如下：

  ```js
  import {createRouter,createWebHistory} from 'vue-router'
  import Home from '@/pages/Home.vue'
  import News from '@/pages/News.vue'
  import About from '@/pages/About.vue'
  
  const router = createRouter({
    history:createWebHistory(),
    routes:[
      {
        path:'/home',
        component:Home
      },
      {
        path:'/about',
        component:About
      }
    ]
  })
  export default router
  ```
* `main.ts`代碼如下：

  ```js
  import router from './router/index'
  app.use(router)
  
  app.mount('#app')
  ```

- `App.vue`代碼如下

  ```vue
  <template>
    <div class="app">
      <h2 class="title">Vue路由測試</h2>
      <!-- 導航區 -->
      <div class="navigate">
        <RouterLink to="/home" active-class="active">首頁</RouterLink>
        <RouterLink to="/news" active-class="active">新聞</RouterLink>
        <RouterLink to="/about" active-class="active">關於</RouterLink>
      </div>
      <!-- 展示區 -->
      <div class="main-content">
        <RouterView></RouterView>
      </div>
    </div>
  </template>
  
  <script lang="ts" setup name="App">
    import {RouterLink,RouterView} from 'vue-router'  
  </script>
  ```

## 4.3. 【兩個注意點】

> 1. 路由元件通常存放在`pages` 或 `views`資料夾，一般元件通常存放在`components`資料夾。
>
> 2. 通過點擊導航，視覺效果上“消失” 了的路由組件，預設是被**卸載**掉的，需要的時候再去**掛載**。

## 4.4.【路由器工作模式】

1. `history`模式

   > 優點：`URL`更加美觀，不帶有`#`，更接近傳統的網站`URL`。
   >
   > 缺點：後期專案上線，需要服務端配合處理路徑問題，否則刷新會有`404`錯誤。
   >
   > ```js
   > const router = createRouter({
   >    history:createWebHistory(), //history模式
   >    /******/
   > })
   > ```

2. `hash`模式

   > 優點：相容性更好，因為不需要伺服器端處理路徑。
   >
   > 缺點：`URL`帶有`#`不太美觀，且在`SEO`優化方面相對較差。
   >
   > ```js
   > const router = createRouter({
   >    history:createWebHashHistory(), //hash模式
   >    /******/
   > })
   > ```

## 4.5. 【to的兩種寫法】

```vue
<!-- 第一種：to的字串寫法 -->
<router-link active-class="active" to="/home">主頁</router-link>

<!-- 第二種：to的對象寫法 -->
<router-link active-class="active" :to="{path:'/home'}">Home</router-link>
```

## 4.6. 【命名路由】

作用：可以簡化路由跳轉及傳參（後面就講）。

給路由規則命名：

```js
routes:[
  {
    name:'zhuye',
    path:'/home',
    component:Home
  },
  {
    name:'xinwen',
    path:'/news',
    component:News,
  },
  {
    name:'guanyu',
    path:'/about',
    component:About
  }
]
```

跳轉路由：

```vue
<!--簡化前：需要寫完整的路徑（to的字串寫法） -->
<router-link to="/news/detail">跳轉</router-link>

<!--簡化後：直接通過名字跳轉（to的物件寫法配合name屬性） -->
<router-link :to="{name:'guanyu'}">跳轉</router-link>
```


## 4.7. 【嵌套路由】

1. 編寫`News`的子路由：`Detail.vue`

2. 配置路由規則，使用`children`配置項：

   ```ts
   const router = createRouter({
     history:createWebHistory(),
    routes:[
      {
        name:'zhuye',
        path:'/home',
        component:Home
      },
      {
        name:'xinwen',
        path:'/news',
        component:News,
        children:[
          {
            name:'xiang',
            path:'detail',
            component:Detail
          }
        ]
      },
      {
        name:'guanyu',
        path:'/about',
        component:About
      }
    ]
   })
   export default router
   ```
   
3. 跳轉路由（記得要加完整路徑）：

   ```vue
   <router-link to="/news/detail">xxxx</router-link>
   <!-- 或 -->
   <router-link :to="{path:'/news/detail'}">xxxx</router-link>
   ```

4. 記得去`Home`元件中預留一個`<router-view>`

   ```vue
   <template>
     <div class="news">
       <nav class="news-list">
         <RouterLink v-for="news in newsList" :key="news.id" :to="{path:'/news/detail'}">
           {{news.name}}
         </RouterLink>
       </nav>
       <div class="news-detail">
         <RouterView/>
       </div>
     </div>
   </template>
   ```

   

## 4.8. 【路由傳參】

### query參數

   1. 傳遞參數

      ```vue
      <!-- 跳轉並攜帶query參數（to的字串寫法） -->
      <router-link to="/news/detail?a=1&b=2&content=歡迎你">
        跳轉
      </router-link>
              
      <!-- 跳轉並攜帶query參數（to的對象寫法） -->
      <RouterLink 
        :to="{
          //name:'xiang', //用name也可以跳轉
          path:'/news/detail',
          query:{
            id:news.id,
            title:news.title,
            content:news.content
          }
        }"
      >
        {{news.title}}
      </RouterLink>
      ```

   2. 接收參數：

      ```js
      import {useRoute} from 'vue-router'
      const route = useRoute()
      // 列印query參數
      console.log(route.query)
      ```

### params參數

   1. 傳遞參數

      ```vue
      <!-- 跳轉並攜帶params參數（to的字串寫法） -->
      <RouterLink :to="`/news/detail/001/新聞001/內容001`">{{news.title}}</RouterLink>
              
      <!-- 跳轉並攜帶params參數（to的對象寫法） -->
      <RouterLink 
        :to="{
          name:'xiang', //用name跳轉
          params:{
            id:news.id,
            title:news.title,
            content:news.title
          }
        }"
      >
        {{news.title}}
      </RouterLink>
      ```

   2. 接收參數：

      ```js
      import {useRoute} from 'vue-router'
      const route = useRoute()
      // 列印params參數
      console.log(route.params)
      ```

> 備註1：傳遞`params`參數時，若使用`to`的物件寫法，必須使用`name`配置項，不能用`path`。
>
> 備註2：傳遞`params`參數時，需要提前在規則中占位元。

## 4.9. 【路由的props配置】

作用：讓路由元件更方便的收到參數（可以將路由參數作為`props`傳給元件）

```js
{
  name:'xiang',
  path:'detail/:id/:title/:content',
  component:Detail,

  // props的物件寫法，作用：把對象中的每一組key-value作為props傳給Detail元件
  // props:{a:1,b:2,c:3}, 

  // props的布林值寫法，作用：把收到了每一組params參數，作為props傳給Detail元件
  // props:true
  
  // props的函數寫法，作用：把返回的對象中每一組key-value作為props傳給Detail元件
  props(route){
    return route.query
  }
}
```

## 4.10. 【 replace屬性】

  1. 作用：控制路由跳轉時操作流覽器歷史記錄的模式。

  2. 流覽器的歷史記錄有兩種寫入方式：分別為```push```和```replace```：

     - ```push```是追加歷史記錄（預設值）。
     - `replace`是替換目前記錄。

  3. 開啟`replace`模式：

     ```vue
     <RouterLink replace .......>News</RouterLink>
     ```

## 4.11. 【程式設計式導航】

路由元件的兩個重要的屬性：`$route`和`$router`變成了兩個`hooks`

```js
import {useRoute,useRouter} from 'vue-router'

const route = useRoute()
const router = useRouter()

console.log(route.query)
console.log(route.parmas)
console.log(router.push)
console.log(router.replace)
```

## 4.12. 【重定向】

1. 作用：將特定的路徑，重新定向到已有路由。

2. 具體編碼：

   ```js
   {
       path:'/',
       redirect:'/about'
   }
   ```


# 5. pinia 

## 5.1【準備一個效果】

<img src="./images/pinia_example.gif" alt="pinia_example" style="zoom:30%;border:3px solid" /> 

## 5.2【搭建 pinia 環境】

第一步：`npm install pinia`

第二步：操作`src/main.ts`

```ts
import { createApp } from 'vue'
import App from './App.vue'

/* 引入createPinia，用於創建pinia */
import { createPinia } from 'pinia'

/* 創建pinia */
const pinia = createPinia()
const app = createApp(App)

/* 使用外掛程式 */{}
app.use(pinia)
app.mount('#app')
```

此時開發者工具中已經有了`pinia`選項

<img src="https://cdn.nlark.com/yuque/0/2023/png/35780599/1684309952481-c67f67f9-d1a3-4d69-8bd6-2b381e003f31.png" style="zoom:80%;border:1px solid black;border-radius:10px" />

## 5.3【存儲+讀取資料】

1. `Store`是一個保存：**狀態**、**業務邏輯** 的實體，每個元件都可以**讀取**、**寫入**它。

2. 它有三個概念：`state`、`getter`、`action`，相當於組件中的： `data`、 `computed` 和 `methods`。

3. 具體編碼：`src/store/count.ts`

   ```ts
   // 引入defineStore用於創建store
   import {defineStore} from 'pinia'
   
   // 定義並暴露一個store
   export const useCountStore = defineStore('count',{
     // 動作
     actions:{},
     // 狀態
     state(){
       return {
         sum:6
       }
     },
     // 計算
     getters:{}
   })
   ```

4. 具體編碼：`src/store/talk.ts`

   ```js
   // 引入defineStore用於創建store
   import {defineStore} from 'pinia'
   
   // 定義並暴露一個store
   export const useTalkStore = defineStore('talk',{
     // 動作
     actions:{},
     // 狀態
     state(){
       return {
         talkList:[
           {id:'yuysada01',content:'你今天有點怪，哪裡怪？怪好看的！'},
            {id:'yuysada02',content:'草莓、藍莓、蔓越莓，你想我了沒？'},
           {id:'yuysada03',content:'心裡給你留了一塊地，我的死心塌地'}
         ]
       }
     },
     // 計算
     getters:{}
   })
   ```
   
5. 元件中使用`state`中的資料

   ```vue
   <template>
     <h2>當前求和為：{{ sumStore.sum }}</h2>
   </template>
   
   <script setup lang="ts" name="Count">
     // 引入對應的useXxxxxStore 
     import {useSumStore} from '@/store/sum'
     
     // 調用useXxxxxStore得到對應的store
     const sumStore = useSumStore()
   </script>
   ```

   ```vue
   <template>
    <ul>
       <li v-for="talk in talkStore.talkList" :key="talk.id">
         {{ talk.content }}
       </li>
     </ul>
   </template>
   
   <script setup lang="ts" name="Count">
     import axios from 'axios'
     import {useTalkStore} from '@/store/talk'
   
     const talkStore = useTalkStore()
   </script>
   ```

   

## 5.4.【修改資料】(三種方式)

1. 第一種修改方式，直接修改

   ```ts
   countStore.sum = 666
   ```

2. 第二種修改方式：批量修改

   ```ts
   countStore.$patch({
     sum:999,
     school:'atguigu'
   })
   ```

3. 第三種修改方式：借助`action`修改（`action`中可以編寫一些業務邏輯）

   ```js
   import { defineStore } from 'pinia'
   
   export const useCountStore = defineStore('count', {
     /*************/
     actions: {
       //加
       increment(value:number) {
         if (this.sum < 10) {
           //操作countStore中的sum
           this.sum += value
         }
       },
       //減
       decrement(value:number){
         if(this.sum > 1){
           this.sum -= value
         }
       }
     },
     /*************/
   })
   ```

4. 元件中調用`action`即可

   ```js
   // 使用countStore
   const countStore = useCountStore()
   
   // 調用對應action
   countStore.incrementOdd(n.value)
   ```

## 5.5.【storeToRefs】

- 借助`storeToRefs`將`store`中的資料轉為`ref`物件，方便在範本中使用。
- 注意：`pinia`提供的`storeToRefs`只會將資料做轉換，而`Vue`的`toRefs`會轉換`store`中資料。

```vue
<template>
  <div class="count">
    <h2>當前求和為：{{sum}}</h2>
  </div>
</template>

<script setup lang="ts" name="Count">
  import { useCountStore } from '@/store/count'
  /* 引入storeToRefs */
  import { storeToRefs } from 'pinia'

  /* 得到countStore */
  const countStore = useCountStore()
  /* 使用storeToRefs轉換countStore，隨後解構 */
  const {sum} = storeToRefs(countStore)
</script>

```

## 5.6.【getters】

  1. 概念：當`state`中的資料，需要經過處理後再使用時，可以使用`getters`配置。

  2. 追加```getters```配置。

     ```js
     // 引入defineStore用於創建store
     import {defineStore} from 'pinia'
     
     // 定義並暴露一個store
     export const useCountStore = defineStore('count',{
       // 動作
       actions:{
         /************/
       },
       // 狀態
       state(){
         return {
           sum:1,
           school:'atguigu'
         }
       },
       // 計算
       getters:{
         bigSum:(state):number => state.sum *10,
         upperSchool():string{
           return this. school.toUpperCase()
         }
       }
     })
     ```

  3. 元件中讀取資料：

     ```js
     const {increment,decrement} = countStore
     let {sum,school,bigSum,upperSchool} = storeToRefs(countStore)
     ```

     

## 5.7.【$subscribe】

通過 store 的 `$subscribe()` 方法偵聽 `state` 及其變化

```ts
talkStore.$subscribe((mutate,state)=>{
  console.log('LoveTalk',mutate,state)
  localStorage.setItem('talk',JSON.stringify(talkList.value))
})
```


## 5.8. 【store組合式寫法】

```ts
import {defineStore} from 'pinia'
import axios from 'axios'
import {nanoid} from 'nanoid'
import {reactive} from 'vue'

export const useTalkStore = defineStore('talk',()=>{
  // talkList就是state
  const talkList = reactive(
    JSON.parse(localStorage.getItem('talkList') as string) || []
  )

  // getATalk函數相當於action
  async function getATalk(){
    // 發請求，下麵這行的寫法是：連續解構賦值+重命名
    let {data:{content:title}} = await axios.get('https://api.uomg.com/api/rand.qinghua?format=json')
    // 把請求回來的字串，包裝成一個物件
    let obj = {id:nanoid(),title}
    // 放到陣列中
    talkList.unshift(obj)
  }
  return {talkList,getATalk}
})
```


# 6. 組件通信

**`Vue3`組件通信和`Vue2`的區別：**

* 移出事件匯流排，使用`mitt`代替。

- `vuex`換成了`pinia`。
- 把`.sync`優化到了`v-model`裡面了。
- 把`$listeners`所有的東西，合併到`$attrs`中了。
- `$children`被砍掉了。

**常見搭配形式：**

<img src="images/image-20231119185900990.png" alt="image-20231119185900990" style="zoom:60%;" /> 

## 6.1. 【props】

概述：`props`是使用頻率最高的一種通信方式，常用與 ：**父 ↔ 子**。

- 若 **父傳子**：屬性值是**非函數**。
- 若 **子傳父**：屬性值是**函數**。

父組件：

```vue
<template>
  <div class="father">
    <h3>父組件，</h3>
    <h4>我的車：{{ car }}</h4>
    <h4>兒子給的玩具：{{ toy }}</h4>
    <Child :car="car" :getToy="getToy"/>
  </div>
</template>

<script setup lang="ts" name="Father">
  import Child from './Child.vue'
  import { ref } from "vue";
  // 數據
  const car = ref('賓士')
  const toy = ref()
  // 方法
  function getToy(value:string){
    toy.value = value
  }
</script>
```

子組件

```vue
<template>
  <div class="child">
    <h3>子組件</h3>
    <h4>我的玩具：{{ toy }}</h4>
    <h4>父給我的車：{{ car }}</h4>
    <button @click="getToy(toy)">玩具給父親</button>
  </div>
</template>

<script setup lang="ts" name="Child">
  import { ref } from "vue";
  const toy = ref('奧特曼')
  
  defineProps(['car','getToy'])
</script>
```

## 6.2. 【自訂事件】

1. 概述：自訂事件常用於：**子 => 父。**
2. 注意區分好：原生事件、自訂事件。

- 原生事件：
  - 事件名是特定的（`click`、`mosueenter`等等） 
  - 事件物件`$event`: 是包含事件相關資訊的物件（`pageX`、`pageY`、`target`、`keyCode`）
- 自訂事件：
  - 事件名是任意名稱
  - <strong style="color:red">事件物件`$event`: 是調用`emit`時所提供的資料，可以是任意類型！！！</strong >

3. 示例：

   ```html
   <!--在父元件中，給子元件綁定自訂事件：-->
   <Child @send-toy="toy = $event"/>
   
   <!--注意區分原生事件與自訂事件中的$event-->
   <button @click="toy = $event">測試</button>
   ```

   ```js
   //子組件中，觸發事件：
   this.$emit('send-toy', 具體資料)
   ```

## 6.3. 【mitt】

概述：與消息訂閱與發佈（`pubsub`）功能類似，可以實現任意元件間通信。

安裝`mitt`

```shell
npm i mitt
```

新建文件：`src\utils\emitter.ts`

```javascript
// 引入mitt 
import mitt from "mitt";

// 創建emitter
const emitter = mitt()

/*
  // 綁定事件
  emitter.on('abc',(value)=>{
    console.log('abc事件被觸發',value)
  })
  emitter.on('xyz',(value)=>{
    console.log('xyz事件被觸發',value)
  })

  setInterval(() => {
    // 觸發事件
    emitter.emit('abc',666)
    emitter.emit('xyz',777)
  }, 1000);

  setTimeout(() => {
    // 清理事件
    emitter.all.clear()
  }, 3000); 
*/

// 創建並暴露mitt
export default emitter
```

接收資料的元件中：綁定事件、同時在銷毀前解綁事件：

```typescript
import emitter from "@/utils/emitter";
import { onUnmounted } from "vue";

// 綁定事件
emitter.on('send-toy',(value)=>{
  console.log('send-toy事件被觸發',value)
})

onUnmounted(()=>{
  // 解綁事件
  emitter.off('send-toy')
})
```

【第三步】：提供資料的元件，在合適的時候觸發事件

```javascript
import emitter from "@/utils/emitter";

function sendToy(){
  // 觸發事件
  emitter.emit('send-toy',toy.value)
}
```

**注意這個重要的內置關係，匯流排依賴著這個內置關係**

## 6.4.【v-model】

1. 概述：實現 **父↔子** 之間相互通信。

2. 前序知識 —— `v-model`的本質

   ```vue
   <!-- 使用v-model指令 -->
   <input type="text" v-model="userName">
   
   <!-- v-model的本質是下面這行代碼 -->
   <input 
     type="text" 
     :value="userName" 
     @input="userName =(<HTMLInputElement>$event.target).value"
   >
   ```

3. 組件標籤上的`v-model`的本質：`:moldeValue` ＋ `update:modelValue`事件。

   ```vue
   <!-- 元件標籤上使用v-model指令 -->
   <AtguiguInput v-model="userName"/>
   
   <!-- 組件標籤上v-model的本質 -->
   <AtguiguInput :modelValue="userName" @update:model-value="userName = $event"/>
   ```

   `AtguiguInput`組件中：

   ```vue
   <template>
     <div class="box">
       <!--將接收的value值賦給input元素的value屬性，目的是：為了呈現資料 -->
      <!--給input元素綁定原生input事件，觸發input事件時，進而觸發update:model-value事件-->
       <input 
          type="text" 
          :value="modelValue" 
          @input="emit('update:model-value',$event.target.value)"
       >
     </div>
   </template>
   
   <script setup lang="ts" name="AtguiguInput">
     // 接收props
     defineProps(['modelValue'])
     // 聲明事件
     const emit = defineEmits(['update:model-value'])
   </script>
   ```

4. 也可以更換`value`，例如改成`abc`

   ```vue
   <!-- 也可以更換value，例如改成abc-->
   <AtguiguInput v-model:abc="userName"/>
   
   <!-- 上面代碼的本質如下 -->
   <AtguiguInput :abc="userName" @update:abc="userName = $event"/>
   ```

   `AtguiguInput`組件中：

   ```vue
   <template>
     <div class="box">
       <input 
          type="text" 
          :value="abc" 
          @input="emit('update:abc',$event.target.value)"
       >
     </div>
   </template>
   
   <script setup lang="ts" name="AtguiguInput">
     // 接收props
     defineProps(['abc'])
     // 聲明事件
     const emit = defineEmits(['update:abc'])
   </script>
   ```

5. 如果`value`可以更換，那麼就可以在元件標籤上多次使用`v-model`

   ```vue
   <AtguiguInput v-model:abc="userName" v-model:xyz="password"/>
   ```

   

## 6.5.【$attrs 】

1. 概述：`$attrs`用於實現**當前元件的父元件**，向**當前元件的子元件**通信（**祖→孫**）。

2. 具體說明：`$attrs`是一個物件，包含所有父元件傳入的標籤屬性。

   >  注意：`$attrs`會自動排除`props`中聲明的屬性(可以認為聲明過的 `props` 被子元件自己“消費”了)

父組件：

```vue
<template>
  <div class="father">
    <h3>父組件</h3>
    <Child :a="a" :b="b" :c="c" :d="d" v-bind="{x:100,y:200}" :updateA="updateA"/>
  </div>
</template>

<script setup lang="ts" name="Father">
  import Child from './Child.vue'
  import { ref } from "vue";
  let a = ref(1)
  let b = ref(2)
  let c = ref(3)
  let d = ref(4)

  function updateA(value){
    a.value = value
  }
</script>
```

子組件：

```vue
<template>
  <div class="child">
    <h3>子組件</h3>
    <GrandChild v-bind="$attrs"/>
  </div>
</template>

<script setup lang="ts" name="Child">
  import GrandChild from './GrandChild.vue'
</script>
```

孫組件：

```vue
<template>
  <div class="grand-child">
    <h3>孫組件</h3>
    <h4>a：{{ a }}</h4>
    <h4>b：{{ b }}</h4>
    <h4>c：{{ c }}</h4>
    <h4>d：{{ d }}</h4>
    <h4>x：{{ x }}</h4>
    <h4>y：{{ y }}</h4>
    <button @click="updateA(666)">點我更新A</button>
  </div>
</template>

<script setup lang="ts" name="GrandChild">
  defineProps(['a','b','c','d','x','y','updateA'])
</script>
```

## 6.6. 【$refs、$parent】

1. 概述：

   * `$refs`用於 ：**父→子。**
   * `$parent`用於：**子→父。**

2. 原理如下：

   | 屬性      | 說明                                                     |
   | --------- | -------------------------------------------------------- |
   | `$refs`   | 值為物件，包含所有被`ref`屬性標識的`DOM`元素或元件實例。 |
   | `$parent` | 值為物件，當前元件的父元件實例物件。                     |

## 6.7. 【provide、inject】

1. 概述：實現**祖孫組件**直接通信

2. 具體使用：

   * 在祖先元件中通過`provide`配置向後代元件提供資料
   * 在後代元件中通過`inject`配置來聲明接收資料

4. 具體編碼：

   【第一步】父元件中，使用`provide`提供資料

   ```vue
   <template>
     <div class="father">
       <h3>父組件</h3>
       <h4>資產：{{ money }}</h4>
       <h4>汽車：{{ car }}</h4>
       <button @click="money += 1">資產+1</button>
       <button @click="car.price += 1">汽車價格+1</button>
       <Child/>
     </div>
   </template>
   
   <script setup lang="ts" name="Father">
     import Child from './Child.vue'
     import { ref,reactive,provide } from "vue";
     // 數據
     let money = ref(100)
     let car = reactive({
       brand:'賓士',
       price:100
     })
     // 用於更新money的方法
     function updateMoney(value:number){
       money.value += value
     }
     // 提供資料
     provide('moneyContext',{money,updateMoney})
     provide('car',car)
   </script>
   ```
   
   > 注意：子組件中不用編寫任何東西，是不受到任何打擾的
   
   【第二步】孫元件中使用`inject`配置項接受資料。
   
   ```vue
   <template>
     <div class="grand-child">
       <h3>我是孫組件</h3>
       <h4>資產：{{ money }}</h4>
       <h4>汽車：{{ car }}</h4>
       <button @click="updateMoney(6)">點我</button>
     </div>
   </template>
   
   <script setup lang="ts" name="GrandChild">
     import { inject } from 'vue';
     // 注入數據
    let {money,updateMoney} = inject('moneyContext',{money:0,updateMoney:(x:number)=>{}})
     let car = inject('car')
</script>
   ```

## 6.8. 【pinia】

參考之前`pinia`部分的講解

## 6.9. 【slot】

### 1. 默認插槽

![img](http://49.232.112.44/images/default_slot.png)

```vue
父組件中：
        <Category title="今日熱門遊戲">
          <ul>
            <li v-for="g in games" :key="g.id">{{ g.name }}</li>
          </ul>
        </Category>
子組件中：
        <template>
          <div class="item">
            <h3>{{ title }}</h3>
            <!-- 默認插槽 -->
            <slot></slot>
          </div>
        </template>
```

### 2. 具名插槽

```vue
父組件中：
        <Category title="今日熱門遊戲">
          <template v-slot:s1>
            <ul>
              <li v-for="g in games" :key="g.id">{{ g.name }}</li>
            </ul>
          </template>
          <template #s2>
            <a href="">更多</a>
          </template>
        </Category>
子組件中：
        <template>
          <div class="item">
            <h3>{{ title }}</h3>
            <slot name="s1"></slot>
            <slot name="s2"></slot>
          </div>
        </template>
```

### 3. 作用域插槽 

1. 理解：<span style="color:red">資料在元件的自身，但根據資料生成的結構需要元件的使用者來決定。</span>（新聞資料在`News`元件中，但使用資料所遍歷出來的結構由`App`元件決定）

3. 具體編碼：

   ```
   vue
   父組件中：
         <Game v-slot="params">
         <!-- <Game v-slot:default="params"> -->
         <!-- <Game #default="params"> -->
           <ul>
             <li v-for="g in params.games" :key="g.id">{{ g.name }}</li>
           </ul>
         </Game>
   
   子組件中：
         <template>
           <div class="category">
             <h2>今日遊戲榜單</h2>
             <slot :games="games" a="哈哈"></slot>
           </div>
         </template>
   
         <script setup lang="ts" name="Category">
           import {reactive} from 'vue'
           let games = reactive([
             {id:'asgdytsa01',name:'英雄聯盟'},
             {id:'asgdytsa02',name:'王者榮耀'},
             {id:'asgdytsa03',name:'紅色警戒'},
             {id:'asgdytsa04',name:'鬥羅大陸'}
           ])
         </script>
   ```


# 7. 其它 API

## 7.1.【shallowRef 與 shallowReactive 】

### `shallowRef`

1. 作用：創建一個回應式資料，但只對頂層屬性進行回應式處理。

2. 用法：

   ```js
   let myVar = shallowRef(initialValue);
   ```

3. 特點：只跟蹤引用值的變化，不關心值內部的屬性變化。

### `shallowReactive`

1. 作用：創建一個淺層響應式物件，只會使物件的最頂層屬性變成響應式的，物件內部的嵌套屬性則不會變成響應式的

2. 用法：

   ```js
   const myObj = shallowReactive({ ... });
   ```

3. 特點：物件的頂層屬性是響應式的，但嵌套物件的屬性不是。

### 總結

> 通過使用 [`shallowRef()`](https://cn.vuejs.org/api/reactivity-advanced.html#shallowref) 和 [`shallowReactive()`](https://cn.vuejs.org/api/reactivity-advanced.html#shallowreactive) 來繞開深度回應。淺層式 `API` 創建的狀態只在其頂層是回應式的，對所有深層的物件不會做任何處理，避免了對每一個內部屬性做回應式所帶來的性能成本，這使得屬性的訪問變得更快，可提升性能。


## 7.2.【readonly 與 shallowReadonly】

### **`readonly`**

1. 作用：用於創建一個物件的深唯讀副本。

2. 用法：

   ```js
   const original = reactive({ ... });
   const readOnlyCopy = readonly(original);
   ```

3. 特點：

   * 物件的所有嵌套屬性都將變為唯讀。
   * 任何嘗試修改這個物件的操作都會被阻止（在開發模式下，還會在控制台中發出警告）。

4. 應用場景：
   * 創建不可變的狀態快照。
   * 保護全域狀態或配置不被修改。

### **`shallowReadonly`**

1. 作用：與 `readonly` 類似，但只作用於物件的頂層屬性。

2. 用法：

   ```js
   const original = reactive({ ... });
   const shallowReadOnlyCopy = shallowReadonly(original);
   ```

3. 特點：

   * 只將物件的頂層屬性設置為唯讀，物件內部的嵌套屬性仍然是可變的。

   * 適用於只需保護物件頂層屬性的場景。

     

## 7.3.【toRaw 與 markRaw】

### `toRaw`

1. 作用：用於獲取一個響應式物件的原始物件， `toRaw` 返回的物件不再是回應式的，不會觸發視圖更新。

   > 官網描述：這是一個可以用於臨時讀取而不引起代理訪問/跟蹤開銷，或是寫入而不觸發更改的特殊方法。不建議保存對原始物件的持久引用，請謹慎使用。

   > 何時使用？ —— 在需要將回應式物件傳遞給非 `Vue` 的庫或外部系統時，使用 `toRaw` 可以確保它們收到的是普通物件

2. 具體編碼：

   ```js
   import { reactive,toRaw,markRaw,isReactive } from "vue";
   
   /* toRaw */
   // 響應式物件
   let person = reactive({name:'tony',age:18})
   // 原始對象
   let rawPerson = toRaw(person)
   
   
   /* markRaw */
   let citysd = markRaw([
     {id:'asdda01',name:'北京'},
     {id:'asdda02',name:'上海'},
     {id:'asdda03',name:'天津'},
     {id:'asdda04',name:'重慶'}
   ])
   // 根據原始物件citys去創建響應式物件citys2 —— 創建失敗，因為citys被markRaw標記了
   let citys2 = reactive(citys)
   console.log(isReactive(person))
   console.log(isReactive(rawPerson))
   console.log(isReactive(citys))
   console.log(isReactive(citys2))
   ```

### `markRaw`

1. 作用：標記一個物件，使其**永遠不會**變成響應式的。

   > 例如使用`mockjs`時，為了防止誤把`mockjs`變為回應式物件，可以使用 `markRaw` 去標記`mockjs`

2. 編碼：

   ```js
   /* markRaw */
   let citys = markRaw([
     {id:'asdda01',name:'北京'},
     {id:'asdda02',name:'上海'},
     {id:'asdda03',name:'天津'},
     {id:'asdda04',name:'重慶'}
   ])
   // 根據原始物件citys去創建響應式物件citys2 —— 創建失敗，因為citys被markRaw標記了
   let citys2 = reactive(citys)
   ```

## 7.4.【customRef】

作用：創建一個自訂的`ref`，並對其依賴項跟蹤和更新觸發進行邏輯控制。

實現防抖效果（`useSumRef.ts`）：

```typescript
import {customRef } from "vue";

export default function(initValue:string,delay:number){
  let msg = customRef((track,trigger)=>{
    let timer:number
    return {
      get(){
        track() // 告訴Vue資料msg很重要，要對msg持續關注，一旦變化就更新
        return initValue
      },
      set(value){
        clearTimeout(timer)
        timer = setTimeout(() => {
          initValue = value
          trigger() //通知Vue資料msg變化了
        }, delay);
      }
    }
  }) 
  return {msg}
}
```

元件中使用：




# 8. Vue3新組件

## 8.1. 【Teleport】

- 什麼是Teleport？—— Teleport 是一種能夠將我們的**元件html結構**移動到指定位置的技術。

```html
<teleport to='body' >
    <div class="modal" v-show="isShow">
      <h2>我是一個彈窗</h2>
      <p>我是彈窗中的一些內容</p>
      <button @click="isShow = false">關閉彈窗</button>
    </div>
</teleport>
```

## 8.2. 【Suspense】

-  等待非同步裝置時渲染一些額外內容，讓應用有更好的用戶體驗 
-  使用步驟： 
   -  非同步引入元件
   -  使用`Suspense`包裹元件，並配置好`default` 與 `fallback`

```tsx
import { defineAsyncComponent,Suspense } from "vue";
const Child = defineAsyncComponent(()=>import('./Child.vue'))
```

```vue
<template>
    <div class="app">
        <h3>我是App組件</h3>
        <Suspense>
          <template v-slot:default>
            <Child/>
          </template>
          <template v-slot:fallback>
            <h3>載入中.......</h3>
          </template>
        </Suspense>
    </div>
</template>
```


## 8.3.【全域API轉移到應用物件】

- `app.component`
- `app.config`
- `app.directive`
- `app.mount`
- `app.unmount`
- `app.use`

## 8.4.【其他】

- 過渡類名 `v-enter` 修改為 `v-enter-from`、過渡類名 `v-leave` 修改為 `v-leave-from`。

- `keyCode` 作為 `v-on` 修飾符的支持。

- `v-model` 指令在元件上的使用已經被重新設計，替換掉了 `v-bind.sync。`

- `v-if` 和 `v-for` 在同一個元素身上使用時的優先順序發生了變化。

- 移除了`$on`、`$off` 和 `$once` 實例方法。

- 移除了篩檢程式 `filter`。

- 移除了`$children` 實例 `propert`。

  ......


