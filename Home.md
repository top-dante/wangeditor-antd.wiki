# 欢迎使用wangeditor-antd  
基于ant-design-vue风格重写的wangeditor富文本编辑器,主要趋于样式重写，javascript部分未修改。  

* 替换原有图标为ant-design图标精简，来源于iconfont
* 重写原有下拉样式
* 重写input输入框
* 新增配置`minHeihgt` `maxheigh` `extBgColor`

### 使用说明
直接使用
```<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
    <div id="editor"></div>
    <script src="../dist/wang-editor-antd.min.js"></script>
    <script type="text/javascript">
         var E = window.wangEditor
         var editor = new E('#editor')
         // 或者 var editor = new E( document.getElementById('editor') )
         editor.customConfig.uploadImgServer = '/upload'
         editor.create()
    </script>
</body>
</html>
```
### 在vue中使用  
是以组件形式调用，以npm形式安装
```
npm install wangeditor --save //或是使用cnpm
```
#### 父组件（需要调用的页面）
```
<template>
  <div id="app">
    <img alt="Vue logo" src="./assets/logo.png">
    //内容赋值 :content  //获取内容 :get-full-text
    <Editor :get-full-text="getFullText" :content="content"/>
    <div style="padding-top: 24px;">
      <h1>以下是获取的内容</h1>
      <div v-html="content"></div>
    </div>
  </div>
</template>
<script>
  import Editor from "./Editor";
  export default {
     components: {Editor},
     data(){
       return {
          content:'' //富文本内容
       }
     },
    methods:{
      //内容回调函数
      getFullText(e){
         this.content = e
      }
    }
}
</script>
```   
#### 富文本编辑器组件  
```
<template>
    <div ref="editor"></div>
</template>
<script>
    import E from 'wangeditor-antd'
    export default {
        name: 'editor',
        props:['get-full-text','content'], //回调方法
        mounted() {
            let editor = new E(this.$refs.editor);
            editor.customConfig.onchange = (html) => {
                this.getFullText(html) //内容回调赋值
            };
            editor.customConfig.uploadImgServer ='你的上传地址';
            editor.customConfig.uploadFileName = 'file';
            editor.customConfig.zIndex = 100;
            editor.create();
            //如果默认传递content值则渲染默认内容
            if(this.content){
                editor.txt.html(this.content)
            }
        }
    }
</script>
```