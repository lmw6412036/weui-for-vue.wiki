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