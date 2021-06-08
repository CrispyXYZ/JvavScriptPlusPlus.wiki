### 介绍
就像README中说的，这是一个[JvavScript](https://github.com/CrispyXYZ/JvavScript)的增强版。

这不仅是一个交互式编程语言，而且是一个脚本语言。

它用[Brigadier](https://github.com/Mojang/brigadier)于解析命令。

### 命令行用法
```ruby
java -jar org.jvavscript.plusplus-1.0.jar [<jvp脚本文件>]
```

### 实验功能
实验功能使代码更简单，但它并不稳定

#### 用法

要启用实验功能，应使用[`enable`](Commands_zh#enable)命令。

要禁用实验功能，应使用[`disable`](Commands_zh#disable)命令。

#### 可用的实验功能
| 名称 |   功能   |
| ---- |   ----   |
| sugar| 在表达式命令中添加`let`或`set`，如`1 + 1 => let 1 + 1`、`a = 2 => set a 2`|
| s2d  | 用`define`替换`set`|

