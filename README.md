# StockMaster E8C4

一个轻量级且高效的库存与交易管理系统。

## 如何运行

在项目根目录下依次执行以下命令：

```bash
# 安装依赖包
pip install -r requirements.txt

# 执行数据迁移
python ims_runner.py makemigrations
python ims_runner.py migrate

# 启动本地服务
python ims_runner.py runserver
```
