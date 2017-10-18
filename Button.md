## General
This component implement button on the page. Component may get additional properties and work with `v-on:click`/`@click` method from 'parent'.

To use component, you should enter `<u-btn>` in your code.

### Options
Additional options bellow:

|Property name|Default|Value|Description|Params|
|---|---|---|---|---|
|name|`defaultBtnName`|String|Button name|Can be any|
|size|`md`|String|Button size|`sm`-small, `md` - medium, `lg` - large|
|color|`dark-blue`|String|Set button color|`orange`, `silver`, `blue-gray`, `dark-blue`, `space-gray`|
|iname|`-`|String|Set icon to the button|Use icon name from MDI (install it additionaly)|
|loader|`false`|Boolen|Add loader on button|Has no additional params|

### Properties
Properties for button bellow:

|Property name|Default|Description|
|---|---|---|
|disabled|`false`|Make button disabled|
|inline|`false`|Set several button inline|
|flat|`false`|Change button view to outline/flat|
|block|`false`|Set button property to `block`|
|ir|`false`|Move icon if set icon name to the right|

### Code example
#### Color
```vue
<u-btn color='orange'>Medium (10px 20px)</u-btn>
<u-btn color='silver'>Medium (10px 20px)</u-btn>
<u-btn color='blue-gray'>Medium (10px 20px)</u-btn>
<u-btn color='dark-blue'>Medium (10px 20px)</u-btn>
<u-btn color='space-gray'>Medium (10px 20px)</u-btn>
```
#### Size
```vue
<u-btn color='space-gray' size='lg'>Big size (15px 30px)</u-btn>
<u-btn color='dark-blue' size='md'>Medium (10px 20px)</u-btn>
<u-btn color='blue-gray' size='sm'>Small (5px 15px)</u-btn>
```
#### Icon + Disabled + inline
```vue
<u-btn color='orange' disabled inline>Medium (10px 20px)</u-btn>
<u-btn iname="account-location" color='orange' inline>Medium (10px 20px)</u-btn>
<u-btn iname="cloud" ir color='orange' inline>Medium (10px 20px)</u-btn>
```
#### Outline/Flat + Click method
```vue
<u-btn color='orange' flat inline @click='test("Flat orange")'>Medium size (10px 20px)</u-btn>
<u-btn color='silver' flat inline @click='test("Flat silver")'>Medium size (10px 20px)</u-btn>
<u-btn color='blue-gray' flat inline @click='test("Flat blue-gray")'>Medium size (10px 20px)</u-btn>
<u-btn color='dark-blue' flat inline @click='test("Flat dark-blue")'>Medium size (10px 20px)</u-btn>
<u-btn color='space-gray' flat inline @click='test("Flat space-gray")'>Medium size (10px 20px)</u-btn>
```
#### Block
```vue
<div class="divWidth" id="div1" style="width: 10%;>
  <u-btn color='dark-blue' block size='lg'>Big size (15px 30px)</u-btn>
</div>
<div class="divWidth" id="div2" style="width: 59%;>
  <u-btn color='dark-blue' block size='lg'>Big size (15px 30px)</u-btn>
</div>
<div class="divWidth" id="div3" style="width: 30%;>
  <u-btn color='dark-blue' block size='lg'>Big size (15px 30px)</u-btn>
</div>
<u-btn color='dark-blue' block size='lg'>Big size (15px 30px)</u-btn>
```
#### Loader
```vue
<u-btn color='orange' :loader="loading1" size='lg'>Big size (15px 30px)</u-btn>
<u-btn color='orange' :loader="loading2" size='md'>Medium size (10px 20px)</u-btn>
<u-btn color='orange' :loader="loading3" size='sm'>Small size (5px 15px)</u-btn>
```
```js
data(){
  return{
    loading1: true,
    loading2: true,
    loading3: true,
  }
},
mounted(){
  setTimeout(()=>{
    this.loading1 = false;
  }, 1500)
  setTimeout(()=>{
    this.loading2 = false;
  }, 3500)
}
```

### Screenshots
#### Color
![Colored button](https://i.imgur.com/We84mFg.png)
#### Size
![Button different sizes](https://i.imgur.com/JT2rIIZ.png)
#### Icon + Disabled + inline
![Mix buttons](https://i.imgur.com/KDgcnk0.png)
#### Outline/Flat + Click method
![Flat button](https://i.imgur.com/TSDMC3I.png)
#### Block
![Block button](https://i.imgur.com/8dCkf1N.png)
#### Loader
![Button with loader](https://i.imgur.com/3fcmZIm.png)