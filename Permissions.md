Usually, it is enough to assign the `easyarmorstands.survival` or `easyarmorstands.creative` permission depending on the
type of your server. You only need to grant or deny the specific permissions below if you want to customize this.

Some features are only available with `easyarmorstands.creative` by default because they allow **duplicating items**.
For example, you could use `/eas undo` to revert removing an item from an armor stand, spawning a copy.
Be careful when allowing additional permissions on survival mode servers.

`easyarmorstands.clipboard` is safe for survival mode servers because it ignores items if you're not in creative mode.

Permissions are granted by default if a player also has the permission in the *Included in* column (or is OP).

Entity type names for permissions such as `easyarmorstands.destroy.<type>` are obtained by taking
the [Bukkit entity type name](https://jd.papermc.io/paper/1.21.1/org/bukkit/entity/EntityType.html), converting it to
lower case and removing underscores.

| Permission                                          | Description                                                    | Included in                 |
|-----------------------------------------------------|----------------------------------------------------------------|-----------------------------|
| `easyarmorstands.align`                             | Allow aligning entities to the block grid                      | `easyarmorstands.survival`  |
| `easyarmorstands.bentobox.bypass`                   | Allow bypassing BentoBox restrictions                          | *op*                        |
| `easyarmorstands.clipboard`                         | Allow copying properties                                       | `easyarmorstands.survival`  |
| `easyarmorstands.clone`                             | Allow cloning entities                                         | `easyarmorstands.creative`  |
| `easyarmorstands.color`                             | Allow using the color picker                                   | `easyarmorstands.creative`  |
| `easyarmorstands.convert`                           | Allow converting armor stands to item displays                 | `easyarmorstands.creative`  |
| `easyarmorstands.copy.entity`                       | Allow copying entities as items (armor stands or spawn eggs)   | `easyarmorstands.creative`  |
| `easyarmorstands.creative`                          | Allow spawning and editing armor stands and display entities   | *op*                        |
| `easyarmorstands.debug`                             | Allow viewing troubleshooting information                      | *op*                        |
| `easyarmorstands.destroy`                           | Allow destroying entities                                      | `easyarmorstands.destroy.*` |
| `easyarmorstands.destroy.armorstand`                | Allow destroying entities of type ARMOR_STAND                  | `easyarmorstands.creative`  |
| `easyarmorstands.destroy.blockdisplay`              | Allow destroying entities of type BLOCK_DISPLAY                | `easyarmorstands.creative`  |
| `easyarmorstands.destroy.interaction`               | Allow destroying entities of type INTERACTION                  | `easyarmorstands.creative`  |
| `easyarmorstands.destroy.itemdisplay`               | Allow destroying entities of type ITEM_DISPLAY                 | `easyarmorstands.creative`  |
| `easyarmorstands.destroy.textdisplay`               | Allow destroying entities of type TEXT_DISPLAY                 | `easyarmorstands.creative`  |
| `easyarmorstands.destroy.<type>`                    | Allow destroying entities of type <type>                       | *op*                        |
| `easyarmorstands.edit`                              | Allow using the editor                                         | `easyarmorstands.edit.*`    |
| `easyarmorstands.edit.armorstand`                   | Allow editing entities of type ARMOR_STAND                     | `easyarmorstands.survival`  |
| `easyarmorstands.edit.blockdisplay`                 | Allow editing entities of type BLOCK_DISPLAY                   | `easyarmorstands.creative`  |
| `easyarmorstands.edit.interaction`                  | Allow editing entities of type INTERACTION                     | `easyarmorstands.creative`  |
| `easyarmorstands.edit.itemdisplay`                  | Allow editing entities of type ITEM_DISPLAY                    | `easyarmorstands.creative`  |
| `easyarmorstands.edit.textdisplay`                  | Allow editing entities of type TEXT_DISPLAY                    | `easyarmorstands.creative`  |
| `easyarmorstands.edit.<type>`                       | Allow editing entities of type <type>                          | *op*                        |
| `easyarmorstands.fancyholograms.destroy`            | Allow destroying FancyHolograms holograms                      | *op*                        |
| `easyarmorstands.fancyholograms.edit`               | Allow editing FancyHolograms holograms                         | *op*                        |
| `easyarmorstands.fancyholograms.spawn`              | Allow spawning FancyHolograms holograms                        | *op*                        |
| `easyarmorstands.give`                              | Allow spawning the tool item                                   | `easyarmorstands.survival`  |
| `easyarmorstands.griefdefender.bypass`              | Allow bypassing GriefDefender restrictions                     | *op*                        |
| `easyarmorstands.griefprevention.bypass`            | Allow bypassing GriefPrevention restrictions                   | *op*                        |
| `easyarmorstands.group`                             | Allow editing groups of entities                               | `easyarmorstands.edit`      |
| `easyarmorstands.help`                              | Allow using the help command                                   | `easyarmorstands.edit`      |
| `easyarmorstands.history`                           | Allow showing the history                                      | `easyarmorstands.edit`      |
| `easyarmorstands.huskclaims.bypass`                 | Allow bypassing HuskClaims restrictions                        | *op*                        |
| `easyarmorstands.info`                              | Allow viewing details of the selected entity                   | `easyarmorstands.edit`      |
| `easyarmorstands.lands.bypass`                      | Allow bypassing Lands restrictions                             | *op*                        |
| `easyarmorstands.open`                              | Allow opening the menu                                         | `easyarmorstands.edit`      |
| `easyarmorstands.plotsquared.bypass`                | Allow bypassing PlotSquared restrictions                       | *op*                        |
| `easyarmorstands.position`                          | Allow teleporting entities                                     | `easyarmorstands.creative`  |
| `easyarmorstands.property.ai`                       | Allow editing easyarmorstands:entity/ai                        | `easyarmorstands.creative`  |
| `easyarmorstands.property.armorstand.arms`          | Allow editing easyarmorstands:armor_stand/arms                 | `easyarmorstands.survival`  |
| `easyarmorstands.property.armorstand.baseplate`     | Allow editing easyarmorstands:armor_stand/base_plate           | `easyarmorstands.survival`  |
| `easyarmorstands.property.armorstand.cantick`       | Allow editing easyarmorstands:armor_stand/can_tick             | `easyarmorstands.survival`  |
| `easyarmorstands.property.armorstand.lock`          | Allow editing easyarmorstands:armor_stand/lock                 | `easyarmorstands.survival`  |
| `easyarmorstands.property.armorstand.marker`        | Allow editing easyarmorstands:armor_stand/marker               | `easyarmorstands.creative`  |
| `easyarmorstands.property.armorstand.pose.body`     | Allow editing easyarmorstands:armor_stand/pose/body            | `easyarmorstands.survival`  |
| `easyarmorstands.property.armorstand.pose.head`     | Allow editing easyarmorstands:armor_stand/pose/head            | `easyarmorstands.survival`  |
| `easyarmorstands.property.armorstand.pose.leftarm`  | Allow editing easyarmorstands:armor_stand/pose/left_arm        | `easyarmorstands.survival`  |
| `easyarmorstands.property.armorstand.pose.leftleg`  | Allow editing easyarmorstands:armor_stand/pose/left_leg        | `easyarmorstands.survival`  |
| `easyarmorstands.property.armorstand.pose.rightarm` | Allow editing easyarmorstands:armor_stand/pose/right_arm       | `easyarmorstands.survival`  |
| `easyarmorstands.property.armorstand.pose.rightleg` | Allow editing easyarmorstands:armor_stand/pose/right_leg       | `easyarmorstands.survival`  |
| `easyarmorstands.property.armorstand.size`          | Allow editing easyarmorstands:armor_stand/size                 | `easyarmorstands.survival`  |
| `easyarmorstands.property.display.billboard`        | Allow editing easyarmorstands:display/billboard                | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.block`            | Allow editing easyarmorstands:block_display/block              | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.brightness`       | Allow editing easyarmorstands:display/brightness               | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.glow.color`       | Allow editing easyarmorstands:display/glowing/color            | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.item`             | Allow editing easyarmorstands:item_display/item                | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.item.transform`   | Allow editing easyarmorstands:item_display/transform           | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.rotation`         | Allow editing easyarmorstands:display/left_rotation            | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.scale`            | Allow editing easyarmorstands:display/scale                    | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.shearing`         | Allow editing easyarmorstands:display/right_rotation           | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.size`             | Allow editing easyarmorstands:display/box/height               | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.text`             | Allow editing easyarmorstands:text_display/text                | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.text.alignment`   | Allow editing easyarmorstands:text_display/alignment           | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.text.background`  | Allow editing easyarmorstands:text_display/background          | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.text.linewidth`   | Allow editing easyarmorstands:text_display/line_width          | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.text.seethrough`  | Allow editing easyarmorstands:text_display/see_through         | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.text.shadow`      | Allow editing easyarmorstands:text_display/shadow              | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.translation`      | Allow editing easyarmorstands:display/translation              | `easyarmorstands.creative`  |
| `easyarmorstands.property.display.viewrange`        | Allow editing easyarmorstands:display/view_range               | *op*                        |
| `easyarmorstands.property.equipment.body`           | Allow editing easyarmorstands:entity/equipment/body            | `easyarmorstands.survival`  |
| `easyarmorstands.property.equipment.chest`          | Allow editing easyarmorstands:entity/equipment/chest           | `easyarmorstands.survival`  |
| `easyarmorstands.property.equipment.feet`           | Allow editing easyarmorstands:entity/equipment/feet            | `easyarmorstands.survival`  |
| `easyarmorstands.property.equipment.hand`           | Allow editing easyarmorstands:entity/equipment/hand            | `easyarmorstands.survival`  |
| `easyarmorstands.property.equipment.head`           | Allow editing easyarmorstands:entity/equipment/head            | `easyarmorstands.survival`  |
| `easyarmorstands.property.equipment.legs`           | Allow editing easyarmorstands:entity/equipment/legs            | `easyarmorstands.survival`  |
| `easyarmorstands.property.equipment.offhand`        | Allow editing easyarmorstands:entity/equipment/off_hand        | `easyarmorstands.survival`  |
| `easyarmorstands.property.equipment.saddle`         | Allow editing easyarmorstands:entity/equipment/saddle          | *op*                        |
| `easyarmorstands.property.glow`                     | Allow editing easyarmorstands:entity/glowing                   | `easyarmorstands.creative`  |
| `easyarmorstands.property.gravity`                  | Allow editing easyarmorstands:armor_stand/gravity              | `easyarmorstands.survival`  |
| `easyarmorstands.property.interaction.responsive`   | Allow editing easyarmorstands:interaction/responsive           | `easyarmorstands.creative`  |
| `easyarmorstands.property.invulnerable`             | Allow editing easyarmorstands:armor_stand/invulnerable         | `easyarmorstands.creative`  |
| `easyarmorstands.property.location`                 | Allow editing easyarmorstands:entity/location                  | `easyarmorstands.survival`  |
| `easyarmorstands.property.name`                     | Allow editing easyarmorstands:entity/custom_name               | `easyarmorstands.creative`  |
| `easyarmorstands.property.name.visible`             | Allow editing easyarmorstands:entity/custom_name/visible       | `easyarmorstands.creative`  |
| `easyarmorstands.property.scale`                    | Allow editing easyarmorstands:entity/scale                     | *op*                        |
| `easyarmorstands.property.silent`                   | Allow editing easyarmorstands:entity/silent                    | `easyarmorstands.creative`  |
| `easyarmorstands.property.tags`                     | Allow editing easyarmorstands:entity/tags                      | *op*                        |
| `easyarmorstands.property.visible`                  | Allow editing easyarmorstands:entity/visible                   | `easyarmorstands.survival`  |
| `easyarmorstands.redo`                              | Allow redoing changes                                          | `easyarmorstands.creative`  |
| `easyarmorstands.reload`                            | Allow reloading the configuration                              | *op*                        |
| `easyarmorstands.residence.bypass`                  | Allow bypassing Residence restrictions                         | *op*                        |
| `easyarmorstands.select`                            | Allow selecting matching entities using a selector             | `easyarmorstands.survival`  |
| `easyarmorstands.select.tag`                        | Allow selecting entities with a certain tag                    | *op*                        |
| `easyarmorstands.snap`                              | Allow configuring the snapping increment                       | `easyarmorstands.survival`  |
| `easyarmorstands.spawn`                             | Allow spawning entities                                        | `easyarmorstands.spawn.*`   |
| `easyarmorstands.spawn.armorstand`                  | Allow spawning entities of type ARMOR_STAND                    | `easyarmorstands.creative`  |
| `easyarmorstands.spawn.blockdisplay`                | Allow spawning entities of type BLOCK_DISPLAY                  | `easyarmorstands.creative`  |
| `easyarmorstands.spawn.interaction`                 | Allow spawning entities of type INTERACTION                    | `easyarmorstands.creative`  |
| `easyarmorstands.spawn.itemdisplay`                 | Allow spawning entities of type ITEM_DISPLAY                   | `easyarmorstands.creative`  |
| `easyarmorstands.spawn.textdisplay`                 | Allow spawning entities of type TEXT_DISPLAY                   | `easyarmorstands.creative`  |
| `easyarmorstands.spawn.<type>`                      | Allow spawning entities of type <type>                         | *op*                        |
| `easyarmorstands.survival`                          | Allow editing armor stands and their basic properties          | `easyarmorstands.creative`  |
| `easyarmorstands.towny.bypass`                      | Allow bypassing Towny restrictions                             | *op*                        |
| `easyarmorstands.traincarts.model`                  | Allow using the TrainCarts resource pack model browser         | *op*                        |
| `easyarmorstands.undo`                              | Allow undoing changes                                          | `easyarmorstands.creative`  |
| `easyarmorstands.update.notify`                     | Be notified when a new version of EasyArmorStands is available | *op*                        |
| `easyarmorstands.version`                           | Allow viewing the plugin version                               | `easyarmorstands.edit`      |
| `easyarmorstands.worldguard.bypass`                 | Allow bypassing WorldGuard restrictions                        | *op*                        |

