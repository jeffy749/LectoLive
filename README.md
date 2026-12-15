<p align="center"><img src="assets/icon.png" width="82" alt="聆刻"></p>

# 聆刻 LectoLive · 德语课堂学习助手

在德国上课，刚听懂上半句，教授已经切到下一页了。我做了聆刻，把德语字幕、中文笔记和课件放在一起，课后还能回到原句复习。

**[下载自托管社区版 ZIP · 0.2.0-beta.1](https://github.com/jeffy749/LectoLive/raw/main/downloads/LectoLive-SelfHost-0.2.0-beta.1.zip)**　·　[安装教程](SELF-HOST.md)　·　[反馈问题](FEEDBACK.md)

**这是给自己部署服务的同学的版本，不是双击安装包。** 个人非商业学习免费，服务器和 API 费用由你承担。需要一台能运行 Docker 的服务器、域名和自己的 API 密钥。部署成功后直接用浏览器登录，不用官方邀请码。

已经有官方内测账号？[登录官方网页版](https://lectolive-goe.austriaeast.cloudapp.azure.com/login) · [官方客户端安装](https://lectolive-goe.austriaeast.cloudapp.azure.com/install)。官方与自建站不共享账号或课堂。

![聆刻课堂示例：德语课件与对应页的中文笔记](assets/classroom.jpg)

*上图为官方版示例课件，社区版共用课堂界面，转录和笔记采用独立实现。*

## 第一节课怎么试？

1. 用自己的声音读一句：*Die Nachfrage sinkt bei steigenden Preisen.*
2. 对照字幕和中文翻译，问助手「刚才说的是需求增加还是减少？」
3. 结束录音，查看笔记引用的原文，再回听核对。实际录课前请先取得许可。

## 部署入口

下载上面的 ZIP，解压后在服务器的 LectoLive 目录运行：

```sh
sh install.sh
```

按提示填写 Groq 和 DeepSeek 或 OpenAI 配置。Soniox 流式草稿可选。完成后用电脑或手机访问自己的域名。请勿在评论或 Issue 里发送 API 密钥、密码、邮箱或真实课堂资料。

## 测试版说明

Docker 本机测试使用模拟服务和示例数据，不代表真实 API、校园账号、所有设备或公网 HTTPS 均已经验证。自托管包包含构建所需的社区源码，不含官方专用引擎。原项目许可和个人使用说明见包内文件。

SHA-256 · 0.2.0-beta.1
```
5b870a8982d6f2ef3d1d865eaa8a17fe89df6cfe75d0e316b6a91e7989b149c2
```

从抖音过来的同学，欢迎告诉我：上课时你最想解决的是跟不上语速、听不懂专业词，还是课后整理太费时间？
