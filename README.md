# voices

This repository holds the natural voices of an e-book reader for iOS and Android. In this text, "the app" is that e-book reader. A natural voice is a speech model that runs on the phone. The app reads a book aloud with it. The app downloads each voice from a release of this repository.

The model files are assets of the releases. Git holds only the text files.

## The files of this repository

| File                 | Content                                                                       |
| -------------------- | ----------------------------------------------------------------------------- |
| `README.md`          | This text.                                                                    |
| `ASSETS.md`          | Each asset of each release, with its pack, its bytes and its SHA-256.         |
| `models.json`        | The manifest of the release `v1`. It gives the URL of each file of each pack. |
| `v2/models.json`     | The manifest of the release `v2`. It gives the URL of each file of each pack. |
| `LICENSE`            | The Apache License 2.0. It is the licence of the files of this repository.    |
| `licenses/<folder>/` | The licence files of some packs. The part "The licences" gives each folder.   |

## The releases

| Release | Packs | Entries | Assets | Bytes         | Manifest         |
| ------- | ----- | ------- | ------ | ------------- | ---------------- |
| `v1`    | 4     | 6       | 41     | 1,139,340,809 | `models.json`    |
| `v2`    | 15    | 24      | 111    | 1,916,805,624 | `v2/models.json` |

- Each release holds its own copy of each file of its packs, and its own `models.json`. So no URL of a release points into another release.
- A release stays as it is. Each build of the app reads the manifest of one release, so each build keeps its voices.
- `v1` holds version 3 of 4 packs.
- `v2` holds version 1 of 13 Kokoro packs and version 3 of 2 VieNeu packs.
- More than one release holds `vieneu-vi-fp16` and `vieneu-vi-int8`. Each release has its own copy of their files.

## How the app reads a release

- The app reads `models.json` of a release. Each build of the app has the URL of `models.json` in its configuration.
- Each build of the app holds a list of packs. The list gives the bytes and the SHA-256 of each file.
- The app takes only the URLs from `models.json`. It offers only a pack of its list.
- The app downloads only the files of its platform.
- The app checks the bytes and the SHA-256 of each file. A file that fails the check stops the install. Then the app deletes the files of the pack.
- So a changed file needs a new version of its pack and a new build of the app.
- The app saves each file under its name in the pack, not under the name of the asset.
- A Kokoro language pack holds no model file. It reads with the model pack of its platform.
- A download of a language pack also takes that model pack, when the phone does not have it yet.

## The packs

A pack holds the files of one engine, one language and one variant, with its voices. The format `executorch-1.4.1` is the ExecuTorch runtime of react-native-executorch 0.11.1.

Kokoro has 3 kinds of packs:

- A full pack holds the model files, the front end and the voices. Each VieNeu pack is a full pack.
- A model pack holds the 2 model files of Kokoro-82M for one platform. Its language is `mul`. It holds no voice.
- A language pack holds the front end and the voices of one language, for both platforms. It holds no model file. It reads with the model pack of its platform.

A pack for both platforms has an entry for each platform:

- Each entry lists only the files of its platform.
- The 2 entries of a language pack have the same files.
- The 2 entries of a VieNeu pack share each file except the codec. iOS takes `moss_decoder_coreml_fp16.pte`. Android takes `moss_decoder_cpu_fp16.pte`.

### The packs of the release `v1`

| Pack                  | Kind      | Name                                                        | Language                  | Platforms       | Model pack | Voices                               |
| --------------------- | --------- | ----------------------------------------------------------- | ------------------------- | --------------- | ---------- | ------------------------------------ |
| `kokoro-en-us-coreml` | full pack | Kokoro-82M for American English, Core ML fp16, CPU only     | American English, `en-US` | iOS             | -          | `af_heart`, `af_bella`, `am_michael` |
| `kokoro-en-us-int8`   | full pack | Kokoro-82M for American English, XNNPACK int8               | American English, `en-US` | Android         | -          | `af_heart`, `af_bella`, `am_michael` |
| `vieneu-vi-fp16`      | full pack | VieNeu-TTS v3 Turbo with MOSS-Audio-Tokenizer-Nano, LM fp16 | Vietnamese, `vi`          | iOS and Android | -          | 25 voices                            |
| `vieneu-vi-int8`      | full pack | VieNeu-TTS v3 Turbo with MOSS-Audio-Tokenizer-Nano, LM int8 | Vietnamese, `vi`          | iOS and Android | -          | 25 voices                            |

