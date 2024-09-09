# DIFFSINGER LIEE : Immortal Idol 'Lilia' - Usage Guide

Thank you for taking a look at `LIEE : Immortal Idol 'Lilia'`'s usage guide!<br>
_A special thank you to tigermeat, who allowed me to adapt Tiger's usage guide for LIEE._

 ## ℹ️ Model Information  
 `LIEE : Immortal Idol 'Lilia'` was created in collaboration with PixPrucer to expand LIEE's language capabilities to include Polish. Through cross-language synthesis, their language capabilities can now support virtually any language.

Data was recorded in a studio-treated environment, and trained alongside the HiFiPLN MegaModel. `LIEE : Immortal Idol 'Lilia'` has specific data recorded in the following languages:
- English
- Japanese
- Tagalog
- Korean
- Spanish
- Chinese
- Tagalog
- Cebuano
- Latin

 | Credits |🎙️ |
| --- | --- |
| **Voice Provider** | julieraptor |
| **Configuration** | PixPrucer |
| **Character Design** | julieraptor |
| **Character Art** | julieraptor |

## 💻 Installation 
_**NOTE:** `LIEE : Immortal Idol 'Lilia'` may not always be compatible in future versions of OpenUTAU._
<br>**Minimum Tested Version of OpenUTAU:** OpenUTAU v0.1.501.0
<br>

#### 🦋 Method 1
1. Install the latest version of **OpenUTAU**: https://github.com/stakira/OpenUtau/releases/tag/build%2F0.1.327
2. At the top menu, ensure the beta version of OpenUTAU is enabled. Go to **Tools > Preferences > Advanced > Beta ON**.
3. Drag-and-drop `LIEE Immortal Idol 'Lilia'.zip` into the OpenUTAU editor.
4. Follow the prompts to finish installing.
5. Be sure to change the phonemizer as needed.

#### 🦋 Method 2
1. Install the latest version of **OpenUTAU**: https://github.com/stakira/OpenUtau/releases/tag/build%2F0.1.327
2. At the top menu, ensure the beta version of OpenUTAU is enabled.
Go to **Tools > Preferences > Advanced > Beta ON**.
3. Extract `LIEE Immortal Idol 'Lilia'.zip` to the Singers folder of OpenUTAU.
4. Navigate to **Tools > Singers > Gear button > Refresh**. 
5. `LIEE Immortal Idol 'Lilia'` should now appear in your list of singers.

#### 🦋 Method 3
1. Install the latest version of **OpenUTAU**: https://github.com/stakira/OpenUtau/releases/tag/build%2F0.1.327
2. At the top menu, ensure the beta version of OpenUTAU is enabled. Go to **Tools > Preferences > Advanced > Beta ON**.
3. Navigate to **Tools > Install Singer**.
4. Navigate to where you saved `LIEE Immortal Idol 'Lilia'.zip`. 
5. Follow the prompts to finish installing.
6. Be sure to change the phonemizer as needed.

## 🎵 Usage in OpenUTAU  
### Using Phonetic Hints
Through cross-language synthesis, `LIEE : Immortal Idol 'Lilia'`'s language capabilities can now support virtually any language through using phonetic hints. 

Phonetic hints are words and sounds broken down into phonemes in OpenUTAU. Phonemes, which are distinct sounds, are represented by letters in **PixPrucer LIEE Adapted Phonemes**. 

| Word | Phonetic Hint | 
| ---  | --- |
| hello | [hh eh ll ow] |
| LIEE | [ll iy eh] |
| immortal | [ih m ao r0 t0 ax ll]|
| idol | [ay d0 ah ll] |
 
### Supported OpenUTAU Phonemizers
Here are the languages supported by phonemizers, which make it easier to input lyrics by using words.

