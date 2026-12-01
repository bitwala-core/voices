# The assets of the release v1

This file lists each asset of the release `v1` of `bitwala-core/voices`. The release holds version 3 of 4 packs and the manifest `models.json`.

- The URL of an asset is `https://github.com/bitwala-core/voices/releases/download/v1/<asset>`.
- The name of an asset is `<pack id>.<version>.<file>`. The app saves the file under the name `<file>`, in the folder of its pack.
- The release has 41 assets with 1,139,340,809 bytes in all.
- GitHub accepts only an asset under 2 GiB, 2,147,483,648 bytes. The largest asset has 299,033,600 bytes.
- `shasum -a 256 <asset>` gives the SHA-256 of a downloaded asset.

## The sums

| Pack                       | Version | Assets | Bytes      |
| -------------------------- | ------- | ------ | ---------- |
| `kokoro-en-us-coreml`      | 3       | 11     | 187486252  |
| `kokoro-en-us-int8`        | 3       | 11     | 194411515  |
| `vieneu-vi-fp16`           | 3       | 9      | 396430873  |
| `vieneu-vi-int8`           | 3       | 9      | 361002265  |
| The manifest `models.json` | -       | 1      | 9904       |
| All                        | -       | 41     | 1139340809 |

## The assets

The column Platforms gives the entries of the manifest that list the asset.

