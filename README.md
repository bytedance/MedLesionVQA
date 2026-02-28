# MedLesionVQA: A Multimodal Benchmark Emulating Clinical Visual Diagnosis for Body Surface Health

[**🌐 Homepage**]() | [**🏆 Leaderboard**]() | [**🤗 huggingface**]() | [**📖 arXiv**]() 

## 🔔News

- **🔥[2026-03-01]: We release the evaluation code and datasets of MedLesionVQA, welcome all submissions and look forward to your participation! 😆**


## Introduction
Body-surface health conditions, spanning diverse clinical departments, represent some of the most frequent diagnostic scenarios and a primary target for medical multimodal large language models (MLLMs). Yet existing medical benchmarks are either built from publicly available sources with limited expert curation or focus narrowly on disease classification, failing to reflect the stepwise recognition and reasoning processes physicians follow in real practice. 

To address this gap, we introduce MedLesionVQA, the first benchmark explicitly designed to evaluate MLLMs on the visual diagnostic workflow for body-surface conditions in large scale. All questions are derived from authentic clinical visual diagnosis scenarios and verified by medical experts with over 20 years of experience, while the data are drawn from 10k+ real patient visits, ensuring authenticity, clinical reality and diversity. 

![Image](src/annotation_procedure.png)

MedLesionVQA consists of 12K in-house volunteer images (never publicly leaked) and 19K expert-verified question–answer pairs, with fine-grained annotations of 94 lesion types, 110 body regions, and 96 diseases. We evaluate 20+ state-of-the-art MLLMs against human physicians: the best model reaches 56.2% accuracy, far below primary physicians (61.4%) and senior specialists (73.2%). These results expose the persistent gap between MLLMs and clinical expertise, underscoring the need for the multimodal benchmarks to drive trustworthy medical AI.

![Image](src/main_figure.png)

## How to download the dataset
The dataset is split into two parts: Test set and Validation set. Test set has 18344 question–answer pairs, while Validation set has 1499 question–answer pairs. 

To download the dataset, please send an email to dely-yu@qq.com. Your application should include: 
* Your name and affiliation. 
* The reason for applying for the dataset. 
* Contact information.

Important: By downloading this dataset, you agree to the terms and conditions specified below. Unauthorized distribution, redistribution, or misuse of the dataset will be subject to legal action.

## How to evaluate
We use [VLMEvalKit](https://github.com/open-compass/VLMEvalKit) to evaluate the existing MLLMs on MedLesionVQA. 

![Image](src/results.png)

## Acknowledge

## Contact
* Deli Yu: dely-yu@qq.com
* Kai Wu: wukai@bytedance.com
* Haihua Yang: yanghaihua@bytedance.com

## License

The dataset is licensed under the CC BY NC 4.0 License. You are free to use the dataset for non-commercial purposes, provided that you give appropriate credit to the original authors.


Redistribution of the dataset, or any part of it, is strictly prohibited without prior written consent from the original authors.

* The dataset should not be used for commercial purposes under any circumstances.

* The dataset must not be shared with third parties or made publicly available.

* The dataset must not be used for activities that may be harmful, unethical, or illegal.

* By agreeing to the license, you acknowledge and agree to comply with these terms.

## Citation
Bibtex
```
@inproceedings{yumedlesionvqa,
  title={MedLesionVQA: A Multimodal Benchmark Emulating Clinical Visual Diagnosis for Body Surface Health},
  author={Yu, Deli and Wang, Shengzhi and Wu, Kai and others},
  booktitle={The Fourteenth International Conference on Learning Representations}
}
```