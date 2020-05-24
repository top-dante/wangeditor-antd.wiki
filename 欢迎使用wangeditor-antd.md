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