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
| 142 | ナボールナック部屋(誰もいない) / Nabooru knuckle room(Nobody in this room) |
| 143 | ナボールナック部屋(誰もいない) / Nabooru knuckle room(Nobody in this room) |
| 144 | ナボールナック部屋(誰もいない) / Nabooru knuckle room(Nobody in this room) |
| 145 | ナボールナック部屋(誰もいない) / Nabooru knuckle room(Nobody in this room) |
| 146~149 | ロード不可。 / Could not load |
| 150 | 井戸の底入り口 / Entry of Bottom of the well |
| 151 | 井戸の底入り口 / Entry of Bottom of the well |
| 152 | 井戸の底入り口 / Entry of Bottom of the well |
| 153 | 井戸の底入り口 / Entry of Bottom of the well |
| 154 | 双子の家 / Twin's house |
| 155 | 双子の家 / Twin's house |
| 156 | 双子の家 / Twin's house |
| 157 | 双子の家 / Twin's house |
| 158~170 | トライフォースのムービー?(操作不能) / Golden Goddesses movie?(could not move) |
| 171 | 城下町北西から入った路地裏(子供時代の朝) / Back alley from north-east of castle town(morning in childhood) |
| 172 | 城下町北西から入った路地裏(子供時代の夜) / Back alley from north-east of castle town(night in childhood) |
| 173 | 城下町北西から入った路地裏(大人時代の朝) / Back alley from north-east of castle town(morning in adult) |
| 174 | 城下町北西から入った路地裏(大人時代の夜) / Back alley from north-east of castle town(night in adult) |
| 175 | 門側から入った城下町(子供時代の朝) / castle town from gate side(morning in childhood) |
| 176 | 門側から入った城下町(子供時代の夜) / castle town from gate side(night in childhood) |
| 177 | 門側から入った城下町(大人時代の朝) / castle town from gate side(morning in adult) |
| 178 | 門側から入った城下町(大人時代の夜) / castle town from gate side(night in adult) |
| 179 | 門側から入った城下町(子供時代の朝) / castle town from gate side(morning in childhood) |
| 180 | ロード不可。 / Could not load |
| 181 | カカリコ村のなンでもや / Bazaar in Kakariko |
| 182 | カカリコ村のなンでもや / Bazaar in Kakariko |
| 183 | カカリコ村のなンでもや / Bazaar in Kakariko |
| 184 | カカリコ村のなンでもや / Bazaar in Kakariko |
| 185 | リンクの家 / Link's house |
| 186 | リンクの家 / Link's house |
| 187 | リンクの家 / Link's house |
| 188 | リンクの家 / Link's house |
| 189 | リンクの家 / Link's house |
| 190 | リンクの家(真っ暗で外に出れない) / Link's house(Blackout screen and could not out) |
| 191 | コキリのおみせ / Kokiri Shop |
| 192 | コキリのおみせ / Kokiri Shop |
| 193 | コキリのおみせ / Kokiri Shop |
| 194 | コキリのおみせ / Kokiri Shop |
| 195 | ドドンゴの洞窟(ボス部屋から出たところ) / Dodongo's Cavern from boss room |
| 196 | ドドンゴの洞窟(ボス部屋から出たところ) / Dodongo's Cavern from boss room |
| 197 | ドドンゴの洞窟(ボス部屋から出たところ) / Dodongo's Cavern from boss room |
| 198 | ドドンゴの洞窟(ボス部屋から出たところ) / Dodongo's Cavern from boss room |
| 199 | ものしり兄弟のおうち / House of the Know-it-All Brothers |
| 200 | ものしり兄弟のおうち / House of the Know-it-All Brothers |
| 201 | ものしり兄弟のおうち / House of the Know-it-All Brothers |
| 202 | ものしり兄弟のおうち / House of the Know-it-All Brothers |
| 203~216 | 城下町から出たハイラル平原(子守唄取得後のムービー?) / Hyrule Field from castle(after Lullaby Cutscne?) |
| 217 | ハイラル平原から入ったカカリコ村 / Kakariko from Hyrule Field |
| 218 | ハイラル平原から入ったカカリコ村 / Kakariko from Hyrule Field |
| 219 | ハイラル平原から入ったカカリコ村 / Kakariko from Hyrule Field |
| 220 | ハイラル平原から入ったカカリコ村 / Kakariko from Hyrule Field |
| 221 | ハイラル平原から入ったカカリコ村(エフェクトあり) / Kakariko from Hyrule Field(Effective) |
| 222 | ハイラル平原から入ったカカリコ村(エフェクトあり) / Kakariko from Hyrule Field(Effective) |
| 223 | ハイラル平原から入ったカカリコ村(エフェクトあり) / Kakariko from Hyrule Field(Effective) |
| 224 | ハイラル平原から入ったカカリコ村(エフェクトあり) / Kakariko from Hyrule Field(Effective) |
| 225 | ハイラル平原から入ったカカリコ村 / Kakariko from Hyrule Field |
| 226 | カカリコ村から墓地 / Graveyard from Kakariko |
| 227 | カカリコ村から墓地 / Graveyard from Kakariko |
| 228 | カカリコ村から墓地 / Graveyard from Kakariko |
| 229 | カカリコ村から墓地 / Graveyard from Kakariko |
| 230 | カカリコ村から墓地 / Graveyard from Kakariko |
| 231 | カカリコ村から墓地 / Graveyard from Kakariko |
| 232 | ハイラル平原からゾーラ川 / Zora's river from Hyrule Field |
| 233 | ハイラル平原からゾーラ川 / Zora's river from Hyrule Field |
| 234 | ハイラル平原からゾーラ川 / Zora's river from Hyrule Field |
| 235 | ハイラル平原からゾーラ川 / Zora's river from Hyrule Field |
| 236 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 237 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 238 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 239 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 240 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 241 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 242 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 243 | リンクの家からコキリの森(画面真っ白) / Kokiri Forest from Link's house((White screen) |
| 244 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 245 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 246 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 247 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 248 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 249 | リンクの家からコキリの森 / Kokiri Forest from Link's house |
| 250 | コキリの森から森の聖域 / Sacred Forest Meadow from Kokiri Forest |
| 251 | コキリの森から森の聖域 / Sacred Forest Meadow from Kokiri Forest |
| 252 | コキリの森から森の聖域 / Sacred Forest Meadow from Kokiri Forest |
| 253 | コキリの森から森の聖域 / Sacred Forest Meadow from Kokiri Forest |
| 254 | コキリの森から森の聖域 / Sacred Forest Meadow from Kokiri Forest |
| 255 | コキリの森から森の聖域 / Sacred Forest Meadow from Kokiri Forest |
| 256 | ハイラル平原からハイリア湖畔 / Lake Hylia from Hyrule Field |
| 257 | ハイラル平原からハイリア湖畔 / Lake Hylia from Hyrule Field |
| 258 | ハイラル平原からハイリア湖畔(ムービーあり) / Lake Hylia from Hyrule Field(with first cutscene) |
| 259 | ハイラル平原からハイリア湖畔 / Lake Hylia from Hyrule Field |
| 260 | ハイラル平原からハイリア湖畔 / Lake Hylia from Hyrule Field |
| 261 | ハイラル平原からハイリア湖畔 / Lake Hylia from Hyrule Field |
| 262 | ゾーラ川からゾーラの里 / Zora's domain from Zora's river |
| 263 | ゾーラ川からゾーラの里 / Zora's domain from Zora's river |
| 264 | ゾーラ川からゾーラの里(ムービーあり) / Zora's domain from Zora's river(with forst cutscene) |
| 265 | ゾーラ川からゾーラの里 / Zora's domain from Zora's river |
| 266 | ゾーラ川からゾーラの里 / Zora's domain from Zora's river |
| 267 | ゾーラ川からゾーラの里 / Zora's domain from Zora's river |
| 268 | ジャブクリア後のゾーラの泉 / Zora's Fountain after beating Jabu |
| 269 | ジャブクリア後のゾーラの泉 / Zora's Fountain after beating Jabu |
| 270 | ジャブクリア後のゾーラの泉 / Zora's Fountain after beating Jabu |
| 271 | ジャブクリア後のゾーラの泉 / Zora's Fountain after beating Jabu |
| 272 | ジャブクリア後のゾーラの泉(画面真っ白) / Zora's Fountain after beating Jabu(White Screen) |
| 273 | ジャブクリア後のゾーラの泉 / Zora's Fountain after beating Jabu |
| 274 | ジャブクリア後のゾーラの泉 / Zora's Fountain after beating Jabu |
| 275 | ジャブクリア後のゾーラの泉 / Zora's Fountain after beating Jabu |
| 276 | ジャブクリア後のゾーラの泉 / Zora's Fountain after beating Jabu |
| 277 | ハイラル平原からゲルドの谷 / Gerudo Valley from Hyrule Field |
| 278 | ハイラル平原からゲルドの谷 / Gerudo Valley from Hyrule Field |
| 279 | ハイラル平原からゲルドの谷(初回ムービーあり) / Gerudo Valley from Hyrule Field(with first cutscene) |
| 280 | ハイラル平原からゲルドの谷 / Gerudo Valley from Hyrule Field |
| 281 | ハイラル平原からゲルドの谷 / Gerudo Valley from Hyrule Field |
| 282 | ハイラル平原からゲルドの谷 / Gerudo Valley from Hyrule Field |
| 283 | ハイラル平原からゲルドの谷 / Gerudo Valley from Hyrule Field |
| 284 | コキリの森から迷いの森 / Lost Wood from Kokiri Forest |
| 285 | コキリの森から迷いの森 / Lost Wood from Kokiri Forest |
| 286 | コキリの森から迷いの森 / Lost Wood from Kokiri Forest |
| 287 | コキリの森から迷いの森 / Lost Wood from Kokiri Forest |
| 288 | コキリの森から迷いの森 / Lost Wood from Kokiri Forest |
| 289 | 幻影の砂漠から巨大邪神像 / Desert Colossus from Wasteland |
| 290 | 幻影の砂漠から巨大邪神像 / Desert Colossus from Wasteland |
| 291 | 幻影の砂漠から巨大邪神像(初回ムービーあり) / Desert Colossus from Wasteland(with first cutscene) |
| 292 | 幻影の砂漠から巨大邪神像 / Desert Colossus from Wasteland |
| 293 | 幻影の砂漠から巨大邪神像 / Desert Colossus from Wasteland |
| 294 | 幻影の砂漠から巨大邪神像 / Desert Colossus from Wasteland |
| 295 | ゲルドの谷からゲルドの砦 / Gerudo's Fortress from Gerudo Valley |
| 296 | ゲルドの谷からゲルドの砦 / Gerudo's Fortress from Gerudo Valley |
| 297 | ゲルドの谷からゲルドの砦(初回ムービーあり) / Gerudo's Fortress from Gerudo Valley(with first cutscene) |
| 298 | ゲルドの谷からゲルドの砦 / Gerudo's Fortress from Gerudo Valley |
| 299 | ゲルドの谷からゲルドの砦 / Gerudo's Fortress from Gerudo Valley |
| 300 | ゲルドの谷からゲルドの砦 / Gerudo's Fortress from Gerudo Valley |
| 301 | ゲルドの谷からゲルドの砦 / Gerudo's Fortress from Gerudo Valley |
| 302 | ゲルドの砦から幻影の砂漠 / Wasteland from Gerudo's Fortress |
| 303 | ゲルドの砦から幻影の砂漠 / Wasteland from Gerudo's Fortress |
| 304 | ゲルドの砦から幻影の砂漠 / Wasteland from Gerudo's Fortress |
| 305 | ゲルドの砦から幻影の砂漠 / Wasteland from Gerudo's Fortress |
| 306 | ガノン城脱出途中 / Ganon's castle escaping |
| 307 | ガノン城脱出途中 / Ganon's castle escaping |
| 308 | ガノン城脱出途中 / Ganon's castle escaping |
| 309 | ガノン城脱出途中 / Ganon's castle escaping |
| 310 | 城下町からハイラル城 / Hyrule castle from castle town |
| 311 | 城下町からハイラル城 / Hyrule castle from castle town |
| 312 | 城下町からガノン城(初回ムービーあり) / Ganon's castle from castle town(with first cutscene) |
| 313 | 城下町からガノン城 / Ganon's castle from castle town |
| 314 | 城下町からガノン城 / Ganon's castle from castle town |
| 315 | カカリコ村からデスマウンテン登山道 / Death Mountain Trail from kakariko |
| 316 | カカリコ村からデスマウンテン登山道 / Death Mountain Trail from kakariko |
| 317 | カカリコ村からデスマウンテン登山道(初回ムービーあり) / Death Mountain Trail from kakariko(with first cutscene) |
| 318 | カカリコ村からデスマウンテン登山道 / Death Mountain Trail from kakariko |
| 319 | カカリコ村からデスマウンテン登山道 / Death Mountain Trail from kakariko |
| 320 | カカリコ村からデスマウンテン登山道 / Death Mountain Trail from kakariko |
| 321 | カカリコ村からデスマウンテン登山道 / Death Mountain Trail from kakariko |
| 322 | カカリコ村からデスマウンテン登山道 / Death Mountain Trail from kakariko |
| 323 | カカリコ村からデスマウンテン登山道 / Death Mountain Trail from kakariko |
| 324 | カカリコ村からデスマウンテン登山道 / Death Mountain Trail from kakariko |
| 325 | デスマウンテン登山道からデスマウンテン火口 / Death Mountain Crater from Death Mountain Trail |
| 326 | デスマウンテン登山道からデスマウンテン火口 / Death Mountain Crater from Death Mountain Trail |
| 327 | デスマウンテン登山道からデスマウンテン火口(初回ムービーあり) / Death Mountain Crater from Death Mountain Trail(with first cutscene) |
| 328 | デスマウンテン登山道からデスマウンテン火口 / Death Mountain Crater from Death Mountain Trail |
| 329 | デスマウンテン登山道からデスマウンテン火口 / Death Mountain Crater from Death Mountain Trail |
| 330 | デスマウンテン登山道からデスマウンテン火口 / Death Mountain Crater from Death Mountain Trail |
| 331 | デスマウンテン登山道からゴロンシティ / Goron City from Death Mountain Trail |
| 332 | デスマウンテン登山道からゴロンシティ / Goron City from Death Mountain Trail |
| 333 | デスマウンテン登山道からゴロンシティ(初回ムービー) / Goron City from Death Mountain Trail(with first cutscene) |
| 334 | デスマウンテン登山道からゴロンシティ / Goron City from Death Mountain Trail |
| 335 | デスマウンテン登山道からゴロンシティ / Goron City from Death Mountain Trail |
| 336 | デスマウンテン登山道からゴロンシティ / Goron City from Death Mountain Trail |
| 337~340 | カエルのタイマー切れでキングゾーラ前? / King Zora from Frog Timer? |
| 341 | ハイラル平原からロンロン牧場 / Lon Lon Ranch from Hyrule Field |
| 342 | ハイラル平原からロンロン牧場 / Lon Lon Ranch from Hyrule Field |
| 343 | ハイラル平原からロンロン牧場(初回ムービーあり) / Lon Lon Ranch from Hyrule Field(with first cutscene) |
| 344~354 | ハイラル平原からロンロン牧場 / Lon Lon Ranch from Hyrule Field |
| 355 | 炎の神殿入り口 / Entry of Fire Temple |
| 356 | 炎の神殿入り口 / Entry of Fire Temple |
| 357 | 炎の神殿入り口 / Entry of Fire Temple |
| 358 | 炎の神殿入り口 / Entry of Fire Temple |
| 359 | 森の神殿入り口 / Entry of Forest Temple |
| 360 | 森の神殿入り口 / Entry of Forest Temple |
| 361 | 森の神殿入り口 / Entry of Forest Temple |
| 362 | 森の神殿入り口 / Entry of Forest Temple |
| 363 | 城下町の的あて屋 / Shooting gallery in castle town |
| 364 | 城下町の的あて屋 / Shooting gallery in castle town |
| 365 | 城下町の的あて屋 / Shooting gallery in castle town |
| 366 | 城下町の的あて屋 / Shooting gallery in castle town |
| 367 | 城下町から時の神殿前(子供時代の朝) / Front of Temple of Time from castle town(morning in childhood) |
| 368 | 城下町から時の神殿前(子供時代の夜) / Front of Temple of Time from castle town(night in childhood) |
| 369 | 城下町から時の神殿前(大人時代の朝) / Front of Temple of Time from castle town(morning in adult) |
| 370 | 城下町から時の神殿前(大人時代の夜) / Front of Temple of Time from castle town(night in adult) |
| 371 | ヴァルバジア部屋からダルニアがいる位置へ / Darunia's position from Valvagia room |
| 372 | ヴァルバジア部屋からダルニアがいる位置へ / Darunia's position from Valvagia room |
| 373 | ヴァルバジア部屋からダルニアがいる位置へ / Darunia's position from Valvagia room |
| 374 | ヴァルバジア部屋からダルニアがいる位置へ / Darunia's position from Valvagia room |
| 375 | ガノン城脱出途中 / Ganon's castle escaping |
| 376 | ガノン城脱出途中 / Ganon's castle escaping |
| 377 | ガノン城脱出途中 / Ganon's castle escaping |
| 378 | ガノン城脱出途中 / Ganon's castle escaping |
| 379 | カカリコ村からハイラル平原 / Hyrule Field from kakariko |
| 380 | カカリコ村からハイラル平原 / Hyrule Field from kakariko |
| 381 | カカリコ村からハイラル平原 / Hyrule Field from kakariko |
| 382 | カカリコ村からハイラル平原 / Hyrule Field from kakariko |
| 383 | ゾーラ川からハイラル平原 / Hyrule Field from Zora river |
| 384 | ゾーラ川からハイラル平原 / Hyrule Field from Zora river |
| 385 | ゾーラ川からハイラル平原 / Hyrule Field from Zora river |
| 386 | ゾーラ川からハイラル平原 / Hyrule Field from Zora river |
| 387 | コキリの森からハイラル平原 / Hyrule Field from Kokiri Forest |
| 388 | コキリの森からハイラル平原 / Hyrule Field from Kokiri Forest |
| 389 | コキリの森からハイラル平原 / Hyrule Field from Kokiri Forest |
| 390 | コキリの森からハイラル平原 / Hyrule Field from Kokiri Forest |
| 391 | ハイリア湖畔からハイラル平原 / Hyrule Field from Lake Hylia |
| 392 | ハイリア湖畔からハイラル平原 / Hyrule Field from Lake Hylia |
| 393 | ハイリア湖畔からハイラル平原 / Hyrule Field from Lake Hylia |
| 394 | ハイリア湖畔からハイラル平原 / Hyrule Field from Lake Hylia |
| 395 | ゲルドの砦からハイラル平原 / Hyrule Filed from Gerudo Valley |
| 396 | ゲルドの砦からハイラル平原 / Hyrule Filed from Gerudo Valley |
| 397 | ゲルドの砦からハイラル平原 / Hyrule Filed from Gerudo Valley |
| 398 | ゲルドの砦からハイラル平原 / Hyrule Filed from Gerudo Valley |
| 399 | デスマウンテン登山道からカカリコ村 / Kakariko from Death Mountain Trail |
| 400 | デスマウンテン登山道からカカリコ村 / Kakariko from Death Mountain Trail |
| 401 | デスマウンテン登山道からカカリコ村 / Kakariko from Death Mountain Trail |
| 402 | デスマウンテン登山道からカカリコ村 / Kakariko from Death Mountain Trail |
| 403 | 墓地からカカリコ村 / Kakariko from Graveyard |
| 404 | 墓地からカカリコ村 / Kakariko from Graveyard |
| 405 | 墓地からカカリコ村 / Kakariko from Graveyard |
| 406 | 墓地からカカリコ村 / Kakariko from Graveyard |
| 407 | ゾーラの里からゾーラ川(高いところから落ちる) / Zora river from Zora's Domain(falling from higher) |
| 408 | ゾーラの里からゾーラ川(高いところから落ちる) / Zora river from Zora's Domain(falling from higher) |
| 409 | ゾーラの里からゾーラ川(高いところから落ちる) / Zora river from Zora's Domain(falling from higher) |
| 410 | ゾーラの里からゾーラ川(高いところから落ちる) / Zora river from Zora's Domain(falling from higher) |
| 411 | ゾーラの里からゾーラ川 / Zora river from Zora's Domain |
| 412 | ゾーラの里からゾーラ川 / Zora river from Zora's Domain |
| 413 | ゾーラの里からゾーラ川 / Zora river from Zora's Domain |
| 414 | ゾーラの里からゾーラ川 / Zora river from Zora's Domain |
| 415 | ゾーラの泉からゾーラの里 / Zora's Domain from Zora's Fountain |
| 416 | ゾーラの泉からゾーラの里 / Zora's Domain from Zora's Fountain |
| 417 | ゾーラの泉からゾーラの里 / Zora's Domain from Zora's Fountain |
| 418 | ゾーラの泉からゾーラの里 / Zora's Domain from Zora's Fountain |
| 419 | ゲルドの谷(ゲルド族から見つかった?) / Gerudo Valley(Discovered by Gerudo?) |
| 420 | ゲルドの谷(ゲルド族から見つかった?) / Gerudo Valley(Discovered by Gerudo?) |
| 421 | ゲルドの谷(ゲルド族から見つかった?) / Gerudo Valley(Discovered by Gerudo?) |
| 422 | ゲルドの谷(ゲルド族から見つかった?) / Gerudo Valley(Discovered by Gerudo?) |
| 423 | 森の聖域から迷いの森 / Lost Wood from Sacred Forest Meadow |
| 424 | 森の聖域から迷いの森 / Lost Wood from Sacred Forest Meadow |
| 425 | 森の聖域から迷いの森 / Lost Wood from Sacred Forest Meadow |
| 426 | 森の聖域から迷いの森 / Lost Wood from Sacred Forest Meadow |
| 427-430 | 迷いの森(怪しいキノコのタイマー切れ?) / Lost Wood(Odd Mushroom's Timer?) |
| 431-434 | コキリの森から迷いの森 / Lost Wood from Kokiri Forest |
| 435-438 | ガノン城脱出途中 / Ganon's castle escaping |
| 439-442 | ゴロンシティからデスマウンテン登山道 / Death Mountain Trail from Goron City |
| 443-446 | デスマウンテン火口からデスマウンテン頂上 / Death Mountain Top from Death Mountain Crater |
| 447-450 | デスマウンテン火口からゴロンシティ / Goron City from Death Mountain Crater |
| 451-454 | みずうみ研究所(目玉クスリのタイマー切れ?) / Lakeside Laboratory(Eyedrops Timer?) |
| 455-458 | ガノンドルフを倒した後のムービー / Cutscene after beat Ganondorf |
| --- | --- |
| --- | --- |
| --- | --- |
| --- | --- |
| --- | --- |
| 820 | ガノンドルフを倒した後のムービー / Cutscene after beat Ganondorf |
| --- | --- |

# 参考 / Reference

TODO: ここに参考文献などを書く。  

TODO: Write reference in here.