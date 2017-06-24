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
## 源码
```bash
<template>
    <div class="weui-cell weui-cell_select">
        <div class="weui-cell__hd"><label :for="id" class="weui-label">{{label}}</label></div>
        <div class="weui-cell__bd">
            <input :value="value" readonly class="weui-input" type="text" :id="id"
                   @click="click()">
        </div>
    </div>
</template>

<script>
    import weui from "weui.js";
    import {timeFormat} from "d3-time-format"
    import DataType from '../../lib/datatype'
    export default {
        props: {
            label: String,
            start: [Number, String, Date],
            end: [Number, String, Date],
            cron: String,
            value: [String, Array]
        },
        data() {
            return {
                options: {
                    onChange: this._change,
                    onConfirm: this._confirm
                }
            };
        },
        computed: {
            id(){
                return "id" + new Date().getTime();
            }
        },
        components: {},
        created() {
            this._getDefaultOptions()
        },
        beforeDestroy() {

        },
        methods: {
            _setValue(res){
                let arr = [];
                res.forEach((item, index) => {
                    arr.push(item.value);
                })
                arr[1]--;
                let format = timeFormat("%Y-%m-%d");
                //console.log('value',format(new Date(...arr)));
                let val = format(new Date(...arr));
                this.$set(this.options, 'defaultValue', val.split('-'));
                return val;
            },
            _getDefaultOptions(){
                if (!this.start) {
                    this.$set(this.options, 'start', 1900)
                } else {
                    this.$set(this.options, 'start', this.start)
                }
                if (!this.end) {
                    this.$set(this.options, 'end', new Date().getFullYear() + 50)
                } else {
                    this.$set(this.options, 'end', this.end)
                }
                if (!this.value) {
                    let format = timeFormat("%Y-%m-%d")
                    this.$set(this.options, 'defaultValue', format(new Date()).split("-"))
                } else if(DataType(this.value)=="String"){
                    this.$set(this.options, 'defaultValue', this.value.split("-"))
                }else{
                    this.$set(this.options, 'defaultValue', this.value)
                }
            },
            _change(res){
                console.log("change", res);
                let val = this._setValue(res);
                let r = res.concat([val]);
                this.$emit('select-picker:change', r)
                this.$emit('input',val)
            },
            _confirm(res){
                console.log("sonfirm", res);
                let val = this._setValue(res);
                let r = res.concat([val]);
                this.$emit('select-picker:confirm', r)
                this.$emit('input',val)
            },
            click(){
                weui.datePicker(this.options);
            }
        }
    };
</script>

<style scoped lang="scss">
    .weui-cell_select {
        padding: 10px 15px;
    }
</style>
```

## 使用
```bash
<template>
    <div class="weui-cells weui-cells_form">
        <date-picker v-model="date" label="生日"></date-picker>
        <div>res:{{date}}</div>
    </div>
</template>

<script>
//import {DatePicker} from "weui-for-vue"
    import DatePicker from "weui-for-vue/src/components/form/date-picker.vue"
    export default {
        data() {
            return {
                date: "1986-04-25"
            };
        },
        computed: {},
        components: {DatePicker},
        mounted() {

        },
        beforeDestroy() {

        },
        methods: {
            ok(res){

            }
        }
    };
</script>

<style scoped lang="scss">

</style>

```
## 如图
![图例](http://static.hztywl.cn/project/weui-for-vue/360截图20170624185452459.jpg)
## 参考文档
[datePicker](https://github.com/weui/weui.js/blob/master/docs/component/picker.md#datePicker)