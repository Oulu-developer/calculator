# 网页计算器

一个纯 HTML + CSS + JavaScript 的单文件计算器，无需安装任何依赖，双击即可在浏览器中运行。

## 两个版本

| 文件 | 说明 |
| --- | --- |
| `index.html` | **新版界面**：深色玻璃质感 + 琥珀金强调色，支持科学计算函数、实时结果预览与键盘输入 |
| `basic.html` | **基础版**：早期练习版本，只支持四则运算，界面为黑色圆角面板 |

## 界面预览

| 新版界面 | 基础版 |
| --- | --- |
| ![新版界面](https://cdn.jsdelivr.net/gh/Oulu-developer/calculator@main/screenshots/new-ui.jpg) | ![基础版](https://cdn.jsdelivr.net/gh/Oulu-developer/calculator@main/screenshots/basic.jpg) |

## 新版功能

- 四则运算：`+` `-` `*` `/`、小数、括号
- 科学计算：`x^y`（幂）、`x²`（平方）、`√`（平方根）、`³√`（立方根）
- 对数与常量：`ln`、`log`（以 10 为底）、`log₂`、`π`、`e`
- 操作：`C` 清空、`←` 退格、`=` 计算结果
- 显示屏下方的「= 结果」会随输入实时预览计算结果
- 键盘可用：数字与运算符直接输入，`Enter` 或 `=` 计算，`Backspace` 退格，`Esc` 清空

## 运行方式

1. 双击 `index.html`（或 `basic.html`）用浏览器打开；
2. 或者用任意静态服务器打开，例如在目录下执行：

```bash
python -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 说明

- 计算部分在前端把界面表达式转换为 JavaScript 表达式后求值，未做服务端校验，适合个人练习与日常使用；
- 界面适配手机窄屏（360px 以下自动缩小字号与按键间距）。
