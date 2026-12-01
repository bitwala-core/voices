# voices

This repository holds the natural voices of an e-book reader for iOS and Android. In this text, "the app" is that e-book reader. A natural voice is a speech model that runs on the phone. The app reads a book aloud with it. The app downloads each voice from a release of this repository.

The model files are assets of the releases. Git holds only the text files.

## The files of this repository

| File               | Content                                                                            |
| ------------------ | ---------------------------------------------------------------------------------- |
| `README.md`        | This text.                                                                         |
| `models.json`      | The manifest of the release `v1`. It gives the URL of each file of each pack.      |
| `ASSETS.md`        | Each asset of the release `v1`, with its pack, its bytes and its SHA-256.          |
| `LICENSE`          | The Apache License 2.0. It is the licence of the files of this repository.         |
| `licenses/kokoro/` | The licence files of each Kokoro pack: `LICENSE`, `LICENSE-Phonemis` and `NOTICE`. |
| `licenses/vieneu/` | The licence files of each VieNeu pack: `LICENSE` and `NOTICE`.                     |

## How the app reads a release

- The app reads `models.json` of a release. Each build of the app has the URL of `models.json` in its configuration.
- Each build of the app holds a list of packs. The list gives the bytes and the SHA-256 of each file.
- The app takes only the URLs from `models.json`. It offers only a pack of its list.
- The app downloads only the files of its platform.
- The app checks the bytes and the SHA-256 of each file. A file that fails the check stops the install. Then the app deletes the files of the pack.
- So a changed file needs a new version of its pack and a new build of the app.
- The app saves each file under its name in the pack, not under the name of the asset.

## The packs

The release `v1` holds version 3 of 4 packs. A pack holds the files of one engine, one language and one variant, with its voices.

| Pack                  | Name in the app | Model                                                       | Language         | Platforms       | Voices                   |
| --------------------- | --------------- | ----------------------------------------------------------- | ---------------- | --------------- | ------------------------ |
| `kokoro-en-us-coreml` | Kokoro          | Kokoro-82M for American English, Core ML fp16, CPU only     | English, `en-US` | iOS             | Heart, Bella and Michael |
| `kokoro-en-us-int8`   | Kokoro          | Kokoro-82M for American English, XNNPACK int8               | English, `en-US` | Android         | Heart, Bella and Michael |
| `vieneu-vi-fp16`      | VieNeu          | VieNeu-TTS v3 Turbo with MOSS-Audio-Tokenizer-Nano, LM fp16 | Vietnamese, `vi` | iOS and Android | 25 voices                |
| `vieneu-vi-int8`      | VieNeu Fast     | VieNeu-TTS v3 Turbo with MOSS-Audio-Tokenizer-Nano, LM int8 | Vietnamese, `vi` | iOS and Android | 25 voices                |

| Pack                  | Version | Format             | Bytes on iOS | Bytes on Android |
| --------------------- | ------- | ------------------ | ------------ | ---------------- |
| `kokoro-en-us-coreml` | 3       | `executorch-1.4.1` | 187,486,252  | -                |
| `kokoro-en-us-int8`   | 3       | `executorch-1.4.1` | -            | 194,411,515      |
| `vieneu-vi-fp16`      | 3       | `executorch-1.4.1` | 372,774,169  | 372,973,795      |
| `vieneu-vi-int8`      | 3       | `executorch-1.4.1` | 337,345,561  | 337,545,187      |

- The format `executorch-1.4.1` is the ExecuTorch runtime of react-native-executorch 0.11.1.
- A VieNeu pack has an entry for each platform. The 2 entries share each file except the codec.
- iOS takes the codec `moss_decoder_coreml_fp16.pte`. Android takes the codec `moss_decoder_cpu_fp16.pte`.

## The assets of a release

A release has no folders. Each asset name is unique in a release. So the name of an asset is `<pack id>.<version>.<file>`. For example, `kokoro-en-us-coreml.3.synthesizer.pte` is the file `synthesizer.pte` of version 3 of `kokoro-en-us-coreml`.

The URL of an asset is `https://github.com/bitwala-core/voices/releases/download/<tag>/<asset>`. `models.json` is an asset of the release too. `ASSETS.md` lists each asset of the release `v1`.

## The manifest

`models.json` has one entry for each pack and platform: 6 entries. An entry gives the id, the version and the platform of a pack. It also gives the name and the URL of each file. The app reads no other key.

```json
{
  "packs": [
    {
      "id": "kokoro-en-us-coreml",
      "version": 3,
      "platform": "ios",
      "files": [
        {
          "name": "synthesizer.pte",
          "url": "https://github.com/bitwala-core/voices/releases/download/v1/kokoro-en-us-coreml.3.synthesizer.pte"
        }
      ]
    }
  ]
}
```

