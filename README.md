# Korean HateSpeech (comments) — Term Project data

`korean_hate_speech.csv`: 8,367 Korean entertainment-news comments with hate-speech labels.

| column | meaning |
|---|---|
| `text` | comment text |
| `label` | `hate` / `offensive` / `none` (prediction target) |
| `bias` | `gender` / `others` / `none` (social bias label; not used as input) |
| `contain_gender_bias` | `True` / `False` (not used as input) |

## Source and license
- Original dataset: Korean HateSpeech Dataset — https://github.com/kocohub/korean-hate-speech
- Paper: Moon, Cho, Lee (2020), "BEEP! Korean Corpus of Online News Comments for Toxic Speech Detection", SocialNLP @ ACL 2020.
- License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This file is redistributed under the same license.
- Changes: merged the original `labeled/train.tsv` (7,896) and `labeled/dev.tsv` (471) into one file and renamed `comments`→`text`, `hate`→`label`.

Warning: the texts contain offensive and hateful language.
