- [ ] ![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/446f48b9-f353-472d-ac72-b17f76491958.png)

# 问题

## 页面遗漏前端接口

### 问题

径排查，发现有些页面在前端没有跳转接口

`pages/features/consult/index` **(旧在线咨询) 已被取代**

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/288b6071-0687-43bd-b599-35500ad4a4f8.png)

`pages/center/alliance/dynamics` **(服务联盟动态)** 

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/b866b94e-6a53-45f7-8e83-8637a17bfc0b.png)

`pages/features/ai-recommend/index` **(AI 智能推荐)         1**

**入口在首页**，但似乎功能尚未实现完全，当用户发送消息后，前端发送请求POST [http://127.0.0.1:8080/api/ai/recommend/chat](http://127.0.0.1:8080/api/ai/recommend/chat) 与[http://127.0.0.1:8080/api/ai/recommend/chat/stream](http://127.0.0.1:8080/api/ai/recommend/chat/stream) ,并返回404但后端只实现了返回大文本的/api/consult/chat没有实现流式返回接口，与前端请求存在差异，返回404.应该是前端使用了错误的请求路径。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/9af56eaa-0145-41ca-a617-b3dca9bd22e0.png)

金砖区细分页面如

金砖海外合作网络bricks/network/*、金砖海外服务网点 bricks/service-network/*、金砖海外工作站 bricks/workstation/*、金砖机构 bricks/institution/* 等都没有进入的入口，可能是被废弃了

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/13c5a3ad-db4f-4cfe-95a1-f5577be626a7.png)

`pages/profile/work-orders/index` **(机构工单系统)  1**

在阅读前端代码时发现一个被隐藏的入口代码,该入口被隐藏是因为渲染菜单时设置了参数canManageWorkOrders判断，而该参数在逻辑上应该由后端的GET /api/user/me接口返回，但后端该接口根本就没有计算返回该字段，所以该字段的默认值为false，该功能入口默认隐藏。没有起到根据用户不同身份开关的效果。

解决办法：`MiniAppPortalService.java` 的 `getCurrentUser()` 响应数据中，根据账号类型添加can_manage_work_orders字段的返回值即可。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/e7e21e21-ce81-4535-9881-dee58b91282d.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/092b9d0a-a5da-4a9e-86e8-a580eae4f7c7.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/b5429912-b95f-4e04-8afa-ec10a667e87b.png)

/pages/news/detail?id=2079461890932871170

咨询详情中的摘要部分有标题但是没有内容，径排查发现，前端未设置动态展示逻辑判断，不管后端返回的摘要（summary字段）是否存在值，都会渲染摘要标题。

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/eb0ea97c-9a9d-4e5c-8375-4d5f9839de79.png)

/pages/aggregation/index 

出海小工具页面，立即探索与更多服务按钮点击没有反应。径排查发现，更多服务按钮的前端代码只有html模板，没有绑定click事件，所以用户点击没有事件触发。立即探索所在的模块名为aggregation-promo，绑定了click函数openPromoBanner，该函数的逻辑是根据前端请求GET /api/page-banners?key=aggregation返回的promoBanner.url属性路由跳转，通过控制台返回的json数据的url是NO_ACTION表示不做任何跳转,只当作普通Banner页面展示,所以用户点击后做静默反应.

&nbsp;

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/5a74e524-fee0-4a64-855c-29e8cb6021e2.png)

&nbsp;

<img src="https://cdn.jsdelivr.net/gh/311sad/1@main/4008ab70-27db-496e-89c3-8659eb1a0e0e.png" alt="image.png" width="503" height="205">

<img src="https://cdn.jsdelivr.net/gh/311sad/1@main/20c71032-d001-424f-bd58-5e83344a3d48.png" alt="image.png" width="503" height="132">

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/e212e7e0-ec5b-4849-83e1-ba64243dbd4b.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/913e15d6-8efe-4188-9151-532e1ab1ccd5.png)

![image.png](https://cdn.jsdelivr.net/gh/311sad/1@main/bd18b332-5050-4f68-b7b5-048ce36fb912.png). 