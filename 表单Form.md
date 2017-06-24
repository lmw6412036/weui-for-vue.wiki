# input
## 属性
```bash
{
      label: String,
      type: {
        type: String,
        default: "text"//text,password,number,date,datetime,email...
      },
      placeholder: String,
      value: [String, Number, Boolean]
    }
```
## 使用
```bash
import {FormInput} from "weui-for-vue"
或
import FormInput from "weui-for-vue/src/components/form/input.vue"
在vue中
<div class="weui-cells weui-cells_form">
  <form-input label="" type="" placeholder="" v-model=""></form-input>
</div>
```

# button
## 属性
```bash
{
            value:String,
            type:{
                type:String,
                default:"weui-btn_default"//类名
            },
            disabled:{
                type:Boolean,
                default:false
            },
            loading:{
                type:Boolean,
                default:false
            },
            click:Function
        }
```
## 使用
```bash
import {FormButton} from "weui-for-vue"
或
import FormButton from "weui-for-vue/src/components/form/button.vue"
在vue中
<div class="weui-cells weui-cells_form">
  <form-button :type="" value="确定" :click="click" :loading="" :disabled=""></form-button>
</div>
```
## 参考文档
[button](https://github.com/Tencent/weui/wiki/Button)

# select-picker
## 属性
```bash
{
      label: String,
      value: {
        type: [String, Number, Array]
      },
      data: {
        type: Array
      }
    }
```
## 事件
```bash
this.$emit('select-picker:change', res)

this.$emit('select-picker:confirm', res)
```

## 使用
```bash
import {SelectPicker} from "weui-for-vue"
或
import SelectPicker from "weui-for-vue/src/components/form/select-picker.vue"

.vue中
<div class="weui-cells weui-cells_form">
  <select-picker label="选择" :value="value" :data="data"></select-picker>
</div>

data(){
  return {
    value:"1",
    data:[[
    {
        label: '1',
        value: '1'
    }, {
        label: '2',
        value: '2'
    }, {
        label: '3',
        value: '3'
    }
]]//二维数组
  }
}

```

## 参考文档
[picker](https://github.com/weui/weui.js/blob/master/docs/component/picker.md#picker)

# date-picker