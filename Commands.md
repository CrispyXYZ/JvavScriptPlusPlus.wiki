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
let <Number1> (+|-|*|/) <Number2>
```
**Return** the calculation result of `<Number1>` (+|-|\*|/) `<Number2>`.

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
List all of the variables, macros, labels, functionLabels and objects.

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

#### length
```ruby
length <String>
```
**Return** `<String>.length()`.

#### return
``ruby
return <value>
```
**Return** `<value>`.

#### function
```ruby
function <name> <parameters> <statements>
```
Create a command named `<name>`.

formats:
* `<parameters>` can be `(v0, v1)`, `()`, `( foo,bar  ,  baz )`, ... (spaces can be igored)
* `<statements>` can be `[]`, `[println "Hello World"]`, `[random, r =, ${r} * 1000]`, `[,foo   ,    bar,,]`, ... (space can be ignored)

Note:
use `%paramName%` to refer to a parameter in statements.
use `\\,` to express `,` in String.
`<statements>` can be multi-line. One command each line, ignore `,`.

e.g.
```ruby
function foo (bar, baz) [
println %bar%
println "foo"
]

function fooo ()
[
println "fooo"
println "fooo1"
]

foo "fo" ""
fooo
```

When `sugar` enable:
* Spaces between the three arguments can be ignored like `function foo()[]`,
* but can not be redundant. For example, `function foo      ()    []` is not allowed.

#### construct
```ruby
construct <className> <args>
```
**Returns** `new <className>(<args>)`

format:
* `<className>` must be full such as `java.lang.String` , `java.io.PrintStream`, ...
* `<args>` can be `""`, `"java.lang.String foo", "int 3, double 3.14"`, `java.io.InputStream ${in}`, ...
* use `\\,` and `\\ ` to express `,` and ` ` in String arg.
* note arrays can be expressed as `[Ljava.lang.Object;`(Object[]), `[I`(int[]), `[[Z`(boolean[][]), ...
* See also [Type Signatures](https://docs.oracle.com/en/java/javase/17/docs/specs/jni/types.html#type-signatures) but replace `/` with `.`

e.g. (get uuid on linux)
```ruby
*fileName = "/proc/sys/kernel/random/uuid"
construct java.io.FileInputStream "java.lang.String ${fileName}"
*fis =
construct java.io.InputStreamReader "java.io.InputStream ${fis}"
*isr =
construct java.io.BufferedReader "java.io.Reader ${isr}"
*br =
invoke java.io.BufferedReader ${br} readLine ""
println
```

#### invoke
```ruby
invoke <className> <*object> <methodName> <args>
```
**Return** `(<className>)<*object>.<methodName>(<args>)`(is not static) or `<className>.<methodName>(<args>)`(is static)

use `\\,` and `\\ ` to express `,` and ` ` in String arg.

Use `0` instead of `null` on `<*object>` to invoke static method.

e.g.
```ruby
invoke java.lang.Math 0 max "double 3.14, double 3.1415"
println
```

```ruby
*pStr = "foo|bar|baz"
invoke java.lang.String ${pStr} split "java.lang.String \\|"
*arr =
invoke java.util.Arrays 0 toString "[Ljava.lang.Object; ${arr}"
println
```

#### getfield
```ruby
getfield <className> <*object> <fieldName>
```
**Return** `(<className>)<*object>.<fieldName>`(is not static) or `<className>.<fieldName>`(is static).

e.g.
```ruby
getfield java.lang.System 0 out
*out =
invoke java.io.PrintStream ${out} println "java.lang.String Hello\\,\\ World!"
```