| Pack                  | Version | Format             | Bytes on iOS | Bytes on Android |
| --------------------- | ------- | ------------------ | ------------ | ---------------- |
| `kokoro-en-us-coreml` | 3       | `executorch-1.4.1` | 187,486,252  | -                |
| `kokoro-en-us-int8`   | 3       | `executorch-1.4.1` | -            | 194,411,515      |
| `vieneu-vi-fp16`      | 3       | `executorch-1.4.1` | 372,774,169  | 372,973,795      |
| `vieneu-vi-int8`      | 3       | `executorch-1.4.1` | 337,345,561  | 337,545,187      |

| Pack                  | Licence            | Licence files      | Credits                                                             |
| --------------------- | ------------------ | ------------------ | ------------------------------------------------------------------- |
| `kokoro-en-us-coreml` | Apache-2.0 AND MIT | `licenses/kokoro/` | Kokoro-82M, Software Mansion, Phonemis, misaki, spaCy, 16 books     |
| `kokoro-en-us-int8`   | Apache-2.0 AND MIT | `licenses/kokoro/` | Kokoro-82M, Software Mansion, Phonemis, misaki, spaCy, 16 books     |
| `vieneu-vi-fp16`      | Apache-2.0         | `licenses/vieneu/` | VieNeu-TTS v3 Turbo, VieNeu-TTS, MOSS-Audio-Tokenizer-Nano, sea-g2p |
| `vieneu-vi-int8`      | Apache-2.0         | `licenses/vieneu/` | VieNeu-TTS v3 Turbo, VieNeu-TTS, MOSS-Audio-Tokenizer-Nano, sea-g2p |

### The packs of the release `v2`

| Pack                  | Kind          | Name                                                                       | Language                      | Platforms       | Model pack                                                   | Voices                                                                         |
| --------------------- | ------------- | -------------------------------------------------------------------------- | ----------------------------- | --------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `kokoro-en-us`        | language pack | Kokoro-82M voices and front end for American English                       | American English, `en-US`     | iOS and Android | `kokoro-model-coreml` on iOS, `kokoro-model-int8` on Android | `af_heart`, `af_bella`, `am_michael`                                           |
| `kokoro-en-gb`        | language pack | Kokoro-82M voices and front end for British English                        | British English, `en-GB`      | iOS and Android | `kokoro-model-coreml` on iOS, `kokoro-model-int8` on Android | `bf_emma`, `bm_daniel`                                                         |
| `kokoro-es`           | language pack | Kokoro-82M voices and front end for Spanish                                | Spanish, `es`                 | iOS and Android | `kokoro-model-coreml` on iOS, `kokoro-model-int8` on Android | `ef_dora`, `em_alex`                                                           |
| `kokoro-fr`           | language pack | Kokoro-82M voice and front end for French                                  | French, `fr`                  | iOS and Android | `kokoro-model-coreml` on iOS, `kokoro-model-int8` on Android | `ff_siwis`                                                                     |
| `kokoro-it`           | language pack | Kokoro-82M voices and front end for Italian                                | Italian, `it`                 | iOS and Android | `kokoro-model-coreml` on iOS, `kokoro-model-int8` on Android | `if_sara`, `im_nicola`                                                         |
| `kokoro-pt-br`        | language pack | Kokoro-82M voices and front end for Brazilian Portuguese                   | Brazilian Portuguese, `pt-BR` | iOS and Android | `kokoro-model-coreml` on iOS, `kokoro-model-int8` on Android | `pf_dora`, `pm_santa`                                                          |
| `kokoro-zh`           | language pack | Kokoro-82M voices and front end for Chinese                                | Chinese, `zh`                 | iOS and Android | `kokoro-model-coreml` on iOS, `kokoro-model-int8` on Android | `zf_xiaobei`, `zf_xiaoyi`, `zm_yunjian`, `zm_yunxi`, `zm_yunxia`, `zm_yunyang` |
| `kokoro-de-coreml`    | full pack     | Kokoro-82M, the German fine-tune, Core ML fp16, CPU only                   | German, `de`                  | iOS             | -                                                            | `df_anna`                                                                      |
| `kokoro-de-int8`      | full pack     | Kokoro-82M, the German fine-tune, XNNPACK int8                             | German, `de`                  | Android         | -                                                            | `df_anna`                                                                      |
| `kokoro-pl-coreml`    | full pack     | Kokoro-82M, the Polish fine-tune, Core ML fp16, CPU only                   | Polish, `pl`                  | iOS             | -                                                            | `pm_mateusz`                                                                   |
| `kokoro-pl-int8`      | full pack     | Kokoro-82M, the Polish fine-tune, XNNPACK int8                             | Polish, `pl`                  | Android         | -                                                            | `pm_mateusz`                                                                   |
| `kokoro-model-coreml` | model pack    | Kokoro-82M, the shared model of the language packs, Core ML fp16, CPU only | each language pack, `mul`     | iOS             | -                                                            | -                                                                              |
| `kokoro-model-int8`   | model pack    | Kokoro-82M, the shared model of the language packs, XNNPACK int8           | each language pack, `mul`     | Android         | -                                                            | -                                                                              |
| `vieneu-vi-fp16`      | full pack     | VieNeu-TTS v3 Turbo with MOSS-Audio-Tokenizer-Nano, LM fp16                | Vietnamese, `vi`              | iOS and Android | -                                                            | 25 voices                                                                      |
| `vieneu-vi-int8`      | full pack     | VieNeu-TTS v3 Turbo with MOSS-Audio-Tokenizer-Nano, LM int8                | Vietnamese, `vi`              | iOS and Android | -                                                            | 25 voices                                                                      |

