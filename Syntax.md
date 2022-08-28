#### Commands
JvavScript++ is based on [Commands](Commands). You can and only can put one command on one line.

#### Preprocess Commands
*See also [Preprocess Commands](Preprocess_Commands).*

#### Variable and Macros
You can use `set` and `define` command to create variables and macros.

To use variables, you should use `${variableName}`. e.g.
```ruby
set a 10
set b 20
set BUY l
set TEA et
${BUY}${TEA} ${a} + ${b}
print
```

To use macros, you should use `macroName`. e.g.
```ruby
define PI 3
define D 2
define EVAL let
define INTEGER int
EVAL PI * D
prINTEGER
```

You can also add a `*` before variable name to declare a pointer value.

e.g.
```ruby
*pStr = "    test  "
invoke java.lang.String ${pStr} trim ""
println
println ${pStr}
```

#### Label
Use labels for `goto` command.

To create labels, you should use `;label_name`. e.g.
```ruby
;loop
print "Hello World!"
goto loop
```
