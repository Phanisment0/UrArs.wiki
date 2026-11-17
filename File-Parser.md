# File Parser (`.yml`)

## Basic Structure

This project uses a custom YAML parser to address a readability issue when using multiline arguments in meta skills (e.g., `foo=[- foo]`).

For example:

```yml
example:
  cooldown: 10
  skills:
  - foo{}
  - bar{meta=[
    - foo
  ]}
  hide: true
```

The parser produces the following result:

```text
{ example = { cooldown = 10, skills = [ foo{}, bar{meta=[
    - foo
  ]} ], hide = true }}
```

A list ends when the parser encounters a key-value section at the appropriate indentation level.

## Formatting Rules

Unlike standard YAML, this parser follows a more consistent and predictable formatting structure.

For example, the following syntax is not supported:

```yml
name : steve
```

Instead, keys must follow this format:

```yml
name: steve
```

YAML allows considerable flexibility in its syntax. However, this parser intentionally uses stricter formatting rules to simplify parsing and reduce unnecessary complexity.

## List Indentation Rules

List markers (`-`) must have the same indentation level as their parent key.

For example, this is valid:

```yml
skills:
- foo{}
- bar{}
```

However, adding extra indentation before a list marker is not allowed:

```yml
skills:
  - foo{}
  - bar{}
```

The parser will throw an error if a list marker has more indentation than its parent key.

### List of Maps

The parser also supports lists of maps. The list marker (`-`) must still be aligned with the parent key.

For example:

```yml
key:
- key: value
```

The list marker must not be indented further than the parent key. The map entries belong to the list item and follow the appropriate structure.

## Indentation Handling

Unlike standard YAML formatting, this parser preserves indentation inside multiline list entries.

For example:

```yml
skills:
- foo{meta=[
  - foo
]}
```

The indentation inside the list is preserved rather than normalized or removed.

This is intentional. The parser uses a zero-allocation approach and relies on slicing to process the input. Removing indentation from list entries would require modifying the original content or allocating a new buffer (byte array) to store the modified content.

By preserving the original indentation, the parser avoids additional memory allocations.