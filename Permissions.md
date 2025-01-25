| Permission                                          | Description                                                                                                       | 
|-----------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| fusion.admin                                        | Change the storage type (sqlite, mysql) ingame |
| fusion.admin.use                                    | Open the profession gui for other players |
| fusion.auto                                         | Permits to use `/craft auto` (automatic crafting in manual crafting mechanic)                                     |
| fusion.browse                                       | When set to `false`, the player wont be able to use `/craft browse` anymore. If not set, its default is `true`.   |
| fusion.craftedby                                    | When permitted, crafted items from the player will be signed so that others can see it's initials                 |
| fusion.experience.[profession].boost.[amount]       | Provides a specific amount of profession-exp boost (example: 20 -> 20%). Does not work with 0.5 -> 0.5%. |
| fusion.recipes                                      | Allows to use all recipes.                                                                                        |
| fusion.recipe.*                                     | Allows to use all recipes.                                                                                        |
| fusion.recipe.[recipe]                              | Allows to use only one single recipe of the internal recipe name.                                                 |
| fusion.reload                                       | Permits to use `/craft reload` which reloads the whole plugin.                                                    |
| fusion.limit.[amount]                               | The maximum amount of professions a player can join at the same time.                                             |
| fusion.use.*                                        | Allows to join all professions.                                                                                   |
| fusion.use.[profession]                             | Allows to join a specific profession of the internal profession name.                                             |
| fusion.craft.use.categories                         | Allow to directly open categories in professions through `/craft use <profession>:<category>`. |
| fusion.rank.[rank]                                  | Set a specific rank for the player that can be embedded in the recipes and professions as a condition.            |
| fusion.queue.limit.[amount]                         | The global limit of how many recipes can be queued with the queue mechanic at the same time.                      |
| fusion.queue.[profession].limit.[amount]            | The profession's limit of how many recipes can be queued with the queue mechanic at the same time.                |
| fusion.queue.[profession].[category].limit.[amount] | The limit of the professions category of how many recipes can be queued with the queue mechanic at the same time. |
| fusion.cooldown.<amount>                                        | Cooldown represents how long it takes to craft items. `fusion.cooldown.50` would allow players to craft items 50% faster. The `<amount>` effects how fast items will craft. |
| fusion.experience.<profession>.boost.<amount>                                        | This permission will give your players an experience boost. Permissions stack. Example: `fusion.experience.<profession>.boost.20` & `fusion.experience.<profession>.boost.30`, you will get a total of 50% accumulated bonus |