## General
This component implement input/textarea field on the page with default css-styles. it can get some properties and work with `v-model` from 'parent'.

To use text field component, you should enter `<u-input>` in your code.

### Options
This component has options bellow:

|Option name|Default|Value|Description|
|---|---|---|---|
|name|`defaultName`|String|Input name|
|label|-|String|Label of the Input |
|value|-|String|Set value to the Input |
|type|`text`|String|Type of the Input . Can be one of three type: **text**, **password**, **textarea**|
|placeholder|`Введите текст`|String|Set placeholder to the Input |

### Properties
Input can get some properties:

|Property name|Default|Description|
|---|---|---|
|lc|`false`|Align label to the center|
|lp|`false`|Align label to the right|
|disabled|`false`|Add disabled attr to the Input |
|error|`false`|Change visible design of the Input |
|success|`false`|Change visible design of the Input |

### Code example
#### Options
```vue
<u-input name='input-0' v-model='text'></u-input>
<u-input name='input-1' label="Default (50%)" type="text" ></u-input>
<u-input name='input-1' label="E-mail" type="text" placeholder="E-mail"></u-input>
<u-input name='input-2' label="Error" type="text" error value="Ошибка"></u-input>
<u-input name='input-3' label="Password" type="password"></u-input>
```
#### Properties
```vue
<u-input name='input-4' label="Disabled" type="text" disabled value="123"></u-input>
<u-input name='input-2' label="Error" type="text" error value="Ошибка"></u-input>
<u-input name='input-5' label="Success" type="text" success></u-input>
<u-input name='input-6' label="Text Area" lc type="textarea"></u-input>
<u-input name='input-7' label="Text Area" lp type="textarea" disabled></u-input>
```
### Result
![TextField view](https://i.imgur.com/TWqWzcE.png)