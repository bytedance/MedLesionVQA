

# Introduction
## MedLesionVQA: A Multimodal Benchmark Emulating Clinical Visual Diagnosis for Body Surface Health
Body-surface health conditions, spanning diverse clinical departments, represent some of the most frequent diagnostic scenarios and a primary target for medical multimodal large language models (MLLMs). Yet existing medical benchmarks are either built from publicly available sources with limited expert curation or focus narrowly on disease classification, failing to reflect the stepwise recognition and reasoning processes physicians follow in real practice. 

To address this gap, we introduce MedLesionVQA, the first benchmark explicitly designed to evaluate MLLMs on the visual diagnostic workflow for body-surface conditions in large scale. All questions are derived from authentic clinical visual diagnosis scenarios and verified by medical experts with over 20 years of experience, while the data are drawn from 10k+ real patient visits, ensuring authenticity, clinical reality and diversity. 

MedLesionVQA consists of 12K in-house volunteer images (never publicly leaked) and 19K expert-verified question–answer pairs, with fine-grained annotations of 94 lesion types, 110 body regions, and 96 diseases. We evaluate 20+ state-of-the-art MLLMs against human physicians: the best model reaches 56.2% accuracy, far below primary physicians (61.4%) and senior specialists (73.2%). These results expose the persistent gap between MLLMs and clinical expertise, underscoring the need for the multimodal benchmarks to drive trustworthy medical AI.

![Image](src/main_figure.png)

# How to download the dataset
The dataset is split into two parts: Test set and Validation set. Test set has 18344 question–answer pairs, while Validation set has 1499 question–answer pairs. 

Please email to dely-yu@qq.com for the dataset. The application should contain: 
* Your name and affiliation. 
* The reason for applying for the dataset. 
* Contact information.

You will receive the dataset within 2 days.

# How to evaluate
We use [VLMEvalKit](https://github.com/open-compass/VLMEvalKit) to evaluate the existing MLLMs on MedLesionVQA. 



# Contact
* Deli Yu: dely-yu@qq.com
* Kai Wu: wukai@bytedance.com
* Haihua Yang: yanghaihua@bytedance.com

## License

The dataset is licensed under the CC BY NC 4.0 License. You are free to use the dataset for non-commercial purposes, provided that you give appropriate credit to the original authors.

# Citation
Bibtex
```
@inproceedings{yumedlesionvqa,
  title={MedLesionVQA: A Multimodal Benchmark Emulating Clinical Visual Diagnosis for Body Surface Health},
  author={Yu, Deli and Wang, Shengzhi and Wu, Kai and others},
  booktitle={The Fourteenth International Conference on Learning Representations}
}
```




下面是一份通用且美观的 `README.md` 模板（已包含背景介绍、插图、跳转链接等），你可以直接复制到 GitHub 使用，并根据项目内容替换细节👇

---

# 🚀 项目名称（Project Name）

> 一句话简介：这是一个用于 **XXX 的项目**，帮助你实现 **XXX 功能**。

---

## 📖 背景介绍

在当前的技术环境中，**XXX问题**变得越来越常见。例如：

* 用户在处理 **XXX任务** 时效率低
* 现有工具存在 **XXX缺陷**
* 缺乏一个简单、优雅的解决方案

因此，本项目应运而生，旨在：

✅ 提高效率
✅ 简化流程
✅ 提供更好的开发体验

---

## 🌟 项目预览

![Image](https://cdn.dribbble.com/userupload/8367338/file/original-e999f1f64411f6f583696ebcfe87f339.jpg)

![Image](https://plugins.jetbrains.com/files/12255/screenshot_4f64aab7-ed70-4fce-9ac6-49e9f8662788)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2Aok5i4CvFQoqUsP4v1sUWRg.jpeg)

![Image](https://bs-uploads.toptal.io/blackfish-uploads/uploaded_file/file/29391/image-1565319598184-4af5f79fdcc5e8f9ddbf12f9bf7ce898.jpg)

---

## ✨ 功能特点

* 🚀 高性能，轻量级
* 🔧 易于配置和扩展
* 🎨 简洁美观的界面
* 📦 模块化设计
* 🌐 支持多平台

---

## 🛠️ 安装方式

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
npm install
```

---

## 🚀 快速开始

```bash
npm run start
```

打开浏览器访问：

👉 [http://localhost:3000](http://localhost:3000)

---

## 📂 项目结构

```
your-project/
├── src/          # 源代码
├── public/       # 静态资源
├── docs/         # 文档
├── tests/        # 测试
└── README.md
```

---

## 🔗 相关链接

* 🌐 在线演示：[点击访问](https://your-demo-link.com)
* 📘 官方文档：[点击查看](https://your-docs-link.com)
* 🐛 问题反馈：[Issues](https://github.com/your-username/your-repo/issues)
* ⭐ GitHub 仓库：[立即查看](https://github.com/your-username/your-repo)

---

## 🧠 使用场景

![Image](https://png.pngtree.com/thumb_back/fw800/background/20251120/pngtree-programmer-working-late-at-night-on-a-laptop-displaying-code-image_20494006.webp)

![Image](https://www.goco.io/img/containers/assets/goco/featured_images/posts/-6-software-tools-that-enhance-team-collaboration.png/f4f044381a9c3ae54ec46283d9961846/-6-software-tools-that-enhance-team-collaboration.webp)

![Image](https://www.researchgate.net/publication/343989652/figure/fig4/AS%3A933062858788865%401599470929403/Flow-diagram-for-REST-API-communication.ppm)

![Image](https://corporate-assets.lucid.co/chart/93718b26-176d-4a87-98e0-b3fe2280282f.png?v=1707835449899)

适用于：

* 开发者工具
* 数据分析项目
* Web 应用开发
* 自动化脚本

---

## 🤝 贡献指南

欢迎贡献代码！请遵循以下步骤：

1. Fork 本仓库
2. 创建新分支 (`feature/your-feature`)
3. 提交代码
4. 发起 Pull Request

---

## 📜 开源协议

本项目基于 MIT License 开源。

---

## 💬 联系方式

如果你有任何问题或建议，欢迎联系：

* Email: [your@email.com](mailto:your@email.com)
* GitHub: [https://github.com/your-username](https://github.com/your-username)

---

## ⭐ 支持一下

如果这个项目对你有帮助，请点个 ⭐ Star 支持一下！

---

如果你告诉我你的项目类型（比如 AI、网站、工具、Python库等），我可以帮你定制一版更“高级+贴合你项目”的 README 👍
