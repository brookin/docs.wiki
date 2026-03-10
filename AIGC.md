# AIGC

## 概要

AIGC包含的领域非常广泛，主要有以下几个方面：
- **文本领域**：包括文章、诗歌、新闻报道、代码、法律与合同等的生成，还涉及机器翻译、情感分析、文本摘要等自然语言处理任务。例如，利用GPT系列模型可以进行智能写作，GitHub Copilot能辅助程序员编写代码。
- **图像领域**：涵盖绘画、设计、照片、人脸合成等内容的生成。生成对抗网络（GANs）和扩散模型（Diffusion Models）是该领域的核心技术，如StyleGAN可生成高逼真的人脸，Stable Diffusion能根据文本描述生成高质量图像。
- **音频领域**：包含音乐、声音效果、语音等的生成。相关技术有文本到语音（TTS）、语音克隆、音乐生成等，如Google WaveNet、VALL-E能够生成接近真人的语音，Jukebox可以自动创作不同风格的音乐。
- **视频领域**：包括动画、电影、短视频等的生成，具体技术有AI换脸、视频补帧、文本到视频、自动剪辑等。例如，Runway Gen-2可以实现文本到视频的生成，Pika Labs能自动化编辑视频内容。
- **3D模型领域**：可以生成虚拟化身、虚拟物品、虚拟环境等3D内容。如腾讯的混元3D、影眸科技的Rodin等，能够为游戏、虚拟现实等场景提供3D模型生成服务。
- **跨模态领域**：结合了文本、图像、音频和视频等多种模态，生成复杂的多媒体内容。例如根据文本描述生成对应的图像、视频等，或是将图像、视频等转换为文本内容。


## 文本生成

### ollama

官网：[Ollama](https://ollama.com/)

```
# 查看当前已安装模型
sudo ollama list

# 运行
sudo ollama run qwen2.5:7b
sudo ollama run llama3.2:1b
sudo ollama run deepseek-r1:7b
```

# demo

1. [Ollama API Chat：正确传递 Tools 参数的完整指南](https://github.com/brookin/docs/wiki/Ollama-API-Chat%EF%BC%9A%E6%AD%A3%E7%A1%AE%E4%BC%A0%E9%80%92-Tools-%E5%8F%82%E6%95%B0%E7%9A%84%E5%AE%8C%E6%95%B4%E6%8C%87%E5%8D%97)

参考

1. [Llama（一）：Mac M1芯片运行Llama3_ollama-darwin.zip 下载-CSDN博客](https://blog.csdn.net/hugo_lei/article/details/139330252)
2. [ChatGPT平替模型：LLaMA（附下载地址，平民玩家和伸手党的福音！） - 知乎](https://zhuanlan.zhihu.com/p/614118339)
3. [Alpaca-Lora (羊驼-Lora): 轻量级 ChatGPT 的开源实现（对标 Standford Alpaca） - 知乎](https://zhuanlan.zhihu.com/p/615646636)


## 图片生成

参考

1. [macOS 使用 MochiDiffusion 快速体验 Stable Diffusion 指南 - 知乎](https://zhuanlan.zhihu.com/p/610580694)