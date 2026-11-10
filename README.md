# WebFiles 私有文件服务

在浏览器查看、上传和下载服务器指定目录中的文件。

## 项目结构

| 入口 | 负责什么 |
| --- | --- |
| [main.py](main.py) | FastAPI 与页面入口 |
| [routers/files.py](routers/files.py) | 文件接口 |
| [routers/auth.py](routers/auth.py) | 认证 |
| [services/file_service.py](services/file_service.py) | 路径与文件操作 |
| [database.py](database.py) | 数据库接入 |
| [SPEC.md](SPEC.md) | 设计说明 |

## 运行与验证

安装 requirements.txt，配置独立 MySQL 和临时文件根目录后启动。演示用生成的测试文件。