## The licences

| Packs                                      | Licence            | Licence files of each pack              |
| ------------------------------------------ | ------------------ | --------------------------------------- |
| `kokoro-en-us-coreml`, `kokoro-en-us-int8` | Apache-2.0 AND MIT | `LICENSE`, `LICENSE-Phonemis`, `NOTICE` |
| `vieneu-vi-fp16`, `vieneu-vi-int8`         | Apache-2.0         | `LICENSE`, `NOTICE`                     |

- `LICENSE` is the text of the Apache License 2.0.
- `LICENSE-Phonemis` is the MIT licence of Phonemis.
- `NOTICE` gives the changes of the maintainers of this repository and the sources of the files.
- `licenses/kokoro/` and `licenses/vieneu/` of this repository hold the same files, byte for byte.

### The files of the Kokoro packs

| File                                        | Source                                                                                                               | Licence                         |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------- |
| `duration_predictor.pte`, `synthesizer.pte` | The model Kokoro-82M. The maintainers of this repository converted it to ExecuTorch.                                 | Apache-2.0                      |
| `af_heart.bin`, `am_michael.bin`            | The voices Heart and Michael of Kokoro-82M, from the ExecuTorch files of Software Mansion.                           | Apache-2.0                      |
| `af_bella.bin`                              | The voice Bella of Kokoro-82M. The maintainers of this repository converted it.                                      | Apache-2.0                      |
| `lexicon.json`                              | The English lexicon of Phonemis, from the dictionaries of misaki.                                                    | Apache-2.0                      |
| `phonemizer_en_us.pte`                      | The neural phonemizer of Phonemis.                                                                                   | MIT                             |
| `tags.json`                                 | A part-of-speech tagger that the maintainers of this repository made. `NOTICE` gives its sources and their licences. | Apache-2.0 AND MIT, as its pack |
| `LICENSE`, `LICENSE-Phonemis`, `NOTICE`     | The licence texts and the notice of the pack.                                                                        | -                               |

### The files of the VieNeu packs

| File                                                                | Source                                                                                                                                         | Licence    |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| `vieneu_lm.pte`                                                     | The language model of VieNeu-TTS v3 Turbo. The maintainers of this repository converted it to ExecuTorch, as fp16 or int8.                     | Apache-2.0 |
| `moss_decoder_coreml_fp16.pte`, `moss_decoder_cpu_fp16.pte`         | The decoder of the codec MOSS-Audio-Tokenizer-Nano. The maintainers of this repository converted it to ExecuTorch.                             | Apache-2.0 |
| `vieneu_config.json`, `vieneu_tokenizer.json`, `vieneu_voices.json` | The maintainers of this repository wrote them from the settings, the tokenizer and the 25 voices of VieNeu-TTS v3 Turbo.                       | Apache-2.0 |
| `sea_g2p.bin`                                                       | The phoneme dictionary of sea-g2p 0.10.0. The maintainers of this repository changed it. The file keeps only the Vietnamese and English parts. | Apache-2.0 |
| `LICENSE`, `NOTICE`                                                 | The licence text and the notice of the pack.                                                                                                   | -          |

## Credits

The packs use the work of these projects. The maintainers of this repository thank them.

The Kokoro packs:

- Kokoro-82M: https://huggingface.co/hexgrad/Kokoro-82M
- The ExecuTorch files of Kokoro-82M: https://huggingface.co/software-mansion/Kokoro-82M-ExecuTorch
- Phonemis: https://github.com/IgorSwat/Phonemis
- misaki, through the lexicon of Phonemis.
- spaCy 3.8.11: https://github.com/explosion/spaCy
- The English model en_core_web_sm 3.8.0 of spaCy: https://github.com/explosion/spacy-models/releases/tag/en_core_web_sm-3.8.0
- 16 books in the public domain. `NOTICE` of each Kokoro pack names them.

The VieNeu packs:

- VieNeu-TTS v3 Turbo: https://huggingface.co/pnnbao-ump/VieNeu-TTS-v3-Turbo
- VieNeu-TTS: https://github.com/pnnbao97/VieNeu-TTS
- MOSS-Audio-Tokenizer-Nano of the OpenMOSS Team: https://huggingface.co/OpenMOSS-Team/MOSS-Audio-Tokenizer-Nano
- sea-g2p 0.10.0: https://github.com/pnnbao97/sea-g2p

## The licence of this repository

The files of this repository have the licence Apache-2.0, in `LICENSE`. Each pack keeps its own licences, as the part "The licences" gives.

## Check a download

`shasum -a 256 <asset>` gives the SHA-256 of a downloaded asset. Compare it with `ASSETS.md`.
