# alert
### 属性
```bash
{
            show: {
                type: Boolean,
                default: false
            },
            btn: {
                type: String,
                default: "确定"
            },
            content: {
                type: String
            },
            callback: {
                type: Function
            }
        }
```

### 事件
```bash
this.$emit("alert:hide",'hide');
```

### 使用
```bash
import {Alert} from "weui-for-vue"
或者
import Alert from "weui-for-vue/src/components/dialog/alert.vue"

<alert :show="show" :btn="btnText" :content="content" :callback="alertClick"></alert>
```
