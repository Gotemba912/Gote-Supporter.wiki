# Gote-Supporter Config
Gote-Supporter Configとは、Gote-Supporterの設定を変更することができます。  
## Gote-Supporter Config Pack
Gote-Supporter Config Packとは、Gote-Supporterの設定を保存することができます。  
このパックは、グローバルリソースにのみ適用が可能です。  
[今すぐ最新のConfig Packをダウンロード](https://github.com/Gotemba912/gote-blog-files/blob/main/Gote-Supporter_Config.mcpack?raw=true)  
※うまくダウンロードできない場合は右クリックして「名前をつけてリンク先を保存」

なお、設定はMinecraftの設定画面の「Gote-Supporter」の欄にある「Config」で、確認することができます。  
この画面から直接設定変更は現状できません。  
設定を変更するには、`ConfigPack/ui/_global_variables.json`を編集する必要があります。
![image](https://user-images.githubusercontent.com/78265558/223422323-456fcec3-d882-45d9-aef9-1c37c3be24d4.png)

## 各設定項目
※型の説明  
真偽値: `true` か `false`  
文字列: `"文字列"`  
数値: `1`  
***
### `$hud_compass`
型: 真偽値  
デフォルト: `true`  

HUDにコンパスと時計を表示  
***
### `$show_recoverycompass`
型: 真偽値  
デフォルト: `false`  

HUDのコンパスにリカバリーコンパスを追加(ベータ!)  
これはゲームのクラッシュをもたらす可能性があります!  
***
### `$f1_f8_location`
型: 文字列  
デフォルト: `"top"`  

HUDのF1/F8ボタンの位置(タッチ)  
`"top"` = 上のチャットボタンなどと並べて表示 (デフォルト)  
`"right"` = 右下に表示  
***
### `$show_hotbar_navigator`
型: 真偽値  
デフォルト: `false`  

HUDのホットバーナビゲーターの表示(タッチ)  
***
### `$chat_tab_button_type`
型: 文字列  
デフォルト: `"vertical"`  

チャット画面のTabキーの配置  
`"vertical"` = 右下に並べて配置  
`"horizontal"` = 下のチャット設定ボタンなどと並べて表示  
***
### `$new_play_screen`
型: 真偽値  
デフォルト: `true`  

Gote-Supporterで一新したプレイ画面  
> ⚠プレイ画面は今後、OreUIに置き換わる可能性があります。  
> 今後のMinecraftのアップデートでこの設定は機能しなくなる可能性があることに注意してください。
***
### `$play_screen_tab`
型: 真偽値  
デフォルト: `true`  

プレイ画面のワールドタブとフレンドタブでタブ分けする  
> ⚠プレイ画面は今後、OreUIに置き換わる可能性があります。  
> 今後のMinecraftのアップデートでこの設定は機能しなくなる可能性があることに注意してください。
***
### `$show_item_id_aux`
型: 真偽値  
デフォルト: `false`  

インベントリ画面でItem ID Auxを表示する(JSON UIクリエイター向け)  
> ⚠マウスやコントローラーにのみ対応しております。  
> タッチは対応しておりません。
***
### `$playerlist_key`
型: 文字列  
デフォルト: `"tab"`  

HUDでプレイヤーリストを表示するキー  
`"tab"` = Tabキー  
`"f10"` = F10
> ⚠これ以外のキーは対応していません。  
> キーボードにのみ対応しております。