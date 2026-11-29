# GPT-2 推理逐步教程

[阅读 GPT-2 推理 Notebook](gpt2-inference.ipynb)。如果你会 Python 和矩阵乘法，这份教程可以带你用 GPT-2 124M 的预训练权重跑一次文本续写。每节把公式、张量的轴含义和对应的 NumPy 代码放在同一处。Notebook 已保存运行输出，可以直接在 GitHub 上阅读。

配套教程演示如何把 RGB 图像切块、编码并投影成能和文字拼接的向量。Notebook 保存了四色图和 LLaVA-1.5 的实际运行结果。[从像素到视觉 embedding](image-to-embeddings.ipynb)

## 在本地运行 GPT-2 Notebook

使用 Python 3.13。在包含 Notebook 的目录打开终端。首次执行会下载约 548 MB 的公开模型文件。

1. 安装依赖。

   ```sh
   python -m pip install -r requirements.txt
   ```

2. 启动 JupyterLab。

   ```sh
   python -m jupyterlab
   ```

3. 在 JupyterLab 打开 `gpt2-inference.ipynb`，从第一个代码格依次运行到末尾。默认示例应输出 `Once upon a time, the world`。

如果你已下载同一版本的 `config.json`、`tokenizer.json` 和 `model.safetensors`，可把它们放进 `model/`，或在启动 JupyterLab 前把 `GPT2_MODEL_DIR` 指向它们所在的目录。[模型文件版本](https://huggingface.co/openai-community/gpt2/tree/607a30d783dfa663caf39e06633721c8d4cfcd7e)
