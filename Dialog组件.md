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


