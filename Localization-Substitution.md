The CurseForge localization system allows people to contribute translations for
your project easily without having to touch any code. You can enable
localization support in your project settings under "General".

Once you have localization enabled, you can include your translated phrases
automatically when packaging by using the `@localization@` keyword, which will
be replaced with your project's phrases.

For example `@localization(locale="enUS", format="lua_additive_table")@` will
get replaced with some lines like `L["Some key"] = "Some value"`.

## Arguments

- `locale` **(required)**
  - The locale for language you are exporting. One of: "enUS", "deDE", "esES",
    "esMX", "frFR", "itIT", "koKR", "ptBR", "ruRU", "zhCN", "zhTW".
- `format` **(required)**
  - "lua_additive_table" *(default)* - Output table entries. For example:  
    `L["Some key"] = "Some value"`
  - "lua_table" - Output the entire table. For example:  
    `{ ["Some key"] = "Some value", }`.
- `key`
  - Outputs the value of a single phrase key. If used, `format` is ignored.
- `handle-unlocalized` - What happens to unlocalized phrases.
  - "english" *(default)* - Output the english value.
  - "comment" - Output the english value and comment out the line.
  - "blank" - Output "" as the value and comment out the line.
  - "ignore" - No output.
- `escape-non-ascii`
  - false *(default)* - Strings will be UTF-8 encoded. For example: "Über".
  - true - Non-ASCII characters will be escaped. For example: "\195\156ber".
- `table-name`
  - Name of the your table variable. This defaults to "L". Only used when format
    is "lua_additive_table".
- `same-key-is-true`
  - false *(default)* - Values are output as-is.
  - true - Set value to true if it is the same as the key.
- `namespace` - Output a subset of phrases. Can be any namespace name, comma
  delimited.
  - "" *(default)* - Use the base namespace.
  - "Monkey" - Use the namespace "Monkey".
  - "Monkey/Banana" - Use the subnamespace "Banana" whose parent namespace is
    "Monkey".
- `handle-subnamespaces`
  - "none" *(default)* - Don't output subnamespaces.
  - "concat" - Concatenate the namespace with the key with "/".

## Example usage

Here's an example using [AceLocale-3.0](https://www.wowace.com/projects/ace3/pages/api/ace-locale-3-0):

### enUS.lua

```lua
local debug = false
--@debug@
debug = true
--@end-debug@
local L = LibStub("AceLocale-3.0"):NewLocale("MyAddon", "enUS", true, debug)

--@localization(locale="enUS", format="lua_additive_table", same-key-is-true=true, handle-subnamespaces="concat")@
```

Results in:

```lua
local debug = false
--[===[@debug@
debug = true
--@end-debug@]===]
local L = LibStub("AceLocale-3.0"):NewLocale("MyAddon", "enUS", true, debug)

L["Hello, World!"] = true
L["How are you today?"] = true
L["AwesomeModule/Eat some pie"] = "Eat some pie"
```

The `@debug@` usage here is so AceLocale will error for phrases that are used by
your addon but are not defined when using a source checkout, but will not error
when the addon is packaged.

### deDE.lua

```lua
local L = LibStub("AceLocale-3.0"):NewLocale("MyAddon", "deDE")
if not L then return end

--@localization(locale="deDE", format="lua_additive_table", handle-subnamespaces="concat")@
```

Results in:

```lua
local L = LibStub("AceLocale-3.0"):NewLocale("MyAddon", "deDE")
if not L then return end

L["Hello, World!"] = "Hallo, Welt!"
-- L["How are you today?"] = "How are you today?"
L["AwesomeModule/Eat some pie"] = "Geh Kuchen essen"
