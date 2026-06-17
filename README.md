# ai-learning

记录从零学习 AI / 深度学习的全过程，目标是成为模型推理方向的工程师。

## 环境复现

### 前提条件

- Python 3.10+
- （可选）GPU 云平台：AutoDL，用于后续深度学习实验

### 本地搭建步骤

```bash
# 1. 克隆仓库
git clone https://github.com/<your-username>/ai-learning.git
cd ai-learning

# 2. 创建虚拟环境
python3 -m venv ai-learning

# 3. 激活虚拟环境
# macOS / Linux
source ai-learning/bin/activate
# Windows
ai-learning\Scripts\activate

# 4. 安装依赖
pip install -r requirements.txt

# 5. 启动 Jupyter
jupyter lab
```

### 退出虚拟环境

```bash
deactivate
```

## 目录结构

```
ai-learning/
├── requirements.txt             # 项目依赖
├── 通往梦想的路.md               # 学习路线与任务清单
├── week01/                      # 第 1 周：Python 基础验证
│   └── week1_python_basics.ipynb  # NumPy / Pandas / 线性回归
├── week02/                      # 第 2 周：环境搭建（待完成）
└── ...
```

## 学习进度

详见 [通往梦想的路.md](./通往梦想的路.md)。
