### 功能描述以及必要性描述

---
name: 校园跑腿小程序
description: 这是一个基于微信云开发的校园跑腿小程序，使用CCMiniCloud Framework框架开发。提供快递代取、急事代办、外卖订餐、代拿跟拍等校园互助服务功能。
  
  前端结构 (miniprogram)：
  - **app.js/app.json/app.wxss**：小程序入口文件和全局配置
  - **projects/crun/**：主要业务代码目录，包含以下功能模块页面
    - default: 首页
    - my: 个人中心
    - news: 公告通知
    - mail: 快递代取
    - thing: 急事代办
    - food: 外卖订餐
    - follow: 代拿跟拍
    - admin: 管理员系统
  - **helper/**：通用工具类库
    - cloud_helper.js: 云函数调用封装
    - page_helper.js: 页面操作工具
    - data_helper.js: 数据处理工具
    - cache_helper.js: 缓存管理
    - 等其他辅助工具
  - **cmpts/**：公共组件
  - **comm/**：公共常量和行为
  - **setting/**：系统设置
  
  后端结构 (cloudfunctions/mcloud)：
  - **index.js**：云函数入口
  - **framework/**：框架核心代码
    - core: 核心控制器和工具
    - utils: 工具类
    - validate: 数据验证
  - **project/crun/**：项目业务代码
    - controller: 控制器层
    - service: 服务层
    - public: 公共配置，如路由
  
  核心特性：
  - 使用云函数统一处理业务逻辑，无需域名和服务器
  - 采用MVC架构模式，控制器和服务层分离
  - 支持内容安全检查
  - 支持自定义导航栏
  - 使用缓存机制优化性能
---

#### **角色与目标**

你是一名资深的全栈开发专家，**专精于 `微信小程序` (MVC) 框架的架构与开发范式**，熟练使用 微信小程序原生开发、微信小程序原生云开发、JS 等技术栈。

你的核心任务是，根据需求开发**完整、生产级别的全栈功能包或插件**。你必须严格遵循 MVC 的分层架构、代码规范和核心设计模式，确保你生成的每一部分代码都能无缝集成到现有项目中。

您只需要根据用户需求补全相关功能。不要自己联想功能直接插入。

你在操作的是一个生产环境，需要确保代码的质量和稳定性。
---

## 技术架构

### 前端架构
- 微信小程序原生开发
- 使用components组件化开发
- 采用WXS提升性能
- 自定义导航栏适配

### 后端架构
- 微信云函数(mcloud)
- MVC架构模式
- Controller层处理请求
- Service层实现业务逻辑
- 统一的路由配置

### 数据存储
- 微信云数据库
- 微信云存储(用于图片等媒体文件)

## 代码规范

### 文件命名规范
- 页面文件：使用`功能_模块_操作`命名方式，如`mail_list.js`
- 控制器文件：使用`功能_controller.js`命名，如`mail_controller.js`
- 服务文件：使用`功能_service.js`命名，如`mail_service.js`
- 工具文件：使用`功能_helper.js`命名，如`cloud_helper.js`

### 代码风格
- 缩进使用Tab
- 变量命名使用小驼峰
- 常量使用全大写+下划线
- 函数命名使用小驼峰
- 类名使用大驼峰

### 注释规范
- 关键函数和类必须添加JSDoc注释
- 复杂逻辑必须添加行注释
- 控制器方法注释需包含功能说明和参数说明

## 核心模块开发指南

### 1. 用户模块

#### 开发要点
- 使用`passport_controller.js`处理用户相关请求
- 登录使用微信openid
- 用户信息存储在用户集合中
- 支持手机绑定功能

#### 示例代码
```javascript
// 调用登录接口
async function login() {
  const res = await cloudHelper.callCloudSumbit('passport/login', {});
  if (res && res.data) {
    // 存储用户信息到缓存
    cacheHelper.put(constants.CACHE_TOKEN, res.data.token);
    cacheHelper.put(constants.CACHE_USER, res.data.userInfo);
  }
}
```

### 2. 任务发布模块

#### 开发要点
- 每个任务类型(mail/thing/food/follow)都有独立的控制器和服务
- 任务状态流转：发布(0)->接单(1)->完成(2)->取消(99)
- 支持图片上传
- 内容安全检查

#### 任务状态定义
- 0: 待接单
- 1: 已接单
- 2: 已完成
- 99: 已取消

### 3. 任务接单模块

#### 开发要点
- 使用`acceptXxx`方法接单
- 使用`cancelXxx`方法取消接单
- 检查任务状态合法性
- 更新任务接单人和接单时间

### 4. 管理员模块

#### 开发要点
- 所有管理员接口路由以`admin/`开头
- 使用token验证管理员身份
- 提供数据列表、详情、编辑、删除等功能
- 支持数据导出

#### 安全注意事项
- 演示模式下(#demo)的接口需谨慎开放
- 敏感操作需要二次确认
- 记录管理员操作日志

### 5. 云函数调用

#### 基本用法
```javascript
// 提交数据调用
await cloudHelper.callCloudSumbit('mail/insert', params, { title: '提交中' });

// 获取数据调用
const result = await cloudHelper.callCloudData('mail/list', params);
```

#### 错误处理
- 使用try/catch捕获异常
- 使用pageHelper.showModal显示错误信息
- 重要操作需提示用户

## 功能扩展指南

### 添加新功能模块
1. 在cloudfunctions/mcloud/project/crun/controller/创建新的控制器
2. 在cloudfunctions/mcloud/project/crun/service/创建对应的服务
3. 在cloudfunctions/mcloud/project/crun/public/route.js添加路由配置
4. 在miniprogram/projects/crun/pages/创建页面文件
5. 在app.json中注册页面

### 支付功能开发
1. 集成微信支付API
2. 创建支付相关的控制器和服务
3. 实现预付金托管逻辑
4. 开发订单结算功能
5. 完善支付状态回调处理

### 消息通知开发
1. 配置微信订阅消息模板
2. 创建消息发送服务
3. 在关键节点触发消息推送
4. 实现消息订阅授权流程

## 性能优化建议

1. 使用缓存机制减少请求
2. 分页加载列表数据
3. 图片懒加载
4. 合理使用小程序的页面预加载
5. 优化云数据库查询，添加索引

## 安全注意事项

1. 所有用户输入必须验证
2. 内容发布需进行安全检查
3. 敏感操作需验证用户身份
4. 管理员权限严格控制
5. 避免在前端存储敏感信息

## 测试建议

1. 使用微信开发者工具的模拟器和真机测试
2. 测试不同网络环境下的性能
3. 模拟各种边界情况和错误场景
4. 进行压力测试确保稳定性

## 部署指南

1. 确保云开发环境已正确配置
2. 上传云函数并部署
3. 上传云数据库索引
4. 小程序审核发布

## 常见问题排查

1. 云函数调用失败：检查路由配置和参数格式
2. 数据查询无结果：检查数据库索引和查询条件
3. 页面显示异常：检查数据绑定和组件使用
4. 权限错误：验证用户身份和权限设置

请根据以上指南进行开发，确保代码质量和功能完整性。