| Language | Phonemizer | Special Thanks | Sample Lyrics|
| ---  | --- | --- | --- |
| Chinese | `DIFFS ZH` | Cadlaxa (Base), Melody | 讓我的歌聲可以連結每個世界的人響遍天涯海角 |
| English | `DIFFS EN`| PixPrucer | I want to connect all the ends of the earth, just with this voice of mine |
| French | `DIFFS FR`| Mim/UFR | Je veux connecter les coeurs du monde entier Au seul son de ma voix |
| Japanese | `DIFFS/DIFFS JA` | PixPrucer | はるかかなたつながり結びたい この声から |
| Korean | `DIFFS KO (EX3)`| Cadlaxa (Base), naff_san | 온 세상의 끝을 잇고 싶어 하나가 되어 나의 목소리로 |
| Spanish | `DIFFS ES` | Cadlaxa (Base) | Quiero conectar a todo el mundo de norte a sur solo con mi voz |
| Polish | `DIFFS PL` | PixPrucer |
| Vietnamese | `DIFFS VI` | Jani Tran | Để kết nối cả thế giới, kết nối trái đất này, bằng giọng hát này của tôi |

### Work-in-Progress Support:

Some may have a work-in-progress `dsdict.yaml` that is inaccurate, so there may need to be more manual editing.

| Language | Intended Phonemizer | Special Thanks | Sample Lyrics|
| ---  | --- | --- | --- |
| Tagalog | `DIFFS TL` | - | Gusto kong makita ang mundo ay magkakasama kung boses ko lamang |
| German | `DIFFS DE` | - | - |
| Portuguese | `DIFFS PT`| MintyAlieny/padrauwn | Quero ligar todos os cantos da terra só com esta minha voz |
| Russian | `DIFFS RU`| - | - |
| Thai | `-` | - | - |
| More TBA | `-`| - | - |


### 🗣️ Voice Parameters
`LIEE : Immortal Idol 'Lilia'`'s intended voice tone can be achieved by adjusting the following parameters. This is not a requirement to use.

- `TENC` (Tension Curve): 10 ~ 20
- `GENC` (Gender Curve): 5 ~ 15

Additional character voices can be achieved with the following parameters.
If publishing a cover with these character voices, please publish them as `Diffsinger Yumelia : Immortal Idol` and `Diffsinger BERRY : Immortal Idol`.

💙 **Yumelia (Jagi)**: _A softer, breathier voice._
- `TENC` (Tension Curve): -20
- `GENC` (Gender Curve): -25 ~ -35

💗 **BERRY**: _A cute, high-pitched and soft voice._
- `TENC` (Tension Curve): -50
- `GENC` (Gender Curve): -45 ~ -60

## 🔧 Troubleshooting

### I can't make LIEE sing in a certain language.
Ensure that you have the correct Diffsinger phonemizer installed. 

| Language | Download | 
| ---  | --- |
| French | [millefeuille_phonemizer-dll_dsdict.rar](https://github.com/imsupposedto/Millefeuille-DiffSinger-French/tree/main) |
| Vietnamese | [link here] |
| Polish | [link here]
|Tagalog | [link here]

## ❓ I want to post my work I created with LIEE : Immortal Idol 'Lilia'.
When posting your work, please tag it with `#LIEEREY`!

Please mention that `LIEE : Immortal Idol 'Lilia'` belongs to julieraptor.

Here are my social medias you can mention to notify me that you posted your cover.
- **Twitter:** [@ChulieChu](https://www.twitter.com/chuliechu)
- **Youtube:** [@chulie_chu](https://www.youtube.com/@chulie_chu)
- **Tiktok:** [@ChulieChu](https://www.tiktok.com/@chuliechu)
- **Tumblr:** [@julieraptor](https://julieraptor.tumblr.com/)

You can also post your work in the official [**Show and Tell**](https://github.com/julieraptor/DIFFSINGER-LIEE-Immortal-Idol/discussions/categories/show-and-tell) page!

## ❗ I need to report an issue.
For any issues, please create an issue in the [**Issues**](https://github.com/julieraptor/DIFFSINGER-LIEE-Immortal-Idol/issues) page and I will do my best to assist you!
