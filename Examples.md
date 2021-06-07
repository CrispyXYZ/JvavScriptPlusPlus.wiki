### Print
```ruby
print 123456
print "Hello JvavScript++!"
```
Output:
```
123456
Hello JvavScript++!
```

### Calculations
```ruby
let 1 + 1
print
let 12 * 12
print
let 5 + -120
print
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
print
let ${a} + -${b}
print
```
Output:
```
444
-198
```

```ruby
define "System.out.println" print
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
print C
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
print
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

### Equals
```ruby
input "A="
set a
input "B="
set b
print "A==B?"
eq a b
print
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
Print 1,2,3,...
```ruby
set a 1
;loop
print ${a}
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
eq ${a} ${b}
set c
if ${c} suc
print "A!=B"
exit
;suc
print "A==B"
```
