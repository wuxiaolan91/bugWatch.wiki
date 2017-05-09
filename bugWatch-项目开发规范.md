## html
标签名用小写

## JS
一律用单引号（特殊情况下可以用双引号。比如字符串里自身就包含单引号）

## CSS
## Vue 文件
### 1. 标签的顺序：template 写在前面， script 标签写在其后， style 标签写在最后
```javascript
<template>
</template>
<script>
</script>
<style>
</style>
```
### 2. template标签里多个属性写成多行(第一个属性可以写在标签上），不要全写成一行。
- 正确
```javascript
<el-select v-model="projectId"
   @change="changeProject"
   placeholder="默认网站">
   <el-option v-for="item in projectList"
      :label="item.name"
      :value="item._id">
   </el-option>
</el-select>
```
- 错误
```
<el-select v-model="projectId" @change="changeProject" placeholder="默认网站">
   <el-option v-for="item in projectList" :label="item.name" :value="item._id"></el-option>
</el-select>
```
## 文件规范
### server
- server里 Schema 的定义和 model 的申明写在 models 目录
比如 ruleModel.js
```
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const ruleSchema = new Schema({
  projectId: String,
  email: String,
  keyword: String,
});
const ruleModel = mongoose.model('Rule', ruleSchema);
module.exports = ruleModel;
```
- 具体业务逻辑，接口提供写在controllers目录里。
可以参考 controllers 文件夹里的 js