| Pack                  | Version | Format             | Bytes on iOS | Bytes on Android |
| --------------------- | ------- | ------------------ | ------------ | ---------------- |
| `kokoro-en-us`        | 1       | `executorch-1.4.1` | 15,726,084   | 15,726,084       |
| `kokoro-en-gb`        | 1       | `executorch-1.4.1` | 15,613,769   | 15,613,769       |
| `kokoro-es`           | 1       | `executorch-1.4.1` | 8,186,342    | 8,186,342        |
| `kokoro-fr`           | 1       | `executorch-1.4.1` | 7,664,730    | 7,664,730        |
| `kokoro-it`           | 1       | `executorch-1.4.1` | 8,186,651    | 8,186,651        |
| `kokoro-pt-br`        | 1       | `executorch-1.4.1` | 8,186,189    | 8,186,189        |
| `kokoro-zh`           | 1       | `executorch-1.4.1` | 13,772,826   | 13,772,826       |
| `kokoro-de-coreml`    | 1       | `executorch-1.4.1` | 179,416,479  | -                |
| `kokoro-de-int8`      | 1       | `executorch-1.4.1` | -            | 186,350,185      |
| `kokoro-pl-coreml`    | 1       | `executorch-1.4.1` | 179,416,512  | -                |
| `kokoro-pl-int8`      | 1       | `executorch-1.4.1` | -            | 186,350,218      |
| `kokoro-model-coreml` | 1       | `executorch-1.4.1` | 171,772,544  | -                |
| `kokoro-model-int8`   | 1       | `executorch-1.4.1` | -            | 178,697,807      |
| `vieneu-vi-fp16`      | 3       | `executorch-1.4.1` | 372,774,169  | 372,973,795      |
| `vieneu-vi-int8`      | 3       | `executorch-1.4.1` | 337,345,561  | 337,545,187      |

