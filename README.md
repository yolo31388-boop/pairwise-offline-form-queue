# pairwise-offline-form-queue

## 领域

应用开发

## 主题

离线表单提交队列

## 说明

重放按幂等键、冲突按字段合并、队列按持久化存储。

## 目录

- `fullstack/__init__.py`
- `fullstack/offlinequeue.py`：15 个待实现函数，当前全部抛出 `NotImplementedError`
- `tests/test_offlinequeue.py`：15 个参数化用例
- `conftest.py`：把仓库根目录加入 `sys.path`

## 运行

```bash
python -m pytest -q
```

初始状态：15 个用例全部失败。
