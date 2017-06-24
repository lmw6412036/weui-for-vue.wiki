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