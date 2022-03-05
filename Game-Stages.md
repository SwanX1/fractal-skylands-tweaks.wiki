Instead of using the GameStages mod, this mod implements its own simplified game staging system. Currently it's not used, but will be used when the pack development gets ported from KubeJS to this tweak mod.

The game stage file is located in the `<world>/data/gamestages.json` file with the following schema:
```json
{
  "<uuid>": ["stage1", "stage2"]
}
```

You can view and edit game stages for a specific player with the `/skyblock game_stages` command:
 - `/skyblock game_stages <player> get`
 - `/skyblock game_stages <player> add <stage>`
 - `/skyblock game_stages <player> remove <stage>`