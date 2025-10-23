# Gote-Supporter Config
Gote-Supporter Configとは、Gote-Supporterの設定を変更することができます。  
## Gote-Supporter Config Pack
Gote-Supporter Config Packとは、Gote-Supporterの設定を保存することができます。  
このパックは、グローバルリソースにのみ適用が可能です。  
[今すぐ最新のConfig Packをダウンロード](https://github.com/GotembaYuka/haihubutu/raw/main/minecraft/Gote-Supporter_Config.mcpack)  
※うまくダウンロードできない場合は右クリックして「名前をつけてリンク先を保存」

なお、設定はMinecraftの設定画面の「Gote-Supporter」の欄にある「Config」で、確認することができます。  
この画面から直接設定変更は現状できません。  
設定を変更するには、`ConfigPack/ui/_global_variables.json`を編集する必要があります。
![image](https://user-images.githubusercontent.com/78265558/223422323-456fcec3-d882-45d9-aef9-1c37c3be24d4.png)

★コンフィグをかんたんに生成できるツールをつくりました！★  
こちらからどぞ https://gotembayuka.github.io/minecraft_addons/gote-supporter-config/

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
### `$start_screen_gamertag`
型: 真偽値  
デフォルト: `true`  

スタート画面にゲーマータグとアイコンを表示
***
### `$show_gote_version`
型: 真偽値  
デフォルト: `true`  

スタート画面にGote-Supporterの情報を表示
***
### `$show_build_number`
型: 真偽値  
デフォルト: `false`  

スタート画面にマイクラのビルド番号を表示
***
### `$inventory_screen_statusbar`
型: 真偽値  
デフォルト: `true`  

インベントリ画面などにHPや空腹度などを表示
***
### `$chest_screen_paperdoll`
型: 真偽値  
デフォルト: `true`  

チェスト画面などに自分の人形を表示
***
### `$show_hotbar_navigator`
型: 真偽値  
デフォルト: `false`  

HUDのホットバーナビゲーターの表示(タッチ)
***
### `$show_hotbar_number`
型: 真偽値  
デフォルト: `false`  

ホットバーに数字を表示  
***
### `$show_recoverycompass`
型: 真偽値  
デフォルト: `false`  

HUDのコンパスにリカバリーコンパスを追加(ベータ!)  
これはゲームのクラッシュをもたらす可能性があります!  
***
### `$f1_f8_location`
型: 文字列  
デフォルト: `"right"`  

HUDのF1/F8ボタンの位置(タッチ)  
`"top"` = 上のチャットボタンなどと並べて表示 (デフォルト)  
`"right"` = 右下に表示  
`"none"` = 非表示
***
### `$chat_tab_button_type`
型: 文字列  
デフォルト: `"vertical"`  

チャット画面のTabキーの配置  
`"vertical"` = 右下に並べて配置  
`"horizontal"` = 下のチャット設定ボタンなどと並べて表示  
***
### `$play_screen_doubleclick`
型: 真偽値  
デフォルト: `false`  

プレイ画面のワールドのボタンをダブルクリックしないと入れないようにする
***
### `$playerlist_key`
型: 文字列  
デフォルト: `"tab"`  

HUDでプレイヤーリストを表示するキー  
`"tab"` = Tabキー  
`"f10"` = F10
> [!WARNING]
> これ以外のキーは対応していません。  
> キーボードにのみ対応しております。
***
### `$show_locked_trade_items`
型: 真偽値  
デフォルト: `true`  

村人が売る予定のアイテムを表示する
***
### `$enable_force_trade`
型: 真偽値  
デフォルト: `false`  

村人が売る予定のアイテムを強制的に購入できるようにする
> [!CAUTION]
> これを有効にすると取引の面白さがなくなる可能性があります!!  
> また、これをサーバーで使うとBANされるかもしれません！  
> これを使ったことにより起こった問題について、YuuhaLandは責任を負いかねます！  
> くれぐれも自己責任でお願いします！m(__)m