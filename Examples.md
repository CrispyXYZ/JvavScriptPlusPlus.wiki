### Print
```ruby
println 123456
println "Hello JvavScript++!"
```
Output:
```
123456
Hello JvavScript++!
```

### Calculations
```ruby
let 1 + 1
println
let 12 * 12
println
let 5 + -120
println
```
Output:
```
2
144
-115
```

### Variables and macros
```ruby
set a 123
set b 321
let ${a} + ${b}
println
let ${a} + -${b}
println
```
Output:
```
444
-198
```

```ruby
define "System.out.println" println
System.out.println Hello
```
Output:
```
Hello
```

### Experimental Feature
```ruby
enable sugar
enable s2d
A = 2
B = A
A + B
C =
println C
```
Output:
```
4
```

### Input
```ruby
input "A="
set a
input "B="
set b
let ${a} + ${b}
println
```
Input:
```
111
222
```
Output:
```
333
```

### Compare
```ruby
input "A="
set a
input "B="
set b
println "A==B?"
cmp ${a} == ${b}
println
```
Input:
```
JvavScript
Jvavscript
```
Output:
```
A==B?
false
```

### Goto and Labels
```ruby
set a 1
;loop
println ${a}
let ${a} + 1
set a
goto loop
```

### If
```ruby
input "A:"
set a
input "B:"
set b
cmp ${a} == ${b}
set c
if ${c} suc
println "A!=B"
exit
;suc
println "A==B"
```

### Include
test.jvp:
```ruby
goto main
#include "getlength.jvp"

;main
getlength_arg1 = "Hello World"
goto getlength
;getlength_end
println "String length: ${getlength_return}"

```

getlength.jvp:
```ruby
;getlength
;; int getlength(String getlength_arg1)
getlength_i = -1
;getlength_for
${getlength_i} + 1
floor
getlength_i =
charat "${getlength_arg1}" ${getlength_i}
getlength_ch =
"$(getlength_ch)" == ""
getlength_b =
not ${getlength_b}
getlength_b =
if ${getlength_b} getlength_for
getlength_return = ${getlength_i}
goto getlength_end

```

