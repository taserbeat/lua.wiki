# 概要 / Abstract

ExitIDはリンクがどこから(または、どうやって)マップから出たかを表すゲーム内IDである。  
このゲームではExitIDを元に次にロードされるマップが決まるため、ExitIDを操作できれば次のマップを自由に選ぶことができる。  
これは練習や再現、動画を収録するときにかなり便利である。

ExitID means where (or how) Link exit from the map.  
In this game, the following map is loaded based on ExitID so we can choose next map by manipulating the ExitID.  
It's very useful for practice, reproduction, recording.  

# 内容 / Body

ExitIDによって決まる次のマップはリンクが大人か子供かでも変化する。  
以下は大人、子供それぞれでExitIDを試してみた結果である。  

The next map, determined by the Exit ID, will change depending on whether the link is adult or child.  
The following are the results of trying Exit ID for adults and children respectively.

[大人/Adult](https://github.com/taserbeat/lua/wiki/ExitID#%E5%A4%A7%E4%BA%BAadult)  
TODO: 子供の表へのリンクを張る

## 大人/Adult

| ExitID | 次のマップ / Next Map |
| --- | --- |
| 0 | デクの樹サマの入り口。 / Entry of Deku Tree |
| 1 | デクの樹サマの入り口。 / Entry of Deku Tree |
| 2 | ドドンゴの洞窟の入り口。 / Entry of Dodongo's Cavern |
| 3 | ドドンゴの洞窟の入り口。 / Entry of Dodongo's Cavern |
| 4 | ドドンゴの洞窟の入り口。 / Entry of Dodongo's Cavern |
| 5 | ドドンゴの洞窟の入り口。 / Entry of Dodongo's Cavern |
| 6 | ゲルドの修練場の入り口。 / Entry of Gerudo Training Ground |
| 7 | ゲルドの修練場の入り口。 / Entry of Gerudo Training Ground |
| 8 | ゲルドの修練場の入り口。 / Entry of Gerudo Training Ground |
| 9 | ゲルドの修練場の入り口。 / Entry of Gerudo Training Ground |
| 10 | ファントムガノンの部屋。 / Phantom Ganon room |
| 11 | ファントムガノンの部屋。 / Phantom Ganon room |
| 12 | ファントムガノンの部屋。 / Phantom Ganon room |
| 13 | ファントムガノンの部屋。 / Phantom Ganon room |
| 14 | 水の神殿の入り口。 / Entry of Water Temple |
| 15 | 水の神殿の入り口。 / Entry of Water Temple |
| 16 | 水の神殿の入り口。 / Entry of Water Temple |
| 17 | 水の神殿の入り口。 / Entry of Water Temple |
| 18~37 | ロード不可。 / Could not load |
| 38 | ジャブジャブ様のお腹 / Entry of Jabu |
| 39 | ジャブジャブ様のお腹 / Entry of Jabu |
| 40 | ジャブジャブ様のお腹 / Entry of Jabu |
| 41 | ジャブジャブ様のお腹 / Entry of Jabu |
| 42 | ジャブジャブ様のお腹 / Entry of Jabu |
| 43 | 王家の墓穴 / Royal Family's Tomb |
| 44 | 王家の墓穴 / Royal Family's Tomb |
| 45 | 王家の墓穴 / Royal Family's Tomb |
| 46 | 王家の墓穴 / Royal Family's Tomb |
| 47 | 王家の墓穴 / Royal Family's Tomb |
| 48 | 王家の墓穴 / Royal Family's Tomb |
| 49 | 城下町から出た門(子供時代の朝) / Gate from castle town(morning in childhood) |
| 50 | 城下町から出た門(子供時代の夜) / Gate from castle town(night in childhood) |
| 51 | 城下町から出た門(大人時代の朝) / Gate from castle town(morning in adult) |
| 52 | 城下町から出た門(大人時代の夜) / Gate from castle town(night in adult) |
| 53 | 闇の神殿の入り口 / Entry of Shadow Temple |
| 54 | 闇の神殿の入り口 / Entry of Shadow Temple |
| 55 | 闇の神殿の入り口 / Entry of Shadow Temple |
| 56 | 闇の神殿の入り口 / Entry of Shadow Temple |
| 57 | 的当て屋 / Shooting Gallery |
| 58 | 的当て屋 / Shooting Gallery |
| 59 | 的当て屋 / Shooting Gallery |
| 60 | 的当て屋 / Shooting Gallery |
| 61 | ハイラル城近くの隠し穴 / Hidden hole near castle |
| 62 | ハイラル城近くの隠し穴 / Hidden hole near castle |
| 63 | ハイラル城近くの隠し穴 / Hidden hole near castle |
| 64 | ハイラル城近くの隠し穴 / Hidden hole near castle |
| 65 | みずうみ研究所 / Lakeside Laboratory |
| 66 | みずうみ研究所 / Lakeside Laboratory |
| 67 | みずうみ研究所 / Lakeside Laboratory |
| 68 | みずうみ研究所 / Lakeside Laboratory |
| 69~72 | ロード不可。 / Could not load |
| 73 | ハイリアの盾がある墓地 / Graveyard having Hylian Shild |
| 74 | ハイリアの盾がある墓地 / Graveyard having Hylian Shild |
| 75 | ハイリアの盾がある墓地 / Graveyard having Hylian Shild |
| 76 | ハイリアの盾がある墓地 / Graveyard having Hylian Shild |
| 77 | コッコ集めゲーム部屋 / Taron's cocco game room |
| 78 | コッコ集めゲーム部屋 / Taron's cocco game room |
| 79 | コッコ集めゲーム部屋 / Taron's cocco game room |
| 80 | コッコ集めゲーム部屋 / Taron's cocco game room |
| 81 | 時の神殿 / Templae of Time |
| 82 | 時の神殿 / Templae of Time |
| 83 | 時の神殿 / Templae of Time |
| 84 | 時の神殿 / Templae of Time |
| 85 | 時の神殿 / Templae of Time |
| 86 | 時の神殿 / Templae of Time |
| 87 | 時の神殿 / Templae of Time |
| 88 | 時の神殿 / Templae of Time |
| 89 | 時の神殿 / Templae of Time |
| 90 | 時の神殿 / Templae of Time |
| 91 | 時の神殿 / Templae of Time |
| 92 | 時の神殿 / Templae of Time |
| 93 | 時の神殿 / Templae of Time |
| 94 | 時の神殿 / Templae of Time |
| 95 | 時の神殿 / Templae of Time |
| 96 | 時の神殿 / Templae of Time |
| 97 | 宝箱屋 / Treasure Box Shop |
| 98 | 宝箱屋 / Treasure Box Shop |
| 99 | 宝箱屋 / Treasure Box Shop |
| 100 | 宝箱屋 / Treasure Box Shop |
| 101 | 民家から出た路地裏(子供時代の朝) / Back alley from a private house(morning in childhood) |
| --- | --- |
| 102 | 民家から出た路地裏(子供時代の夜) / Back alley from a private house(night in childhood) |
| 103 | 民家から出た路地裏(大人時代の朝) / Back alley from a private house(morning in Adult) |
| 104 | 民家から出た路地裏(大人時代の夜) / Back alley from a private house(night in Adult) |
| 105 | 森のメダルのムービー / Forest medallion Cutscene |
| 106 | 森のメダルのムービー / Forest medallion Cutscene |
| 107 | 森のメダルのムービー / Forest medallion Cutscene |
| 108 | 森のメダルのムービー / Forest medallion Cutscene |
| 109 | 森のメダルのムービー(画面真っ白) / Forest medallion Cutscene(White screen) |
| 110 | 森のメダルのムービー(画面真っ白) / Forest medallion Cutscene(White screen) |
| 111 | 森のメダルのムービー / Forest medallion Cutscene |
| 112 | クスリ屋(わらしべイベント) / Potion Shop(trade event) |
| 113 | クスリ屋(わらしべイベント) / Potion Shop(trade event) |
| 114 | クスリ屋(わらしべイベント) / Potion Shop(trade event) |
| 115 | クスリ屋(わらしべイベント) / Potion Shop(trade event) |
| 116~119 | ロード不可。 / Could not load |
| 120 | ゼルダ城の中庭(子供時代の朝) / Zelda's castle courtyard(morning in childhood) |
| 121 | ゼルダ城の中庭(子供時代の夜) / Zelda's castle courtyard(night in childhood) |
| 122 | ゼルダ城の中庭(大人時代の朝) / Zelda's castle courtyard(morning in adult) |
| 123 | ゼルダ城の中庭(大人時代の夜) / Zelda's castle courtyard(night in adult) |
| 124 | 城下町のルピー壺部屋 / Rupee vase room in castle town |
| 125 | 城下町のルピー壺部屋 / Rupee vase room in castle town |
| 126 | 城下町のルピー壺部屋 / Rupee vase room in castle town |
| 127 | 城下町のルピー壺部屋 / Rupee vase room in castle town |
| 128 | 魂の神殿の入り口 / Entry of Spirit Temple |
| 129 | 魂の神殿の入り口 / Entry of Spirit Temple |
| 130 | 魂の神殿の入り口 / Entry of Spirit Temple |
| 131 | 魂の神殿の入り口 / Entry of Spirit Temple |
| 132 | 魂の神殿の入り口 / Entry of Spirit Temple |
| 133 | 魂の神殿の入り口 / Entry of Spirit Temple |
| 134 | 氷の洞窟の入り口 / Entry of Ice cave |
| 135 | 氷の洞窟の入り口 / Entry of Ice cave |
| 136 | 氷の洞窟の入り口 / Entry of Ice cave |
| 137 | 氷の洞窟の入り口 / Entry of Ice cave |
| 138 | 氷の洞窟の入り口 / Entry of Ice cave |
| 139 | ナボールナック部屋(誰もいない) / Nabooru knuckle room(Nobody in this room) |
| 140 | ナボールナック部屋(誰もいない) / Nabooru knuckle room(Nobody in this room) |
| 141 | ナボールナック部屋のムービー / Nabooru knuckle room's movie |
| --- | --- |
| --- | --- |
| --- | --- |
| --- | --- |

# 参考 / Reference

TODO: ここに参考文献などを書く。  

TODO: Write reference in here.