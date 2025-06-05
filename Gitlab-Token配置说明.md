Gitlab Token有以下几种，即Access Tokens（电子令牌），每种Token能够拉取的Project的范围不同。
* Gitlab用户作用域下的Token
* Gitlab Group下的Token
* Gitlab Project下的Token

## 1. Gitlab下的Token

![](https://picture.questionlearn.cn/blog/picture/1749132291487.png)

## 2. Gitlab Group下的Token

![](https://picture.questionlearn.cn/blog/picture/1749132436419.png)

## 3. Gitlab Project下的Token

![](https://picture.questionlearn.cn/blog/picture/1749132497617.png)

## 4. 在系统配置Token

![](https://picture.questionlearn.cn/blog/picture/1749132604729.png)

* API：假如gitlab部署域名为https://demo.com，则填写https://demo.com/api
* Token：Gitlab Token
* 【可选】Webhook名称：要推送的webhook名称
* 【可选】Webhook: 要推送的webhook
* 【可选】源分支：当前分支拉取的来源
* 【可选】目标分支：merge要合并到的分支
* 有效期：Token设置的有效期，过期前会进行提醒「暂时不起作用」