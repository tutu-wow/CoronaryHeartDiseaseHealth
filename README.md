# CoronaryHeartDiseaseHealth
冠心病健康管理小程序
所有源码均本人开发，项目是前后端分离的，所有的项目都具备了完整的业务逻辑，不仅仅局限于基础的增删改查（CRUD）操作，系统亮点众多。

本文注重于计算机毕业设计选题指导，列出题目均有源码， 大家可以去【公众号】(毕业终点站)获取或者加我【qq】(2112698948)提意见(别忘记Star哟)。备注：git

声明：仅用于学习使用，请勿用于任何商业行为！

1.系统非商用，非开源，非无偿。

2.由本人开发，如需源码，请联系以下方式，qq:2112698948。

3.项目有很多，并未全部上传，如果未找到想要的，可直接咨询。

<font style="color:#117cee;">🎈</font><font style="color:#117cee;">系统亮点：AI健康检测、协同过滤算法、webSocket实时聊天、Echarts图形化分析；</font>

# <font style="color:#48b378;">一.系统开发工具与环境搭建</font>
## <font style="color:#262626;">1.系统设计开发工具</font>
<font style="color:#262626;">后端使用Java编程语言的Spring boot框架</font>  
<font style="color:#262626;">项目架构：B/S架构</font>  
<font style="color:#262626;">运行环境：win10/win11、jdk17</font>



<font style="color:#48b378;">小程序：</font>

<font style="color:#262626;">技术：Uniapp；UI库：ColorUI； </font>

<font style="color:#262626;">开发工具：HBuilderX；</font>

---

<font style="color:#48b378;">前端：</font>  
<font style="color:#262626;">技术：框架Vue3 ；UI库：Element-Plus；</font>  
<font style="color:#262626;">开发工具：Visual Studio Code；</font>

---

<font style="color:#48b378;">后端:</font>  
<font style="color:#262626;">技术：Java语言、mybatis-plus、Spring boot框架；</font>  
<font style="color:#262626;">开发工具：IDEA 2025版本；</font>

---

<font style="color:#48b378;">数据库：</font>  
<font style="color:#262626;">数据库：mysql5.7/8.0 </font>  
<font style="color:#262626;">数据库工具：Navicat12版本；</font>

---

# <font style="color:#48b378;">二.系统实现（部分截图）</font>
## 2.1 患者
### 2.1.1 首页
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778811656-e5aec74d-266d-41ad-82ab-76939d710b4e.png)

### 2.1.2 用药提醒
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778810799-2d64fd35-79a1-465f-8b74-5e93a224a15e.png)

### 2.1.3 症状记录
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778810594-ae3d69ed-d0dc-4ee3-9a54-81a6db4e3b59.png)

### 2.1.4 运动方案
相关推荐为协同过滤推荐算法

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778810769-5e75e686-35b9-4307-8755-83e81a8c0c1a.png)

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778810739-0c624625-428b-450a-8302-35dd2e17b354.png)

### 2.1.5 医生列表
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778811699-7bc490c9-16d1-4f20-ae9a-53dfa3137567.png)

### 2.1.6 我的咨询
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778811680-a39b1933-c150-4999-b8b2-9f329249b062.png)

### 2.1.7 健康档案
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778811728-aea35ee3-271f-4f32-ac05-7c4b1da715f6.png)

### 2.1.8 血压记录
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778811815-eaaca67a-7a59-4443-95ad-3d01c6a73469.png)

### 2.1.9 处方
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778812779-1702d006-5174-463b-b2b8-8834564e06f0.png)

### 2.1.10 运动/饮食记录
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778812766-a9b3f4cd-e94a-4818-b24f-123497b4b09a.png)

### 2.1.11 饮食食谱
相关推荐为协同过滤算法推荐。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778813293-a81d9762-3ce8-40c4-a903-33af1a912168.png)

### 2.1.12 健康宣教
相关推荐为协同过滤算法推荐。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778813401-7c4b8004-49f1-462a-8b05-6d248df13827.png)

### 2.1.13 AI健康检测
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778813120-c6eab8cd-8917-4c86-bdde-34e548241b48.png)

## 2.2 医生
### 2.2.1 首页
和患者端一样的功能不再展示。

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778815997-07a9badf-0aa7-46e5-a379-85ce0879d9a3.png)

### 2.1.2 接诊
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778819931-04c4090a-2bd3-47c7-a8ba-46b75055d052.png)

## 2.3 管理员
### 2.3.1 用户管理
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778820449-cb09a0b0-1d3e-414f-a3fa-aba58374b0c0.png)

### 2.3.2 血压记录
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778820758-6233225b-1ed1-456e-be87-513a87c74b19.png)

### 2.3.3 血压分析
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778820745-9ee2fbaf-b542-448c-a453-459b957f61d7.png)

### 2.3.4 症状记录
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778823433-1b300761-235b-4234-9363-d201b4a47d37.png)

### 2.3.5 症状分析
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778827207-23ab0d8a-3a46-4b1a-80c6-8ccbcd6e0ced.png)

### 2.3.6 医生认证
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778822140-51227fdd-21b2-486e-92e4-cf037da7a50d.png)

### 2.3.7 医生综合分析
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778822443-80c740e2-46a8-45b5-a67c-2a1abd0e53b3.png)

### 2.3.8 患者档案
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778828238-31e88916-da3b-4ed7-9425-2b22a3e82d2e.png)

### 2.3.9 处方记录
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778829581-b8ecde1f-9354-4219-8a32-866c2de833d0.png)

### 2.3.10 用药记录
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778829892-b49e8d71-074a-475e-b41c-9a51cfb99769.png)

### 2.3.11 饮食食谱
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778825301-8f3fea10-75bc-4ecb-b6ce-31d5ec82f80a.png)

### 2.3.12 食材库
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778832771-3c47e1fc-e504-4e0f-ba9a-2308a90e831c.png)

### 2.3.13 运动方案
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778834705-e27f2eff-d3ae-4d7c-ba83-b22c71436f5e.png)

### 2.3.14 健康宣教
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778835743-aa4f194d-8f03-4938-b108-5bc898067d51.png)

### 2.3.15 运动记录分析
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778836929-6702c27d-ea5d-46d2-8f99-8d444ce7250b.png)

### 2.3.16 信用评价
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778837309-ddc1376d-44a3-4f44-af80-feb8ffc59ebe.png)

2.3.17投诉建议

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778838351-9af3b686-cf59-48c2-bcce-42b492630fd3.png)

# <font style="color:#48b378;">三.系统代码结构截图</font>
## <font style="color:#262626;">3.1 小程序</font>
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778842410-c09b6c1f-fd35-480e-8950-03a14d10752b.png)

## 3.2 前端
## 
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778843239-5e914dcd-7871-4661-8467-6dff14545bcc.png)3.3 后端

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778844751-db5bc6f6-5d39-4370-9bff-42ebcf351980.png)

## 3.4 数据库
<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/45326128/1783778838229-fc650f49-9fdc-4ecd-b8ee-9a7b3190db15.png)

# <font style="color:#48b378;">四.</font><font style="color:#1aad19;">源码获取</font>
<font style="color:#000000;">1.原创系统非商用，非开源，非无偿。</font>

<font style="color:#000000;">2.项目有很多，并未全部上传，如果未找到想要的，可直接咨询</font>

；

