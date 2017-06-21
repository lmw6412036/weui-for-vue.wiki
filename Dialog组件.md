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

# conform

### 属性
```bash
{
            title: {
                type: String,
                default: "提示"
            },
            content: String,
            show: {
                type: Boolean,
                default: false
            },
            btn: {
                type: Array,
                default: ()=>['确定','取消']
            },
            ok: Function,
            cancel: Function
        }
```
### 事件
```bash
this.$emit('confirm:hide');
```
### 使用
```bash
import {Confirm} from "weui-for-vue"
或者
import Confirm from "weui-for-vue/src/components/dialog/confirm.vue"
<confirm :show="show" :ok="ok" :cancel="cancel" :btn="btn" :ccontent="content"></confirm>
```