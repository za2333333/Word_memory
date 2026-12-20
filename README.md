# Word_memory

> 适用平台：macOS

单词默写记忆工具：导入 Excel 单词表后，按「看中文写日文」或「看日文写中文」随机抽词默写并核对答案。

## 功能

- 选择 `.xlsx` 单词表，读取第一张工作表（第一行为表头，从第二行开始读取：假名、日语、中文、声调）。
- 支持两种默写方式：看中文写日文 / 看日文写中文。
- 随机抽词、填写后点击「验证」显示对照答案，点击「下一个」继续，全部完成后提示结束。
- 使用 PySide2 加载 `UI/UI1.ui` 与 `UI/UI2.ui`。

## 依赖

- Python 3
- PySide2
- xlrd2

## 运行方式

在项目根目录执行：

```bash
python main.py
```

请从项目根目录启动，以便正确加载 `UI/UI1.ui` 和 `UI/UI2.ui`。

## 原仓库路径

`za2333333/ZA_Library` 的 `My_Case/Word_memory`

## 注意事项

- 默认的选文件起始目录是 macOS 路径 `/Users/zhuan/Desktop/乱七八糟/`；如果目录不存在或更换电脑，请修改 `main.py` 中 `selectfile()` 的起始目录。Qt/PySide2 代码本身可跨平台运行。
- 仅支持选择 `.xlsx` 文件，代码会检查文件名中是否包含 `xlsx`；`.xls` 不受支持。
- 单词表第一行作为表头跳过，列顺序需为：假名、日语、中文、声调。
- `uimain.py` 是旧的 PySide6 界面草稿文件，`dirft.py` 是独立草稿脚本；主程序入口为 `main.py`。