| Pack                  | Licence            | Licence files            | Credits                                                             |
| --------------------- | ------------------ | ------------------------ | ------------------------------------------------------------------- |
| `kokoro-en-us`        | Apache-2.0 AND MIT | `licenses/kokoro-en-us/` | Kokoro-82M, Software Mansion, Phonemis, misaki, spaCy, 16 books     |
| `kokoro-en-gb`        | Apache-2.0 AND MIT | `licenses/kokoro-en-gb/` | Kokoro-82M, Software Mansion, Phonemis, misaki, spaCy, 16 books     |
| `kokoro-es`           | Apache-2.0 AND MIT | `licenses/kokoro-es/`    | Kokoro-82M, Software Mansion, Phonemis                              |
| `kokoro-fr`           | Apache-2.0 AND MIT | `licenses/kokoro-fr/`    | Kokoro-82M, Software Mansion, Phonemis                              |
| `kokoro-it`           | Apache-2.0 AND MIT | `licenses/kokoro-it/`    | Kokoro-82M, Software Mansion, Phonemis                              |
| `kokoro-pt-br`        | Apache-2.0 AND MIT | `licenses/kokoro-pt-br/` | Kokoro-82M, Software Mansion, Phonemis                              |
| `kokoro-zh`           | Apache-2.0 AND MIT | `licenses/kokoro-zh/`    | Kokoro-82M, Software Mansion, Phonemis, misaki, jieba, pypinyin     |
| `kokoro-de-coreml`    | Apache-2.0 AND MIT | `licenses/kokoro-de/`    | Kokoro-82M, Software Mansion, Phonemis, the German fine-tune        |
| `kokoro-de-int8`      | Apache-2.0 AND MIT | `licenses/kokoro-de/`    | Kokoro-82M, Software Mansion, Phonemis, the German fine-tune        |
| `kokoro-pl-coreml`    | Apache-2.0 AND MIT | `licenses/kokoro-pl/`    | Kokoro-82M, Software Mansion, Phonemis, the Polish fine-tune        |
| `kokoro-pl-int8`      | Apache-2.0 AND MIT | `licenses/kokoro-pl/`    | Kokoro-82M, Software Mansion, Phonemis, the Polish fine-tune        |
| `kokoro-model-coreml` | Apache-2.0         | `licenses/kokoro-model/` | Kokoro-82M                                                          |
| `kokoro-model-int8`   | Apache-2.0         | `licenses/kokoro-model/` | Kokoro-82M                                                          |
| `vieneu-vi-fp16`      | Apache-2.0         | `licenses/vieneu/`       | VieNeu-TTS v3 Turbo, VieNeu-TTS, MOSS-Audio-Tokenizer-Nano, sea-g2p |
| `vieneu-vi-int8`      | Apache-2.0         | `licenses/vieneu/`       | VieNeu-TTS v3 Turbo, VieNeu-TTS, MOSS-Audio-Tokenizer-Nano, sea-g2p |

## The assets of a release

A release has no folders. Each asset name is unique in a release. So the name of an asset is `<pack id>.<version>.<file>`. For example, `kokoro-en-us.1.lexicon.json` is the file `lexicon.json` of version 1 of `kokoro-en-us`.

The URL of an asset is `https://github.com/bitwala-core/voices/releases/download/<tag>/<asset>`. `models.json` is an asset of each release too. `ASSETS.md` lists each asset of each release.

## The manifest

Each `models.json` has one entry for each pack and platform. `v1` has 6 entries and `v2` has 24 entries. An entry gives the id, the version and the platform of a pack. It also gives the name and the URL of each file. The app reads no other key.

This example is the first entry of `v2`, with only its first file:

```json
{
  "packs": [
    {
      "id": "kokoro-en-us",
      "version": 1,
      "platform": "android",
      "files": [
        {
          "name": "lexicon.json",
          "url": "https://github.com/bitwala-core/voices/releases/download/v2/kokoro-en-us.1.lexicon.json"
        }
      ]
    }
  ]
}
```

The list of the app names the model pack of each language pack. `models.json` does not name it.

## The licences

