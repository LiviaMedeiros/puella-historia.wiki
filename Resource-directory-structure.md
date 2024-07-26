# How f4samurai organize unit/costume/memoria/story IDs

## Live2D ID

The `live2dId` simply consists of 4-digits [Unit ID](#unit-id) and 2-digits [Costume ID](#costume-id), eg: `100100` is Tamaki Iroha in her magical girl outfits, where the leading `1001` part is her unit ID, and the ending `00` part is her costume ID.

### Unit ID

Each magical girl **unit** has an 4-digits Unit ID, internally referenced as `charaId`.

Note that, for example, [Tamaki Iroha](https://magireco.fandom.com/wiki/Tamaki_Iroha) and [Tamaki Iroha (Mizugi ver.)](https://magireco.fandom.com/wiki/Tamaki_Iroha_(Mizugi_ver.)) are distinct and different units, which have different unit IDs of `1001` and `1101`.

However, one magical girl unit can also have multiple switchable costumes. Each costume can (not sure whether it's "always" here) have its [corresponding quest and story](#scenariojsonadvscenario_7).

### Costume ID

Typically:

* `00` is the magical girl outfit.

* `01` is her un-transformed form, typically her school uniform or casual outfits.

* `50`, and `02`, `03`, ... etc are special ones, can be her seasonal outfits (winter wearing), sports suits, swimming suits, pajamas, or her special outfits in events or festivals, ...etc, in one word there are various types.

* `88` should be her appearance in PAPA's MagiRepo, however this costume is just still picture, not actually an animated Live2D model. Generally a distinct unit is rolled out with animated Live2D model (on April Fool's Day usually).

## Story/Quest ID

Generally speaking the game contents are organized in a hierarchy like this:

1. Firstly the story consists of multiple `chapters`, a `chapter` consists of `section(s)`, thus we have numerical 6-7-digits [Section ID](#section-id)s.

2. Then a `section` consists of one or multiple `quest battle(s)`, thus we have also purely numerical [Quest Battle ID](#quest-battle-id)s.

3. And then each `quest battle` has its corresponding part(s) of `story` played before/in the middle of/after the quest battle, thus the [Story ID](#story-id)s.

4. There are also [Quest Adventure ID](#quest-adventure-id)s, which register (1) which stories have already been read; (2) and whether the user has chosen to SKIP a story.

You may also refer to [/scenario/json/adv/](#scenariojsonadv).

### Section ID

Purely numerical. 6-7-digits, eg. `101101`. (rarely 7-digits, eg. `5192100`, `storyId` `5192100-30_LFy22`)

Note: referenced as `sectionId` internally.

#### Main Story

Take `101101` as an example, this `sectionId` encodes the following info:

1. the leading `10`: Main Story.

2. the following `11`: Chapter 1 of Arc 1. Internally referenced as 2-digits `genericId`.

3. the ending `01`: Section 1. Internally referenced as 2-digits `genericIndex`.

##### Prologue of Arc 1

`000001`-`000003`.

Note: these also act as the tutorial for beginners.

##### Arc 1, Chapter 1-10

`101101` (Chapter 1, Section 1) - `102005` (Chapter 10, Section 5)

##### Arc 2, Prologue and Chapter 1-12

`102101` ("Chapter 0" Prologue, Section 1) - `103306` (Chapter 12, Section 6)

#### Puella Historia

Internally their Section IDs continued right after Main Story Arc 2, although they (except [the prologue](#prologue-puella-historia-present-day-kamihama) and [the final chapter](#final-chapter-puella-historia-pillar-of-tomorrow)) were released as a series of `DAILYTOWER`-type events.

Note: an entrance button (which was not initially present) was added to the Main Story tab, positioned at the bottom-left corner of screen, roughly at the time of the release of [The Mirage of Alexandria Arc](https://wiki.puella-magi.net/Magia_Record_Story_Puella_Historia_The_Mirage_of_Alexandria_Arc).

After that, all Puella Historia *normal* (challenges are not included to be persistent) quests become **persistently accessible and playable** - unlike other normal events, after the date of end, the quests of normal events always became simply inaccessible, except for corresponding stories which were still added to the archive/gallery list.

##### Prologue: [Puella Historia Present-day Kamihama](https://wiki.puella-magi.net/Puella_Historia_Present-day_Kamihama)

`103401` - `103407`

Note: Present-day Kamihama stories does NOT have corresponding quests, they only have `NONE`-type dummy quests. They are STORY-only.

*Another note: were gradually opened, as the following stories released one by one.*

##### [Puella Historia The Battle Shamanesses of Kamihama](https://wiki.puella-magi.net/Puella_Historia_The_Ikusamiko_of_Kamihama_Arc)

`103501` - `103502`

`DAILYTOWER`-type event.

Note: beginning from this chapter, the corresponding Story IDs are **inconsistent** with the Section/Quest Battle IDs.

The Story IDs of this chapter begin at `518310-0`, NOT something like `103501-0`.

##### [Puella Historia The Mirage of Alexandria](https://wiki.puella-magi.net/Puella_Historia_The_Mirage_of_Alexandria_Arc)

`103601` - `103602`

`DAILYTOWER`-type event.

Note: the Story IDs of this chapter begin at `518610-0`, **inconsistent** with the Section/Quest Battle IDs.

##### [Puella Historia The Valkyrie of Vik](https://wiki.puella-magi.net/Puella_Historia_Valkyrie_of_Vik_Arc)

`103701` - `103702`

`DAILYTOWER`-type event.

Note: the Story IDs of this chapter begin at `519010-0`, **inconsistent** with the Section/Quest Battle IDs.

##### [Puella Historia The Rakshasi of Tibet](https://wiki.puella-magi.net/Puella_Historia_The_Rakshasi_of_Tibet)

`103801` - `103802`

`DAILYTOWER`-type event.

Note: the Story IDs of this chapter begin at `519110-0`, **inconsistent** with the Section/Quest Battle IDs.

##### [Puella Historia The Heiress of Yamatai](https://wiki.puella-magi.net/Puella_Historia_The_Heiress_of_Yamatai_Arc)

`103901` - `103902`

`DAILYTOWER`-type event.

Note: the Story IDs of this chapter begin at `519410-0`, **inconsistent** with the Section/Quest Battle IDs.

##### [Puella Historia The Lovers in the Pax Romana](https://wiki.puella-magi.net/Puella_Historia_The_Lovers_in_the_Pax_Romana_Arc)

`104001` - **`104003`**

Note: the Story IDs of this chapter begin at `519601-0`, **inconsistent** with the Section/Quest Battle IDs.

##### Final Chapter: [Puella Historia Pillar of Tomorrow](https://wiki.puella-magi.net/Puella_Historia_Pillar_of_Tomorrow)

**`PUELLA_RAID`-type event**, `104101` - `104102`

Note: the Story IDs of this chapter begin at `104101-1`, **now consistent** with the Section/Quest Battle IDs.

#### Another Story

##### Another Story Arc 1

There's no Chapter 1 in Another Story Arc 1.

`205201` (Chapter 2, Section 1) - `206002` (Chapter 10, Section 2)

##### Another Story Arc 2

`207101` (Chapter 1, Section 1) - `208104` (Chapter 11, Section 4)

#### Scene0

Scene0 stories have `sectionId`s starting with `9`. All Scene0 stories have no corresponding quest, or `NONE`-type dummy quest internally.

Scene0 battles does **NOT** have corresponding story, and their `sectionId`s start with `1042`.

### Quest Battle ID

Also purely numerical. Just [Section ID](#section-id) concatenated with the battle index number.

#### Normal Battle

For example: `1011011` is simply `101101` + `1`,  `sectionId` + battle index.

#### Challenge Battle

Each Main Story quest battle has two versions, "normal" or "challenge".

For challenge battles, `5` is inserted in the middle, thus the ID then looks like: `101101` + `5` + `1`, `sectionId` + `5` + battle index.

### Story ID

Internally the game identifies thousands of story JSON files with `storyId`.

A `storyId` looks like `101301-1_1EqbA`, in which: 

1. the leading `101301` part **might be** the 6-7-digits [Section ID](#section-id) - but **there are exceptions!** eg. storyId `101801-6_a7FVS` corresponds to `sectionId` 101851.

2. the following `-1` part is the splitted part index.

3. the final `_1EqbA` part is the 5-character alphanumerical `secret` value.

*Note: the `secret` value did not seem to exist in Main Story earlier than Arc 1 Chapter 3.*

*Another note: section `102005` seems to have multiple different `secret` values, therefore its entry in `userSectionList` does not have a `secret` field.*

### Quest Adventure ID

Referenced as `adventureId` internally.

`adventureId` looks very similar to [Story ID](#story-id) but it **MAY OR MAY NOT** contain the ending `secret` part.

--------

# Directory structure of `resource/`

## /scenario/

Scenario (story) related files

### /scenario/img/

Image files related to/used in stories.

### /scenario/json/

Scripts of stories in JSON format, including [special ones](#scenariojsongeneral) which "acts" on your game home page.

#### /scenario/json/adv/

Adv[enture].

Note: story scripts were (probably) once locally stored here but JP server at some point (maybe) removed the corresponding record entries from `asset_main.json`, therefore, beginning from that time, those files are no longer stored locally - or maybe they are never included in `asset_main.json` at all.

However, even if the story JSONs are no longer stored locally, the server still organizes the resource files in the way that: the leading number of Story ID indicates its classification, ranging from `0`-`7`, or `9` for scene0.

##### /scenario/json/adv/scenario_0/

Tutorial for beginners, [prologue of Arc 1](#prologue-of-arc-1).

##### /scenario/json/adv/scenario_1/

[Main Story](#main-story).

##### /scenario/json/adv/scenario_2/

Another story

##### /scenario/json/adv/scenario_3/

Mahou shoujo story

##### /scenario/json/adv/scenario_4/

Mirrors story, Battle Museum story (`REG_ACC`), Extermination event story (`EXTERMINATION`)

##### /scenario/json/adv/scenario_5/

Event story (but Extermination stories are actually placed in [/scenario/json/adv/scenario_4/](#scenariojsonadvscenario_4))

##### /scenario/json/adv/scenario_6/

Special story (`campaignStoryList` in `magica/api/page/StoryCollection`)

(and possibly other miscellaneous ones?)

##### /scenario/json/adv/scenario_7/

Costume story

##### /scenario/json/adv/scenario_9/

Scene0 story

#### /scenario/json/general/

* [Live2D ID](#live2d-id).json

Special script which "acts" on your game home page. It describes facial expressions, voice filenames (played if enabled/downloaded), and body motions of a magical girl when she stands in front you in the game home page.

For [Sawa Sudachi](https://magireco.fandom.com/wiki/Sawa_Sudachi) and [Sawa Sudachi (Valentine's ver.)](https://magireco.fandom.com/wiki/Sawa_Sudachi_(Valentine%27s_ver.)), this file also contains Japanese subtitles because she cannot speak human-understandable language :-)

(Note that there're "translation devices" (翻訳装置) which can be used like wearable costumes, and if you chose to switch to/wear on the "translation device", you will hear as if Sudachi was able to speak in Japanese directly so that there won't be subtitles in this situation, as Japanese is already considered human-understandable :-) Besides, the "translated device" contains an actually *different* set of lines than normal)

For the now defunct EN server or rayshift's [Magia Translate](https://github.com/rayshift/magiatranslate) project, this file contains English subtitles.

(CN was a different case that Bilibili implemented [their own mechanism](https://github.com/segfault-bilibili/magireco_cn_char_text/blob/master/lobby_vo_char_text.json) to display Simplified Chinese subtitles)

(TW did not seem to have Traditional Chinese subtitles here at all?)

#### /scenario/json/oneShot/

* [Live2D ID](#live2d-id).json

Might be the "initial" state of Live2D model when you see a magical girl in the **archive/gallery**.