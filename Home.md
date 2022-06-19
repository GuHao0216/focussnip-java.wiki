# focus snip

Welcome to the focussnip wiki!

一个焦点时刻抢购项目的后台。

## 简介

活动庆典中有许多焦点时刻（focus），例如：

- 演唱会上台互动的机会
- 节目的后台参观
- 名人的私人聚会名额
- 等等……

我们希望构建一个平台方便fans去抢购这些focus。同时，提供一个持续关注特定star的focus的平台。

## 已完成部分技术选型

- springboot
- mybatis plus
- shiro & jwt
- swagger

## 可能需要了解的

1. MVC开发模式
2. spring boot及spring框架基础
3. 基于token的认证
4. 基于shiro鉴权
5. 基于swagger的api doc生成

## todo

- 文档
- 业务代码
- 文件存储支持
- 动态定时任务支持（定时上架商品）
- 异步任务支持（验证码）
- redis支持
- 乐观锁（抢购）
- 数据库间一致性支持
- mongo支持（待定，用于维护关注列表，实现快速遍历关注的人）
- 支付（待定）

## 业务需求文档

- [用户模块](https://gitee.com/zyk6/focussnip/wikis/用户模块) 
- [商品模块](https://gitee.com/zyk6/focussnip/wikis/商品模块) 
- [订单模块](https://gitee.com/zyk6/focussnip/wikis/订单模块) 
- [关注模块](https://gitee.com/zyk6/focussnip/wikis/关注模块) 

## 其他

swagger_url: http://localhost:8080/swagger-ui/index.html