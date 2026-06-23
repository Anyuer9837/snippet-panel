# Snippet Panel · 短语板

一个常驻 macOS 桌面的轻量短语 / 代码片段管理工具。通过全局快捷键 `Cmd + Y` 随时唤起悬浮面板，快速搜索并一键复制常用文本，复制后失焦自动隐藏。

## 运行

```bash
python3 -m venv venv
source venv/bin/activate
pip install PyQt6 pyperclip
python app.py
```

> 需 macOS + Python 3.8+。启动后窗口默认隐藏，按 `Cmd + Y` 唤起。

## 使用

| 操作 | 方式 |
| --- | --- |
| 唤起面板 | `Cmd + Y` |
| 搜索 | 顶部搜索框输入关键字 |
| 新增 | 标题栏 `+` 按钮 |
| 编辑 | 双击卡片 |
| 复制 | 卡片「复制」按钮 |
| 删除 | 卡片「删除」按钮 |
| 移动窗口 | 拖拽标题栏 |
| 隐藏 | 点击面板外区域 |
| 退出 | 标题栏 `···` → 结束进程 |

短语数据保存在 `data/data.json`。
