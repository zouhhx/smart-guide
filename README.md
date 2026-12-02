# 展厅智能讲解系统（Smart Guide）

这是一个以本地大模型为核心的展厅智能讲解系统。

主系统用 **Ollama 在本地部署 Google Gemma 4**（`gemma4:e4b`）作为问答模型。问答侧我们重点做了 **RAG 知识库和 FAQ 两方面的优化**：高频问题优先走 FAQ 与向量检索命中，再由本地模型组织成自然语言回答，常见问答可以做到 **3 秒内**返回。

在这个核心之上，手机、手持话筒、平板和机器人作为输入端把提问送进来，中控按目标屏把答案、语音和展示动作路由到大屏或机器人，完成讲解、PPT/媒体展示和数字人播报。


## 核心：本地 Gemma 4 + RAG / FAQ

- **本地模型**：Ollama 跑 `gemma4:e4b`，问答链路留在本地，不依赖云端模型
- **RAG 知识库**：把 FAQ、文档和媒体说明做成向量索引，按语义召回后再交给 Gemma 4 组织回答
- **FAQ 优先**：展厅高频问题直接命中，避免每次都走生成，这是速度的关键
- **响应**：FAQ / RAG 命中的常见问答可以做到 3 秒内返回

## 整体架构

```mermaid
flowchart LR
  Phone[安卓小手机] --> Central[中控与路由]
  Mic[手持话筒网关] --> Central
  Pad[平板转写端] --> Central
  Web[Web 管理端] --> Central
  Central <--> KB[RAG 知识库 + FAQ]
  KB <--> Model[Ollama / Gemma 4 本地模型]
  Central <--> Screen[Windows 展示端]
  Screen --> PPT[PPT / 城市景观 / 字幕]
  Screen --> Avatar[数字人]
  Robot[机器人安卓端] <--> Hub[V5 机器人中枢]
  Hub <--> Central
  Central --> TTS[本地 TTS 服务]
  Robot --> TTS
```

## 它能做什么

- 手机按住说话，松手把识别出的文字交给中控；
- 手持话筒网关在本地完成采音、唤醒、VAD 断句和离线识别，结果提交中控
- 中控用 RAG/FAQ + 本地 Gemma 4 回答问题，按屏号路由到大屏或机器人
- Windows 展示端播放 PPT、城市背景、问答字幕，并联动数字人
- 机器人端可以作为终端进行提问，以及"现场教学 → 待审核 → 发布"的流程

## 我主要负责的部分

- **大模型选型与部署**：根据展厅问答场景做本地模型选型，用 Ollama 部署 Gemma 4 并接入中控问答链路
- **问答链路优化**：做 RAG 知识库与 FAQ 命中策略，用 Prompt 约束模型输出结构化 JSON（reply + actions），把常见问答压到 3 秒内
- **多端联调**：负责手机、话筒、大屏、机器人之间的指令与结果一致性，包括按目标屏打断和旧轮结果隔离


## 技术栈

Ollama · Google Gemma 4 · RAG/ChromaDB · FAQ 检索 · Node.js · Python · C#/.NET 8 WinForms · Kotlin/Android · HTTP/WebSocket · ASR/TTS · Office COM

## 目录说明

| 目录 | 内容 |
| --- | --- |
| `platform/central` | 中控：API、WebSocket、RAG/FAQ 知识库、媒体管理、Web 管理端 |
| `apps/display-windows` | Windows 展示端：PPT、媒体、字幕、数字人联动 |
| `apps/phone-android` | 安卓小手机：按住说话、打断、选屏、手势 |
| 平板端 | 安卓平板讲解记录：云端/离线转写、后台常驻、广播启停（源码整理在本地归档，未放入本仓库） |
| `apps/robot-android` | 机器人安卓端：语音交互、播放和机身设置 |
| `services/voice-gateway` | 手持话筒网关：采音、唤醒、VAD、离线识别 |
| `services/robot-hub` | 机器人 V5 中枢：接入、问答转发、教学审核 |
| `docs` | 架构、开发、发布说明 |

更细的入口和构建方式见 `docs/DEVELOPMENT.md`，各工程目录下也有自己的 README。

## 看代码

```bash
git clone https://github.com/zouhhx/smart-guide.git
```

安装包用 Git LFS 管理，如果看到的是文本指针，装好 LFS 后执行 `git lfs pull`。仓库里没有真实凭据、客户数据、模型权重和完整第三方 SDK，要实际运行需要自己准备对应环境。

## 已知边界

手机偶发打断失败、大型 PPT 打开速度、数字人渲染性能都没有做完整的真机验收。这里公开的是整理后的源码和记录，不是经过全系统验收的部署包。
