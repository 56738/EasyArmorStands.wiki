> [!NOTE]
> Configuration was changed in v2.4.0.
> Make sure you are using the latest version.
>
> If you manually created a configuration file for an older version, it will be updated automatically.

> [!WARNING]
> Do not add comments to your configuration.
> Comments in the configuration file will be lost when it is saved.
>
> Do not edit the `_version` section.
> This is used to automatically migrate files to the latest version.

The configuration is located in `plugins/EasyArmorStands/config.yml`.  
This file is automatically created on server startup.

# Configuration files

## config.yml

### Discovery
Scanning selectable entities near the player.

* `editor.discovery.limit: 128`  
  How many entity selection buttons may be displayed to a player.

### Menu

* `editor.menu.background:`  
  The item which is used to fill empty slots in all menus.

### Button
Particles or display entities which can be clicked.

* `editor.button.interpolation-ticks: 1`  
  Movement interpolation ticks of display entities
* `editor.button.range: 64.0`  
  Buttons within this distance can be clicked.
* `editor.button.threshold: 0.1`  
  How close the cursor must be to a button to be able to click it.

### Scale
Buttons are rescaled if the player is far away.

* `editor.scale.max-distance: 64.0`  
  Buttons stop getting larger when the player is this far away.
* `editor.scale.min-distance: 5.0`  
  Buttons stop getting smaller when the player is this close.

### Selection

* `editor.selection.group.limit: 64`  
  How many entities can be selected at once (as a group).
* `editor.discovery.group.range: 128.0`  
  How large the group selection box may be.
* `editor.selection.range: 10.0`  
  How close an entity needs to be to allow selecting it.

### Tool

* `editor.tool:`  
  The [item](#item) which is used as a tool.

### Message

* `message.format:`  
  Styling used for messages. `<message>` is replaced with the message. Uses [MiniMessage](https://docs.advntr.dev/minimessage/format.html).
* `message.server-side-translation: true`  
  Whether the server should translate messages. Only disable this if your resource pack contains the EasyArmorStands translations.

### Update check
Automatically looks for updates.

> [!NOTE]
> You will be notified if an update is available.
>
> Updates will not be installed automatically.

* `update-check.enabled: true`  
  Periodically look for updates.

### Integration

Integrations can be enabled or disabled in the `integration` section.

> [!NOTE]
> Changes in the `integration` section are not applied on `/eas reload`. Restart your server after making changes.

## properties.yml
Contains configuration for all property types, including the items used to display them in the menu.

## menu/
Contains layout definitions of all menus.

# Types

## Item
All places where items can be configured support the following keys:

* `type`
* `name`  
  Uses [MiniMessage](https://docs.advntr.dev/minimessage/format.html).
* `description`  
  Uses [MiniMessage](https://docs.advntr.dev/minimessage/format.html).
* `data`
* `amount`
* `custom-model-data`