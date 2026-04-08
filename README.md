# FastAPI Project

一个最小可运行的 FastAPI 项目模板。

## 快速开始

1. 创建虚拟环境并安装依赖：

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .[dev]
```

2. 启动服务：

```bash
uvicorn app.main:app --reload
```

3. 打开文档：

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

## 项目结构

```text
.
├── app/
│   └── main.py
├── tests/
│   └── test_main.py
└── pyproject.toml
```
