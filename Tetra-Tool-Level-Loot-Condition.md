In order to make some drops dependent on tetra's tool level, a new loot condition is needed.

It's JSON structure is as such:
```json5
{
  "condition": "fractalskylandstweaks:tetra_tool_level",
  "level": 1,
  "compare_type": "greater_or_equal",
  "must_be_double_headed": false,
  "tool_type": "pickaxe"
}
```

 - `level` - Required, must be an integer.
 - `compare_type` - Optional, defaults to `"greater_or_equal"`, determines the actual compare type between the tool level and required level.<br>
   Possible values: `"less"`, `"less_or_equal"`, `"greater"`, `"greater_or_equal"`, `"equals"`
 - `must_be_double_headed` - Optional, defaults to `false`, pretty self-explanatory.
 - `tool_type` - Optional, defaults to `"any"`, determines the tool type the level is compared to, as modular tools can have multiple tool types.<br>
   Possible values (more may be added by mods): `"axe"`, `"hoe"`, `"pickaxe"`, `"shovel"`, `"any"`<br>
   `"any"` tool type means that every tool type is checked, and if one tool type passes the comparation, the condition passes.