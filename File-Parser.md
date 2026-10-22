# File Parser (`.urars`)

## Basic Structure
This project uses a custom file parser for configuration files with the `.urars` extension.

**Sytax Overview**
```
$ This is a comment

field = one line value

block {
    multiple
    line value
}
```

Fields and blocks return the exact same result. You can use a `block` syntax for multi-line configurations, or a `field` syntax for single-line configurations interchangeably.

## Q&A
Q: Why do you make custom parser instead of Yaml like Mythicmob?

A: Because when you use metaskill (ex: `do=[- damage]`) in new line will be restricted and make it hard to read, but i make it not only for that but to optimize parsing.

## Technical Explanation
This parser uses Zero allocation so its cheap and really fast (hopefully) because the parser is simple
if you want to uses this, you need to know that class BufferedString is used everywere in parser code and the utility inside it is really a lot and close to default string.