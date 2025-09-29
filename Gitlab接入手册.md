
> 如果Gitlab有的版本支持Group Webhook，推荐在 Group 层级统一配置。

## 1. 在对应项目/项目组/系统钩子中

> 如果项目组或系统钩子中配置过了，就不要再处理了

配置位置：Settings ➜ Webhooks

添加如下地址：http://${IP}:/webhook/merge

勾选事件类型：**Merge request events**

提交 Merge Request 或推送 Push 时将自动触发 AI 审查。

## 2. Webhook 配置示意

![Webhook配置](https://github.com/user-attachments/assets/7b20f437-9cd6-4e5f-ad1e-778c768a31e3)

## 3. AI 检查示例

![Webhook触发](https://github.com/user-attachments/assets/e4bcbce3-4866-45af-924a-7dd634f0696e)
