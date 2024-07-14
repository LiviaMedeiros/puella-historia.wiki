## scenario/

Scenario (story) related files

### scenario/img/

Image files related to/used in stories.

### scenario/json/

Scripts of stories in JSON format, including [special ones](#scenariojsongeneral) which "acts" on your game home page.

#### scenario/json/adv/

Adv[enture]. Story scripts are/were stored here locally but JP server at some point removed them from `asset_main.json`. (or maybe they even never included them in `asset_main.json` at all?)

##### scenario/json/adv/scenario_0/

Tutorial for beginners

##### scenario/json/adv/scenario_1/

Main story

##### scenario/json/adv/scenario_2/

Another story

##### scenario/json/adv/scenario_3/

Mahou shoujo story

##### scenario/json/adv/scenario_4/

Mirrors story

##### scenario/json/adv/scenario_5/

Event story

##### scenario/json/adv/scenario_6/

Special story (and other miscellaneous)

##### scenario/json/adv/scenario_7/

Costume story

#### scenario/json/general/

* [LIVE2D_ID].json

Special script which "acts" on your game home page. It describes facial expressions, voice filenames (played if enabled/downloaded), and body motions of a magical girl when she stands in front you in the game home page.

For [Sawa Sudachi](https://magireco.fandom.com/wiki/Sawa_Sudachi) and [Sawa Sudachi (Valentine's ver.)](https://magireco.fandom.com/wiki/Sawa_Sudachi_(Valentine%27s_ver.)), this file also contains Japanese subtitles because she cannot speak human-understandable language :-)

(Note that there're "translation devices" (翻訳装置) which can be used like wearable costumes, and if you chose to switch to/wear on the "translation device", Sudachi speaks in Japanese so that there won't be subtitles in this situation. Besides, the "translated device" contains an actually *different* set of lines than normal)

For the now defunct EN server or rayshift's [Magia Translate](https://github.com/rayshift/magiatranslate) project, this file contains English subtitles.

(CN was a different case that Bilibili implemented [their own mechanism](https://github.com/segfault-bilibili/magireco_cn_char_text/blob/master/lobby_vo_char_text.json) to display Simplified Chinese subtitles)

(TW did not seem to have Traditional Chinese subtitles here at all?)

#### scenario/json/oneShot/