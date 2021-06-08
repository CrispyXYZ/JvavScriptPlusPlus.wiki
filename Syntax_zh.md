# 语法

#### 命令
JvavScript++基于[命令](Commands_zh)。你能且仅能把一条命令放在一行。

#### 变量与宏
使用`set`与`define`命令以创建变量与宏。

要使用变量，应使用`${变量名}`，例如：
```ruby
set a 10
set b 20
set BUY l
set TEA et
${BUY}${TEA} ${a} + ${b}
print
```

要使用宏，应使用`宏名`，例如：
```ruby
define "π" 3
define D 2
define EVAL let
define "牛逼" int
EVAL π * D
pr牛逼
```

#### 标签
标签用于`goto`命令。

要创建标签，应使用`;标签名`，例如：
```ruby
;loop
print "Hello World!"
goto loop
```
