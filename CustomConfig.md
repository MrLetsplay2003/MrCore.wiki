# For users

## Properties
### Normal properties
Normal properties like Strings, Integers, Decimals, etc. don't need any special formatting. You just write them in plain text, there's no " or ' around them needed. Every subproperty is indented using 2 spaces<br>
e.g.:<br>
```yml
something: 

  test: abc
  some-number: 123
```
### Lists
Lists need to be indented 2 spaces from their declaring key and every entry is prefixed with `- `. They also don't need any special formatting like " or ' around them.

e.g.:<br>
```yml
some-list: 
  - Some entry
  - Some other entry
an-integer-list:
  - 1
  - 2
```

## Comments
The header comment (at the very top of the config) has to be prefixed with `## `, normal comments need to be prefixed with `# `

# For developers
(Will be added soon)