The modpack doesn't allow crafting of vanilla wooden tools, therefore the recipes that require them don't usually work, even with recipe changes. Minecraft just doesn't allow NBT in recipes.<br>
A tweak this mod adds is that vanilla wooden tools can be substituted with Tetra's wooden tools.<br>
Below is a list of tools that can be substituted, and what tags they must have.
<details>
  <summary>Wooden Shovel</summary>
  
  ```json
  {
    "id": "tetra:modular_single",
    "tag": {
      "single/handle": "single/basic_handle",
      "single/basic_handle_material": "basic_handle/stick",
      "single/head": "single/basic_shovel",
      "single/basic_shovel_material": "basic_shovel/oak"
    }
  }
  ```
</details>
<details>
  <summary>Wooden Pickaxe</summary>
  
  ```json
  {
    "id": "tetra:modular_double",
    "tag": {
      "double/handle": "double/basic_handle",
      "double/basic_handle_material": "basic_handle/stick",
      "double/head_left": "double/basic_pickaxe_left",
      "double/basic_pickaxe_left_material": "basic_pickaxe/oak",
      "double/head_right": "double/basic_pickaxe_right",
      "double/basic_pickaxe_right_material": "basic_pickaxe/oak"
    }
  }
  ```
</details>
<details>
  <summary>Wooden Axe</summary>

  ```json
  {
    "id": "tetra:modular_double",
    "tag": {
      "double/handle": "double/basic_handle",
      "double/basic_handle_material": "basic_handle/stick",
      "double/head_left": "double/basic_axe_left",
      "double/basic_axe_left_material": "basic_axe/oak",
      "double/head_right": "double/butt_right",
      "double/butt_right_material": "butt/oak"
    }
  }
  ```
</details>
<details>
  <summary>Wooden Hoe</summary>

  ```json
  {
    "id": "tetra:modular_double",
    "tag": {
      "double/handle": "double/basic_handle",
      "double/basic_handle_material": "basic_handle/stick",
      "double/head_left": "double/hoe_left",
      "double/hoe_left_material": "hoe/oak",
      "double/head_right": "double/butt_right",
      "double/butt_right_material": "butt/oak"
    }
  }
  ```
</details>