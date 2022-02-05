### Introduction
As README says, This is an enhanced version of [JvavScript](https://github.com/CrispyXYZ/JvavScript).

It is not only an interactive programming language, but also a script language.

It uses [Brigadier](https://github.com/Mojang/brigadier) for parsing command.

### Command-line Usage
```ruby
java -jar JvavScriptPlusPlus-1.0.jar [<scriptFile>]
```

### Experimental Feature
Experimental Feature can help you code easily, but it's unstable.

#### Usage

To enable Experimental Feature, you should use [`enable`](Commands#enable) command.

To disable Experimental Feature, you should use [`disable`](Commands#disable) command.

#### Available Experimental Features
| Name | Function |
| ---- |   ----   |
| sugar| Put `let`, `set` or `cmp` in expression commands. e.g. `1 + 1 => let 1 + 1`,`a = 2 => set a 2`|
| s2d  | Replace `set` with `define`|
