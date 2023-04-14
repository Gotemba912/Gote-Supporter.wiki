# Gote-Supporter Config
Gote-Supporter Config allows you to change the configuration of Gote-Supporter.  
## Gote-Supporter Config Pack
Gote-Supporter Config Pack allows you to save Gote-Supporter configuration.  
This pack can only be applied to global resources.  
[Download the latest Config Pack now](https://github.com/Gotemba912/gote-blog-files/blob/main/Gote-Supporter_Config.mcpack?raw=true)  
*If you have trouble downloading it, right click and "Save Link As."

The settings can be found in the "Config" section of the Minecraft settings screen under "Gote-Supporter".  
It is currently not possible to change the settings directly from this screen.  
To change the settings, you need to edit `ConfigPack/ui/_global_variables.json`.
![image](https://user-images.githubusercontent.com/78265558/223427902-8026bd83-0cbd-41a8-8b68-8130b56c6c6f.png)

## Each setting item
*Description of type  
Boolean: `true` or `false`.  
String: `"string"`.  
Numeric value: `1`.  
***
### `$hud_compass`
Type: boolean  
Default: `true`.  

Display compass and clock on HUD.  
***
### `$show_recoverycompass`
Type: boolean  
Default: `false`.  

Add recovery compass to HUD compass (beta!)  
This can result in game crashes!  
***
### `$f1_f8_location`
type: string  
Default: `"top"`.  

Location of the F1/F8 button on the HUD (touch).  
`"top"` = displayed alongside the top chat button, etc. (default).  
`"right"` = displayed at bottom right.  
***
### `$show_hotbar_navigator`
type: boolean  
Default: `false`.  

Show HUD hotbar navigator (touch).  
***
### `$chat_tab_button_type`
type: string  
Default: `"vertical"`.  

Placement of the Tab key on the chat screen.  
`"vertical"` = aligned with the bottom right corner.  
`"horizontal"` = aligned with chat settings buttons, etc. below.  
***
### `$new_play_screen`
Type: boolean  
Default: `true`.  

New play screen with Gote-Supporter  
> ⚠The play screen may be replaced by OreUI in the future.  
> Note that this setting may no longer work with future Minecraft updates.
***
### `$play_screen_tab`
Type: boolean  
Default: `true`.  

Separate tabs for world and friends tabs on the play screen.  
> ⚠The play screen may be replaced by OreUI in the future.  
> Note that this setting may not work with future Minecraft updates.
***
### `$show_item_id_aux`
Type: boolean  
Default: `false`.  

Show Item ID Aux on inventory screen (for JSON UI creators)  
> ⚠Only mouse and controller are supported.  
> Touch is not supported.
***
### `$playerlist_key`
Type: string  
Default: `"tab"`  

Key to display player list in HUD  
`"tab"` = Tab Key  
`"f10"` = F10 Key
> ⚠No other keys are supported.  
> Only keyboards are supported.