| Folder                   | Packs                                      | Releases   | Licence            | Files                                                                        |
| ------------------------ | ------------------------------------------ | ---------- | ------------------ | ---------------------------------------------------------------------------- |
| `licenses/kokoro/`       | `kokoro-en-us-coreml`, `kokoro-en-us-int8` | `v1`       | Apache-2.0 AND MIT | `LICENSE`, `LICENSE-Phonemis`, `NOTICE`                                      |
| `licenses/vieneu/`       | `vieneu-vi-fp16`, `vieneu-vi-int8`         | `v1`, `v2` | Apache-2.0         | `LICENSE`, `NOTICE`                                                          |
| `licenses/kokoro-en-us/` | `kokoro-en-us`                             | `v2`       | Apache-2.0 AND MIT | `LICENSE`, `LICENSE-Phonemis`, `NOTICE`                                      |
| `licenses/kokoro-en-gb/` | `kokoro-en-gb`                             | `v2`       | Apache-2.0 AND MIT | `LICENSE`, `LICENSE-Phonemis`, `NOTICE`                                      |
| `licenses/kokoro-es/`    | `kokoro-es`                                | `v2`       | Apache-2.0 AND MIT | `LICENSE`, `LICENSE-Phonemis`, `NOTICE`                                      |
| `licenses/kokoro-fr/`    | `kokoro-fr`                                | `v2`       | Apache-2.0 AND MIT | `LICENSE`, `LICENSE-Phonemis`, `NOTICE`                                      |
| `licenses/kokoro-it/`    | `kokoro-it`                                | `v2`       | Apache-2.0 AND MIT | `LICENSE`, `LICENSE-Phonemis`, `NOTICE`                                      |
| `licenses/kokoro-pt-br/` | `kokoro-pt-br`                             | `v2`       | Apache-2.0 AND MIT | `LICENSE`, `LICENSE-Phonemis`, `NOTICE`                                      |
| `licenses/kokoro-zh/`    | `kokoro-zh`                                | `v2`       | Apache-2.0 AND MIT | `LICENSE`, `LICENSE-Phonemis`, `LICENSE-jieba`, `LICENSE-pypinyin`, `NOTICE` |
| `licenses/kokoro-de/`    | `kokoro-de-coreml`, `kokoro-de-int8`       | `v2`       | Apache-2.0 AND MIT | `LICENSE`, `LICENSE-Phonemis`, `NOTICE`                                      |
| `licenses/kokoro-pl/`    | `kokoro-pl-coreml`, `kokoro-pl-int8`       | `v2`       | Apache-2.0 AND MIT | `LICENSE`, `LICENSE-Phonemis`, `NOTICE`                                      |
| `licenses/kokoro-model/` | `kokoro-model-coreml`, `kokoro-model-int8` | `v2`       | Apache-2.0         | `LICENSE`, `NOTICE`                                                          |

- Each folder holds the licence files of its packs, byte for byte. Each pack of a folder holds the same licence files.
- `LICENSE` is the text of the Apache License 2.0.
- `LICENSE-Phonemis` is the MIT licence of Phonemis.
- `LICENSE-jieba` is the MIT licence of jieba. `LICENSE-pypinyin` is the MIT licence of pypinyin.
- `NOTICE` gives the changes of the maintainers of this repository. The `NOTICE` of a Kokoro pack also gives the licence of each file.
- The licence files of a language pack cover only its own files. Its model pack has its own `NOTICE`.

## Credits

The packs use the work of these projects. The maintainers of this repository thank them. The `NOTICE` of a Kokoro pack gives the source and the licence of each of its files.

The Kokoro packs:

- Kokoro-82M, in the Hugging Face repository `hexgrad/Kokoro-82M`: https://huggingface.co/hexgrad/Kokoro-82M
  - The model files of the model packs and of the English packs of `v1`.
  - The German and Polish models are fine-tunes of Kokoro-82M.
  - Each voice of the Kokoro packs, except `pm_mateusz.bin`. `df_anna.bin` is the voice `af_heart`.
  - Licence: Apache-2.0, in `LICENSE`.
- The ExecuTorch files of Kokoro-82M, by Software Mansion: https://huggingface.co/software-mansion/Kokoro-82M-ExecuTorch
  - The phonemizers, the lexicons and the word segmenter of Phonemis, and the voices, except `af_bella.bin`.
  - The PyTorch weights of the German and Polish fine-tunes.
  - The Chinese files come from its tag `v0.11.0`. Its other files come from its tag `v0.10.0`.
  - Licence: Software Mansion states Apache-2.0 for that repository.
- Phonemis, by IgorSwat: https://github.com/software-mansion-labs/Phonemis
  - The neural phonemizers, the English lexicons, and the lexicon and the word segmenter of `kokoro-zh`.
  - The method of `create_tagger.py`. The maintainers of this repository made `tags.json` with it.
  - Licence: the code of Phonemis is MIT, in `LICENSE-Phonemis`.
  - In the packs of `v2`, each phonemizer is Apache-2.0, in `LICENSE`.
  - The `NOTICE` of the packs of `v1` gives MIT for `phonemizer_en_us.pte`, in `LICENSE-Phonemis`.
- misaki, by hexgrad: the gold and silver pronunciation dictionaries.
  - Phonemis made the English lexicons from them.
  - The lexicon of `kokoro-zh` holds the phonemes of misaki.
  - Licence: Apache-2.0, in `LICENSE`.
