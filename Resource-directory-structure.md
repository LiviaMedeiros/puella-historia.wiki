# How f4samurai organize unit/costume/memoria/story IDs

## Live2D ID

The LIVE2D_ID simply consists of four-digits [UNIT_ID](#unit-id) and 2-digits [costume ID](#costume-id), eg: `100100` is Tamaki Iroha in her magical girl outfits, where the leading `1001` part is her unit ID, and the ending `00` part is her costume ID.

### Unit ID

Each magical girl **unit** has an four-digits ID. Note that, for example, [Tamaki Iroha](https://magireco.fandom.com/wiki/Tamaki_Iroha) and [Tamaki Iroha (Mizugi ver.)](https://magireco.fandom.com/wiki/Tamaki_Iroha_(Mizugi_ver.)) are distinct and different units, which have different unit IDs of `1001` and `1101`.

However, one magical girl unit can also have multiple switchable costumes. Each costume can (not sure whether it's "always" here) have its [corresponding quest and story](#scenariojsonadvscenario_7).

### Costume ID

Typically:

* `00` is the magical girl outfit.

* `01` is her un-transformed form, typically her school uniform or casual outfits.

* `50`, and `02`, `03`, ... etc are special ones, can be her seasonal outfits (winter wearing), sports suits, swimming suits, pajamas, or her special outfits in events or festivals, ...etc, in one word there are various types.

* `88` should be her appearance in PAPA's MagiRepo, however this costume is just still picture, not actually an animated Live2D model. Generally a distinct unit is rolled out with animated Live2D model (on April Fool's Day usually).

## Story/Quest ID

Most stories have their corresponding quest, with some exceptions. Similarly, most but not every quest has its corresponding story. A quest can also be linked to more than one small story slices/parts as well, so that you may have to click "SKIP" button multiple times before or after completing one quest.

Please refer to [/scenario/json/adv/](#scenariojsonadv).

# Directory structure of `resource/`

## /scenario/

Scenario (story) related files

### /scenario/img/

Image files related to/used in stories.

### /scenario/json/

Scripts of stories in JSON format, including [special ones](#scenariojsongeneral) which "acts" on your game home page.

#### /scenario/json/adv/

Adv[enture]. Story scripts are/were stored here locally but JP server at some point removed them from `asset_main.json`. (or maybe they even never included them in `asset_main.json` at all?) However, even if the story JSONs are no longer stored locally, the server still organizes the resource files in this way.

##### /scenario/json/adv/scenario_0/

Tutorial for beginners

##### /scenario/json/adv/scenario_1/

Main story

###### Challenge quests for the Main Story

##### /scenario/json/adv/scenario_2/

Another story

##### /scenario/json/adv/scenario_3/

Mahou shoujo story

##### /scenario/json/adv/scenario_4/

Mirrors story

##### /scenario/json/adv/scenario_5/

Event story

Each event has a four-digits event ID, eg. 

##### /scenario/json/adv/scenario_6/

Special story (and other miscellaneous ones)

##### /scenario/json/adv/scenario_7/

Costume story

#### /scenario/json/general/

* [LIVE2D_ID](#live2d-id).json

Special script which "acts" on your game home page. It describes facial expressions, voice filenames (played if enabled/downloaded), and body motions of a magical girl when she stands in front you in the game home page.

For [Sawa Sudachi](https://magireco.fandom.com/wiki/Sawa_Sudachi) and [Sawa Sudachi (Valentine's ver.)](https://magireco.fandom.com/wiki/Sawa_Sudachi_(Valentine%27s_ver.)), this file also contains Japanese subtitles because she cannot speak human-understandable language :-)

(Note that there're "translation devices" (翻訳装置) which can be used like wearable costumes, and if you chose to switch to/wear on the "translation device", you will hear as if Sudachi was able to speak in Japanese directly so that there won't be subtitles in this situation, as Japanese is already considered human-understandable :-) Besides, the "translated device" contains an actually *different* set of lines than normal)

For the now defunct EN server or rayshift's [Magia Translate](https://github.com/rayshift/magiatranslate) project, this file contains English subtitles.

(CN was a different case that Bilibili implemented [their own mechanism](https://github.com/segfault-bilibili/magireco_cn_char_text/blob/master/lobby_vo_char_text.json) to display Simplified Chinese subtitles)

(TW did not seem to have Traditional Chinese subtitles here at all?)

#### /scenario/json/oneShot/