## General
This component implement input/textarea field on the page with default css-styles. it can get some properties and work with `v-model` from 'parent'.

To use text field component, you should enter `<u-input>` in your code.

### Options
This component has options bellow:

|Property name|Default|Value|Description|
|---|---|---|---|
|name|`defaultName`|String|Field's name|
|label|-|String|Label of the field|
|value|-|String|Set value to the field|
|type|`text`|String|Type of the field. Can be one of three type: **text**, **password**, **textarea**|
|placeholder|`Введите текст`|String|Set placeholder to the field|
|lc|`false`|props|Align label to the center|
|lp|`false`|props|Align label to the right|
|disabled|`false`|props|Add disabled attr to the field|
|error|`false`|props|Change visible design of the field|
|success|`false`|props|Change visible design of the field|

### Code example
```vue
<u-input name='input-0' v-model='text'></u-input>
<u-input name='input-1' label="Default (50%)" type="text" ></u-input>
<u-input name='input-1' label="E-mail" type="text" placeholder="E-mail"></u-input>
<u-input name='input-2' label="Error" type="text" error value="Ошибка"></u-input>
<u-input name='input-3' label="Password" type="password"></u-input>
<u-input name='input-4' label="Disabled" type="text" disabled value="123"></u-input>
<u-input name='input-5' label="Success" type="text" success></u-input>
<u-input name='input-6' label="Text Area" lc type="textarea"></u-input>
<u-input name='input-7' label="Text Area" lp type="textarea" disabled></u-input>
```
### Result
![TextField view](https://i.imgur.com/TWqWzcE.png)