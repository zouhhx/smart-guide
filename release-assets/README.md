# 历史安装包

这里放的是当时留下的几个安装包，用 Git LFS 保存。没有重新编译或签名，主要是留个记录。如果看到的是文本指针，装好 Git LFS 后执行 `git lfs pull`。

| 文件 | 字节数 | 用途 |
| ---: | ---: | --- |
| `app-release-speech-interrupt-v1.7-20260910.apk` | 20585611 | 手机 v1.7 测试包 |
| `robot-localtts-sparkasr-debug.apk` | 16649862 | 机器人调试包 |
| `VoiceGateway-G10C-WebUI-v0.3.8-win64.zip` | 232417588 | 手持话筒 Windows 包 |

SHA-256：

```text
68d604c7b77c5fbd2918fbba37302c023e89ca6dfeaacc6570d5d97beb1724ed  app-release-speech-interrupt-v1.7-20260910.apk
fce24d01e47eeaed777f5f03147ff334c4440c45b60306c891b3ccafc0b8398a  robot-localtts-sparkasr-debug.apk
a0575555018a401cbb43389036180e05cc83eb589c21b153344d858d57cf173a  VoiceGateway-G10C-WebUI-v0.3.8-win64.zip
```

手机端后来更新到 v1.8（只改了屏幕名称显示和打断相关逻辑），那个包没有放进这个仓库。这里的 v1.7 是历史版本。

本地 TTS 模型、厂商数字人和完整安装包都不在这里，实际跑起来需要自己准备。