- jieba, by Sun Junyi: https://github.com/fxsjy/jieba
  - `segmenter.json` of `kokoro-zh` holds the default dictionary and the HMM probabilities of jieba.
  - Licence: MIT, in `LICENSE-jieba`.
- pypinyin, by mozillazg and 闲耘.
  - `lexicon.json` of `kokoro-zh` holds the phonemes of misaki for each Han character and phrase of the dictionaries of pypinyin.
  - Licence: MIT, in `LICENSE-pypinyin`.
- The German fine-tune of Kokoro-82M: `finetunes/kokoro_german_converted.pth` of `software-mansion/Kokoro-82M-ExecuTorch`, at the tag `v0.10.0`.
  - The maintainers of this repository exported the model files of `kokoro-de-coreml` and `kokoro-de-int8` from it.
  - The card of the repository names no author of the fine-tune.
  - Licence: Software Mansion states Apache-2.0 for that repository.
- The Polish fine-tune of Kokoro-82M: `finetunes/kokoro_polish_converted.pth` of `software-mansion/Kokoro-82M-ExecuTorch`, at the tag `v0.10.0`.
  - The maintainers of this repository exported the model files of `kokoro-pl-coreml` and `kokoro-pl-int8` from it.
  - `pm_mateusz.bin` is the voice of the Polish fine-tune.
  - The card of the repository names no author of the fine-tune or of the voice.
  - Licence: Software Mansion states Apache-2.0 for that repository.
- spaCy 3.8.11 of Explosion: https://github.com/explosion/spaCy
  - Its English model `en_core_web_sm` 3.8.0 gave the tags of `tags.json`: https://github.com/explosion/spacy-models/releases/tag/en_core_web_sm-3.8.0
  - Licence: MIT.
- 16 books in the public domain. Their text gave `tags.json`. Each author died before 1950:
  - Pride and Prejudice by Jane Austen
  - Moby-Dick by Herman Melville
  - Great Expectations by Charles Dickens
  - The Adventures of Sherlock Holmes by Arthur Conan Doyle
  - Dracula by Bram Stoker
  - The Picture of Dorian Gray by Oscar Wilde
  - The Age of Innocence by Edith Wharton
  - The Call of the Wild by Jack London
  - The Time Machine by H. G. Wells
  - Walden by Henry David Thoreau
  - On the Origin of Species by Charles Darwin
  - The Great Gatsby by F. Scott Fitzgerald
  - Anne of Green Gables by L. M. Montgomery
  - The Secret Garden by Frances Hodgson Burnett
  - The Adventures of Tom Sawyer by Mark Twain
  - The Wonderful Wizard of Oz by L. Frank Baum

The VieNeu packs:

- VieNeu-TTS v3 Turbo: https://huggingface.co/pnnbao-ump/VieNeu-TTS-v3-Turbo
- VieNeu-TTS: https://github.com/pnnbao97/VieNeu-TTS
- MOSS-Audio-Tokenizer-Nano of the OpenMOSS Team: https://huggingface.co/OpenMOSS-Team/MOSS-Audio-Tokenizer-Nano
- sea-g2p 0.10.0: https://github.com/pnnbao97/sea-g2p

The VieNeu packs have the licence Apache-2.0, in `LICENSE`.

The work of the maintainers of this repository:

- They converted the model files of Kokoro-82M and of the VieNeu packs.
- They exported the model files of the German and Polish fine-tunes.
- They converted `af_bella.bin` from `voices/af_bella.pt` of Kokoro-82M.
- They made `tags.json`, a part-of-speech tagger. It holds the probabilities of the tags and of the 10000 most frequent words, and no sentence of a book.
- In the packs of `v2`, `tags.json` is Apache-2.0, in `LICENSE`. In the packs of `v1`, it has the licence of its pack.
- They wrote `lexicon.json` of `kokoro-es`, `kokoro-fr` and `kokoro-it`. Licence: Apache-2.0, in `LICENSE`.
- They changed `sea_g2p.bin` of sea-g2p 0.10.0. It keeps only the Vietnamese and English parts.

## The licence of this repository

The files of this repository have the licence Apache-2.0, in `LICENSE`. Each pack keeps its own licences, as the part "The licences" gives.

## Check a download

`shasum -a 256 <asset>` gives the SHA-256 of a downloaded asset. Compare it with `ASSETS.md`.
