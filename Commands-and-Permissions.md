## Command Permissions

### Commands

| Command                  | Permission        |
|:-------------------------|:-----------------:|
| /chatcolor               |                   |
| /chatcolor set [pattern] | chatcolor.set     |
| /chatcolor list          | chatcolor.list    |
| /chatcolor disable       | chatcolor.disable |
| /chatcolor gui           | chatcolor.gui     |

### Admin Commands

| Command                                | Permission              |
|:---------------------------------------|:-----------------------:|
| /chatcoloradmin                        |                         |
| /chatcoloradmin set [player] [pattern] | chatcolor.admin.set     |
| /chatcoloradmin disable [player]       | chatcolor.admin.disable |
| /chatcoloradmin gui [player]           | chatcolor.admin.gui     |
| /chatcoloradmin reload                 | chatcolor.admin.reload  |

## Patterns Permissions

This section does not have a static list, since the colors of each pattern are configurable with the `permission` key in the `patterns.yml` file.

Example:

```yaml
example:
  permission: 'chatcolor.pattern.example'
  mode: '...'
  colors:
    - '...'
    - '...'
```

## Chat Formatting Permissions

### Legacy Colors

| Permission                   | Access                 |
|------------------------------|------------------------|
| chatcolor.color.*            | All legacy color codes |
| chatcolor.color.black        | &l |
| chatcolor.color.dark_gray    | &8 |
| chatcolor.color.gray         | &7 |
| chatcolor.color.white        | &f |
| chatcolor.color.dark_red     | &4 |
| chatcolor.color.red          | &c |
| chatcolor.color.gold         | &6 |
| chatcolor.color.yellow       | &e |
| chatcolor.color.dark_green   | &2 |
| chatcolor.color.green        | &a |
| chatcolor.color.aqua         | &b |
| chatcolor.color.dark_aqua    | &3 |
| chatcolor.color.dark_blue    | &1 |
| chatcolor.color.blue         | &9 |
| chatcolor.color.light_purple | &d |
| chatcolor.color.dark_purple  | &5 |

### Formats

| Permission                     | Access           |
|--------------------------------|------------------|
| chatcolor.format.*             | All format codes |
| chatcolor.format.bold          | &l |
| chatcolor.format.underline     | &n |
| chatcolor.format.italic        | &o |
| chatcolor.format.magic         | &k |
| chatcolor.format.strikethrough | &m |
| chatcolor.format.reset         | &m |

### Haxadecimal/RGB Colors

| Permission                                              | Access               |
|---------------------------------------------------------|----------------------|
| chatcolor.hex.*                                         | All hex color codes  |
| chatcolor.hex.ffffff                                    | &#ffffff             |
|  chatcolor.hex.\<hex>                                   | Access to custom hex |
| I can't add all the codes because they exist 16.777.216 |                      |

## Misc

| Permission              | Access                                                                   |
|-------------------------|--------------------------------------------------------------------------|
| chatcolor.updatenotify  | Receive a chat notification when a new version is available for download |