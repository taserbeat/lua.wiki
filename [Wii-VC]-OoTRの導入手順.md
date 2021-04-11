# 概要

このページでは、OoT Randomizer (OoTR) をWii Virtual Consoleで遊ぶための導入手順を紹介します。  
導入の確認ができたときのOoTRはStable (Ver 6.0)です。  

# 必要なもの

- Wii (Homebrew Channel導入済み)

- PC (OS: Windows)

- SDカード

- [gzinjectGUI](https://drive.google.com/file/d/1RSgRY-Gms5p0T6aFUWfqu7CawJ5nsHSr/view)

- Wad Manager

- 時のオカリナのVer 1.2正規wad (日本語版 or 英語版)

- 時のオカリナのVer 1.0のロム (日本語版 or 英語版)

# 導入手順

1. https://ootrandomizer.com/ にアクセスする

2. 好みの設定を行った後、時のオカリナVer 1.0のロムファイルをベースに`.z64 (N64/Emulator)`を出力する

3. gzinjectGUIで以下の設定を行う

| 項目 | 設定値 |
| --- | --- |
| Compressed ROM (32MB) | 手順2.で出力した`.z64`ファイルのパス |
| Donor WAD (Vanilla OOT) | 時のオカリナのwadファイルのパス |
| Channel ID | NRKE |
| Channel Title | OOT Randomizer |
| DPad-Left | Off |
| DPad-Right | Off |
| DPad-Up | On |
| DPad-Down | Off |
| C-Srick Down > L | On |
| Output Directory | 出力するOoTRのwadファイルパス (任意) |

4. Generate WADを押すと、OoTRのwadファイルが出力される

5. HomebrewからWad Managerを起動し、OoTRのwadをインストールする

以上でOoTRがWiiのチャンネルに追加されて遊べるようになります。

# 参考

- OoTR Wii Virtual Console  
    https://wiki.ootrandomizer.com/index.php?title=Wii_Virtual_Console

- Wii Homebrew (Wad Manager 1.9)
    https://wiihomebrew.org/ 