| Asset                                           | Pack                  | Platforms       | Bytes     | SHA-256                                                            |
| ----------------------------------------------- | --------------------- | --------------- | --------- | ------------------------------------------------------------------ |
| `kokoro-en-us-coreml.3.duration_predictor.pte`  | `kokoro-en-us-coreml` | iOS             | 32501419  | `c6ff4b7436bb0a804e7d03fc1486fe7881b7409f811278ba512e9bd1df7342f4` |
| `kokoro-en-us-coreml.3.synthesizer.pte`         | `kokoro-en-us-coreml` | iOS             | 139259326 | `27f842cd7a41c35f174bdfe44152cdb5543c94d9f398879964df1d204186f21b` |
| `kokoro-en-us-coreml.3.lexicon.json`            | `kokoro-en-us-coreml` | iOS             | 6254348   | `b29e9c13190cf211979e8d9c38258cc1cb8e701e5ca1102a0c1f00acd4f55f8e` |
| `kokoro-en-us-coreml.3.phonemizer_en_us.pte`    | `kokoro-en-us-coreml` | iOS             | 7128528   | `3b066bc3188d2541b8f991005bfef0936e3b4fc2d27755bf788712e35dc951d1` |
| `kokoro-en-us-coreml.3.af_heart.bin`            | `kokoro-en-us-coreml` | iOS             | 522240    | `d583ccff3cdca2f7fae535cb998ac07e9fcb90f09737b9a41fa2734ec44a8f0b` |
| `kokoro-en-us-coreml.3.af_bella.bin`            | `kokoro-en-us-coreml` | iOS             | 522240    | `f69d836209b78eb8c66e75e3cda491e26ea838a3674257e9d4e5703cbaf55c8b` |
| `kokoro-en-us-coreml.3.am_michael.bin`          | `kokoro-en-us-coreml` | iOS             | 522240    | `1d1f21dd8da39c30705cd4c75d039d265e9bc4a2a93ed09bc9e1b1225eb95ba1` |
| `kokoro-en-us-coreml.3.LICENSE`                 | `kokoro-en-us-coreml` | iOS             | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-en-us-coreml.3.LICENSE-Phonemis`        | `kokoro-en-us-coreml` | iOS             | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-en-us-coreml.3.NOTICE`                  | `kokoro-en-us-coreml` | iOS             | 1717      | `b6626db64f63f8fd8abfb2090f90a2c34d9f3f9537f4d0bf018f657a07f8ef64` |
| `kokoro-en-us-coreml.3.tags.json`               | `kokoro-en-us-coreml` | iOS             | 761772    | `2cb4225dee01a3be4b6ccf30a1a653312906ae6a78c4b3fc2d470f1453885c3a` |
| `kokoro-en-us-int8.3.duration_predictor.pte`    | `kokoro-en-us-int8`   | Android         | 55731144  | `56af92db085e6ba8353515e7cfd9dd1259d3f8bd9a5285f05f555e338804bd35` |
| `kokoro-en-us-int8.3.synthesizer.pte`           | `kokoro-en-us-int8`   | Android         | 122954864 | `371434294d39a45de9ef54104c3f41b2e5411c074018abc713f96b2ca6d32155` |
| `kokoro-en-us-int8.3.lexicon.json`              | `kokoro-en-us-int8`   | Android         | 6254348   | `b29e9c13190cf211979e8d9c38258cc1cb8e701e5ca1102a0c1f00acd4f55f8e` |
| `kokoro-en-us-int8.3.phonemizer_en_us.pte`      | `kokoro-en-us-int8`   | Android         | 7128528   | `3b066bc3188d2541b8f991005bfef0936e3b4fc2d27755bf788712e35dc951d1` |
| `kokoro-en-us-int8.3.af_heart.bin`              | `kokoro-en-us-int8`   | Android         | 522240    | `d583ccff3cdca2f7fae535cb998ac07e9fcb90f09737b9a41fa2734ec44a8f0b` |
| `kokoro-en-us-int8.3.af_bella.bin`              | `kokoro-en-us-int8`   | Android         | 522240    | `f69d836209b78eb8c66e75e3cda491e26ea838a3674257e9d4e5703cbaf55c8b` |
| `kokoro-en-us-int8.3.am_michael.bin`            | `kokoro-en-us-int8`   | Android         | 522240    | `1d1f21dd8da39c30705cd4c75d039d265e9bc4a2a93ed09bc9e1b1225eb95ba1` |
| `kokoro-en-us-int8.3.LICENSE`                   | `kokoro-en-us-int8`   | Android         | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `kokoro-en-us-int8.3.LICENSE-Phonemis`          | `kokoro-en-us-int8`   | Android         | 1065      | `f09f9295f76d14fdac54f708716e3d30c712cecb7f7a26a2b23284e56a88231e` |
| `kokoro-en-us-int8.3.NOTICE`                    | `kokoro-en-us-int8`   | Android         | 1717      | `b6626db64f63f8fd8abfb2090f90a2c34d9f3f9537f4d0bf018f657a07f8ef64` |
| `kokoro-en-us-int8.3.tags.json`                 | `kokoro-en-us-int8`   | Android         | 761772    | `2cb4225dee01a3be4b6ccf30a1a653312906ae6a78c4b3fc2d470f1453885c3a` |
| `vieneu-vi-fp16.3.vieneu_lm.pte`                | `vieneu-vi-fp16`      | iOS and Android | 299033600 | `98bc6c0ff5fbe75a2d0b963499a369cddb8a64780a93272ee477b5f04e92cb21` |
| `vieneu-vi-fp16.3.moss_decoder_coreml_fp16.pte` | `vieneu-vi-fp16`      | iOS             | 23457078  | `b81980a6518346a46d33ae6a8f7c87d990d4e9db87fc91944c68f3b8bc313dc8` |
| `vieneu-vi-fp16.3.moss_decoder_cpu_fp16.pte`    | `vieneu-vi-fp16`      | Android         | 23656704  | `e1b28e6291c52d8cda2bc54cbe346634891d820603b62ed9cb04906d7faa3cd9` |
| `vieneu-vi-fp16.3.vieneu_config.json`           | `vieneu-vi-fp16`      | iOS and Android | 759       | `d4b59b999d91141598bd2d2538af6b78aa447b82b3835b9205cd8d01b3626571` |
| `vieneu-vi-fp16.3.vieneu_voices.json`           | `vieneu-vi-fp16`      | iOS and Android | 172088    | `f1e662fc3f42c8dc1e7b22665a138098e799cff0a185ba98e5179ee64a8beab0` |
| `vieneu-vi-fp16.3.vieneu_tokenizer.json`        | `vieneu-vi-fp16`      | iOS and Android | 8071      | `50e46581664097dd722d5871137d40bbc26bbc9d99813b42b5d4789f53e0c01d` |
| `vieneu-vi-fp16.3.sea_g2p.bin`                  | `vieneu-vi-fp16`      | iOS and Android | 50090973  | `707c1d8952c41ac6e1d89d2d246a4cf4de8cf7649d74aecb1493c52a5168a498` |
| `vieneu-vi-fp16.3.LICENSE`                      | `vieneu-vi-fp16`      | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `vieneu-vi-fp16.3.NOTICE`                       | `vieneu-vi-fp16`      | iOS and Android | 243       | `7dbb4a1844dc6642444ac2e0e809897cdd12e6ef280dfc12364459dbbf9dd721` |
| `vieneu-vi-int8.3.vieneu_lm.pte`                | `vieneu-vi-int8`      | iOS and Android | 263604992 | `d71130beae12572e512d4840c1032eda674f9ef937987adf0eadc6bef2d4bf3a` |
| `vieneu-vi-int8.3.moss_decoder_coreml_fp16.pte` | `vieneu-vi-int8`      | iOS             | 23457078  | `b81980a6518346a46d33ae6a8f7c87d990d4e9db87fc91944c68f3b8bc313dc8` |
| `vieneu-vi-int8.3.moss_decoder_cpu_fp16.pte`    | `vieneu-vi-int8`      | Android         | 23656704  | `e1b28e6291c52d8cda2bc54cbe346634891d820603b62ed9cb04906d7faa3cd9` |
| `vieneu-vi-int8.3.vieneu_config.json`           | `vieneu-vi-int8`      | iOS and Android | 759       | `d4b59b999d91141598bd2d2538af6b78aa447b82b3835b9205cd8d01b3626571` |
| `vieneu-vi-int8.3.vieneu_voices.json`           | `vieneu-vi-int8`      | iOS and Android | 172088    | `f1e662fc3f42c8dc1e7b22665a138098e799cff0a185ba98e5179ee64a8beab0` |
| `vieneu-vi-int8.3.vieneu_tokenizer.json`        | `vieneu-vi-int8`      | iOS and Android | 8071      | `50e46581664097dd722d5871137d40bbc26bbc9d99813b42b5d4789f53e0c01d` |
| `vieneu-vi-int8.3.sea_g2p.bin`                  | `vieneu-vi-int8`      | iOS and Android | 50090973  | `707c1d8952c41ac6e1d89d2d246a4cf4de8cf7649d74aecb1493c52a5168a498` |
| `vieneu-vi-int8.3.LICENSE`                      | `vieneu-vi-int8`      | iOS and Android | 11357     | `c71d239df91726fc519c6eb72d318ec65820627232b2f796219e87dcf35d0ab4` |
| `vieneu-vi-int8.3.NOTICE`                       | `vieneu-vi-int8`      | iOS and Android | 243       | `7dbb4a1844dc6642444ac2e0e809897cdd12e6ef280dfc12364459dbbf9dd721` |
| `models.json`                                   | -                     | iOS and Android | 9904      | `33899f84ba0d30efae222e489e7499d39881a0a0b5a469612c0c0e937599d171` |
