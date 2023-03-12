作者：周晟

链接：https://www.zhihu.com/question/269707221/answer/2395553832

来源：知乎


1.软件: Weights&Biases, MLFlow, Neptune等，解决实验管理以及其他问题,个人版是免费的，很值得学习尝试。

2.Lab环境，选用开源library，

目录创建原则：尽量根据model backbone或者模型的任务分开，这样可以尽量复用代码同时保证一定的modularity；其余就可以根据dataset/models/logger/app分开。

目标定位可复现能力reproducibility。

参数管理：YAML针对简单情况，更复杂情况目前最优方案组合应该是Hydra+OmegaConf。

实验管理：MLFlow/WandB/TensorBoard。

版本管理(包括数据集/checkpoint)：git+DVC+CML等。 

依赖包管理：pip/conda/docker。

好的个人习惯: 
用好git, venv等;
处理好实验的random seed;用好IDE；

可以使用tmux避免一些实验错误中断；

用好logger, debug mode和运行训练分开成不同mode，快速切换；

使用实验管理软件同时，使用spreadsheet记录好实验结果；

可以根据模型/数据集/模型版本/模型参数/超参数这样的结构管理实验结果；

可以多注意dataloader的效率，或许num_workers修改就可以加速不少；

参考资料: 
ML Code Completeness Checklist [https://medium.com/paperswithcode/ml-code-completeness-checklist-e9127b168501]
Improving Reproducibility in Machine Learning Research [https://arxiv.org/pdf/2003.12206.pdf]
ML Reproducibility Challenge [https://paperswithcode.com/rc2021](https://link.zhihu.com/?target=https%3A//paperswithcode.com/rc2021)