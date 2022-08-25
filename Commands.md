#### println
```ruby
println [<String>]
```
Print `<String>` and `\n` to stdout.

*If `<String>` is not specified, println last command's return.*

e.g.

```ruby
println 2021
println "Hello JvavScript++"
```
Output:
```
2021
Hello JvavScript++
```

#### exit
```ruby
exit
```
Exit the program.

#### version
```ruby
version
```
Print the version.

#### help
```ruby
help [<Command>]
```
Println the usage of `<Command>`.

*If `<Command>` is not specified, println all of the commands.*

#### let
```ruby
let <Number1> (+|*|/) <Number2>
```
**Return** the calculation result of `<Number1>` (+|\*|/) `<Number2>`.

*If you want `<Number1> - <Number2>`, please use `<Number1> + -<Number2>` instead.*

#### set
```ruby
set <Name> [<Value>]
```
Set the value of variable `<Name>` to `<Value>`.

*If `<Value>` is not specified, set it to last command's return.*

e.g.

```ruby
let 1 + 1
set a
println ${a}
```

Output:
```
2
```

#### define
```ruby
define <Name> [<Value>]
```
Set the value of macro `<Name>` to `<Value>`.

*If `<Value>` is not specified, set it to last command's return.*

```ruby
let 1 + 1
define A
println A
```

Output:
```
2
```

#### list
```ruby
list
```
List all of the variables and macros.

#### enable
```ruby
enable <Feature>
```
Enable experimental feature `<Feature>`.

*See also: [Experimental Feature](Introduction#Experimental-Feature)*

#### disable
```ruby
disable <Feature>
```
Disable experimental feature `<Feature>`.

*See also: [Experimental Feature](Introduction#Experimental-Feature)*

#### input
```ruby
input [<String>]
```
print `<String>` and get user input, then **return** the user input

*if `<String>` is not specified, no print.*

#### cmp
For String,
```ruby
cmp <String1> == <String2>
```
If `<String1>` equals `<String2>`, **return** true.

Else **return** false.

For Number,
```ruby
cmp <Number1> (>|==|<) <Number2>
```
If `<Number1>` (is greater than|equals|is less than) `<Number2>`, **return** true.

Else **return** false.

#### random
```ruby
random
```
**Return** a random value between 0 and 1.

#### floor
```ruby
floor [<Number>]
```
**return** a maximum integer less than `<Number>`.

*If `<Number>' is not specified, it will use last conmand's return instead.*

#### goto
```ruby
goto <Label>
```
Jump to `<Label>`.

#### if
```ruby
if <Bool> <Label>
```
If `<Bool>` is true, jump to `<Label>`.

Else if `<Bool>` is false, do nothing.

Else throw exception.

#### charat
```ruby
charat <String> <index>
```
**Return** `<String>.charAt(<index>)`.

#### indexof
```ruby
indexof <String> <anotherString>
```
**Return** `<String>.indexOf(<anotherString>)`.

#### not
```ruby
not <bool>
```
**Return** `!<bool>`.

