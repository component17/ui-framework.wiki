## General
This component implement input/textarea field on the page with default css-styles. it can get some properties and work with `v-model` from 'parent'.

To use text field component, you should enter `<textField>` in your code.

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
<textField name='input-0' v-model='text'></textField>
<textField name='input-1' label="Default (50%)" type="text" ></textField>
<textField name='input-1' label="E-mail" type="text" placeholder="E-mail"></textField>
<textField name='input-2' label="Error" type="text" error value="Ошибка"></textField>
<textField name='input-3' label="Password" type="password"></textField>
<textField name='input-4' label="Disabled" type="text" disabled value="123"></textField>
<textField name='input-5' label="Success" type="text" success></textField>
<textField name='input-6' label="Text Area" lc type="textarea"></textField>
<textField name='input-7' label="Text Area" lp type="textarea" disabled></textField>
```
### Result
![TextField view](https://i.imgur.com/TWqWzcE.png)