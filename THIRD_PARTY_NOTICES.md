# Third-party notices

Modified for the unofficial MuseSori community edition. This file adds
the Korean build's voice, name detection and bundled native library notices.

Created: 2026-12-16

MuseSori is based on the code and data listed here. See [LICENSE](LICENSE) for the Apache License 2.0.

**경로 안내** · 아래의 `core/`, `avatar/`, `tools/fetch-wake.py`는 MuseSori의 비공개 빌드 소스를 기준으로 합니다. 배포 파일에는 해당 소스 트리가 포함되지 않습니다. 외부 프로젝트의 경로는 각 원본 저장소 기준입니다.

Paths under `core/` and `avatar/`, and the script `tools/fetch-wake.py`, refer to the private MuseSori build tree. The release does not include that source tree. Paths within upstream projects refer to their own repositories.

## Muse Gadget SDK (Meta Platforms, Inc., Apache-2.0)

<https://github.com/facebookincubator/muse-gadget-sdk> (commit `6a1630e`).
Copyright (c) Meta Platforms, Inc. and affiliates. The license text is the same Apache License 2.0 as [LICENSE](LICENSE).

The Kotlin port follows MuseDive for iPhone's Swift port of the same SDK. Each ported file carries a header naming
its SDK sources and stating that it was modified.

| File in the private build tree | Based on |
|---|---|
| `core/src/main/kotlin/.../muse/MuseNoiseException.kt`, `MuseProto.kt`, `MuseEnvelopes.kt`, `MuseNoiseFrame.kt`, `MuseCipherState.kt`, `MuseNoiseHandshake.kt` | `linux/src/musegadget/noise/`, translated and modified |
| `core/src/main/kotlin/.../muse/MuseTransport.kt`, `MuseControl.kt` | `linux/src/musegadget/noise/` and `link_client.py`, translated and modified |
| `core/src/main/kotlin/.../muse/MuseHosts.kt` | `linux/src/musegadget/server_hosts.py` and `ble_setup.py`, translated and modified |
| `core/src/main/kotlin/.../muse/MusePairingRecord.kt` | `linux/src/musegadget/muse_api.py` and `ble_setup.py`, translated and modified |
| `core/src/main/kotlin/.../muse/MuseBleFraming.kt` | `linux/src/musegadget/ble_framing.py`, translated and modified |
| `core/src/main/kotlin/.../muse/MusePairingSession.kt` | `linux/src/musegadget/pairing.py`, translated and modified |
| `core/src/main/kotlin/.../link/GadgetSession.kt`, `GadgetConnection.kt`, `MuseApi.kt` | `linux/src/musegadget/link_client.py` and `muse_api.py`, translated and modified |
| `core/src/main/kotlin/.../pairing/PairingResponder.kt` | `linux/src/musegadget/ble_setup.py` and `linux/src/musegadget/data/ble_helper.swift` from the unmerged pull request #702 (not in commit `6a1630e`), adapted |
| `core/src/test/kotlin/.../muse/MuseProtocolTest.kt`, `pairing/PairingResponderTest.kt` | The SDK's test vectors `link_pairing_v5.json` and `vm-select-v1.json`, copied |
| `core/src/test/kotlin/.../muse/MuseNoiseXXResponder.kt` | `linux/src/musegadget/noise/`, translated and modified (test only) |

MuseSori adapts `linux/src/musegadget/voice_call.py` and `voice_gate.py` from
[SDK commit 1ac9c40](https://github.com/facebookincubator/muse-gadget-sdk/tree/1ac9c405169f719d8cea52755c2105275df2a38e/linux/src/musegadget)
in `core/src/main/kotlin/.../voice/RealtimeCall.kt`, `VoiceProtocol.kt` and `ReplyGate.kt`.
The same Meta copyright and Apache-2.0 license apply. Local adaptations include Android audio,
a 45-second conversation timeout, duplex capture, stale-response suppression, and binding
voice to the registered control session. The avatar reader uses the gadget identity and avatar
interfaces documented in the same SDK revision. The tempo processor is local Kotlin code.

## cacophony test vectors (public domain)

<https://github.com/haskell-cryptography/cacophony>, `vectors/cacophony.txt`, released into the public domain
(The Unlicense). The `Noise_XX_25519_AESGCM_SHA256` entry is copied into
`core/src/test/kotlin/.../muse/NoiseVectorTest.kt`.

## Libraries fetched at build time

| Library | License |
|---|---|
| Bouncy Castle `bcprov-jdk18on` | Bouncy Castle License (MIT-style) |
| kotlinx-coroutines, kotlinx-serialization | Apache-2.0 |
| OkHttp | Apache-2.0 |
| AndroidX / Jetpack Compose | Apache-2.0 |
| JUnit | Eclipse Public License 2.0 (tests only) |

## Avatar renderer

The APK includes the Muse Gadget SDK pixel renderer from commit
`6a1630e38ee1444b648beea70b02a2ef10bc9ac1` under Apache-2.0.
The private build uses the `avatar/` module for these sources. See [NOTICE](NOTICE) for attribution.

## Bouncy Castle 1.87

MIT License (https://opensource.org/licenses/MIT)

Copyright (c) 2000-2026 The Legion of the Bouncy Castle Inc. (https://www.bouncycastle.org).
Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
associated documentation files (the "Software"), to deal in the Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute,
sub license, and/or sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions: The above copyright notice and this
permission notice shall be included in all copies or substantial portions of the Software.

**THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT
NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT
OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.**

## Korean name detection and dedicated conversations

- Muse Gadget SDK [1ac9c405](https://github.com/facebookincubator/muse-gadget-sdk/tree/1ac9c405169f719d8cea52755c2105275df2a38e/linux/src/musegadget), Apache-2.0. DedicatedChat, WakeMonitor and the voice protocol adapt side chat, name and audio session handling for Kotlin.
- [sherpa-onnx v2.0.4](https://github.com/k2-fsa/sherpa-onnx/releases/tag/v2.0.4) by the sherpa-onnx authors, Apache-2.0. The APK uses the Kotlin bindings and native Android libraries from the static ONNX Runtime AAR.
- [kairess/ko-kws-zipformer-tiny](https://huggingface.co/kairess/ko-kws-zipformer-tiny/tree/c2430dd975019802a68077e0fc4dd0521ae193e9), Apache-2.0. The APK includes the int8 encoder, decoder, joiner and tokens. The build extracts the normal unigram pieces and weights from bpe.model. The model runs locally.
- [ONNX Runtime v1.28.2](https://github.com/microsoft/onnxruntime/tree/v1.28.2), MIT, copyright (c) Microsoft Corporation. The full license and third-party notices ship in the APK under assets/licenses/ORT-LICENSE.txt and assets/licenses/ORT-ThirdPartyNotices.txt.
- Android test assets only. The five PCM clips under app/src/androidTest/assets/invocations are synthetic Korean speech generated locally with [Supertonic 2](https://huggingface.co/Supertone/supertonic-2/tree/75e6727618a02f323c720cba9478152d4bc16ca4), F1, using the OpenRAIL model. Phrases are “미니야!”, “미니야, 지금 몇 시야?”, “하늘아!”, “오늘 저녁은 뭐 먹을까?” and “미나야!”. The model, voice style and clips are excluded from the release APK.

The shared Apache license text is in LICENSE. The private build script tools/fetch-wake.py pins Android input URLs and checksums.

## Bundled speech engine dependencies

The Android builds of [sherpa-onnx v2.0.4](https://github.com/k2-fsa/sherpa-onnx/tree/v2.0.4)
include native code and data from the projects below. These notices cover the
bundled libraries even when a feature is not used. The ONNX Runtime notices
under `assets/licenses/` apply separately to the versions in that runtime.

The following components are covered by the Apache License 2.0 in [LICENSE](LICENSE).

- [kaldi-native-fbank v1.23.3](https://github.com/csukuangfj/kaldi-native-fbank/tree/v1.23.3)
- [kaldi_native_io v1.23.2](https://github.com/csukuangfj/kaldi_native_io/tree/v1.23.2)
- [OpenFst v1.8.5-2026-11-21](https://github.com/csukuangfj/openfst/tree/v1.8.5-2026-11-21)
- [kaldifst v1.9.2](https://github.com/k2-fsa/kaldifst/tree/v1.9.2)
- [kaldi-decoder v0.6.5](https://github.com/k2-fsa/kaldi-decoder/tree/v0.6.5)
- [kaldi-hmm-gmm v1.4.0](https://github.com/csukuangfj/kaldi-hmm-gmm/tree/v1.4.0)
- [simple-sentencepiece v0.7](https://github.com/pkufool/simple-sentencepiece/tree/v0.7)

Additional notice from the licenses of kaldi_native_io, kaldifst and kaldi-hmm-gmm

```text
Legal Notices

   NOTE (this is not from the Apache License): The copyright model is that
   authors (or their employers, if noted in individual files) own their
   individual contributions. The authors' contributions can be discerned
   from the git history.
```

### utf8proc v2.12.0

[Original copyright notices, MIT terms and Unicode data terms](https://github.com/JuliaStrings/utf8proc/blob/v2.12.0/LICENSE.md)

#### utf8proc license

**utf8proc** is a software package originally developed
by Jan Behrens and the rest of the Public Software Group, who
deserve nearly all of the credit for this library, that is now maintained by the Julia-language developers.  Like the original utf8proc,
whose copyright and license statements are reproduced below, all new
work on the utf8proc library is licensed under the [MIT "expat"
license](http://opensource.org/licenses/MIT):

*Copyright &copy; 2014-2021 by Steven G. Johnson, Jiahao Chen, Tony Kelman, Jonas Fonseca, and other contributors listed in the git history.*

Permission is hereby granted, free of charge, to any person obtaining a
copy of this software and associated documentation files (the "Software"),
to deal in the Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.

#### Original utf8proc license

*Copyright (c) 2009, 2013 Public Software Group e. V., Berlin, Germany*

Permission is hereby granted, free of charge, to any person obtaining a
copy of this software and associated documentation files (the "Software"),
to deal in the Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.

#### Unicode data license

This software contains data (`utf8proc_data.c`) derived from processing
the Unicode data files. The following license applies to that data:

**COPYRIGHT AND PERMISSION NOTICE**

*Copyright (c) 1991-2007 Unicode, Inc. All rights reserved. Distributed
under the Terms of Use in http://www.unicode.org/copyright.html.*

Permission is hereby granted, free of charge, to any person obtaining a
copy of the Unicode data files and any associated documentation (the "Data
Files") or Unicode software and any associated documentation (the
"Software") to deal in the Data Files or Software without restriction,
including without limitation the rights to use, copy, modify, merge,
publish, distribute, and/or sell copies of the Data Files or Software, and
to permit persons to whom the Data Files or Software are furnished to do
so, provided that (a) the above copyright notice(s) and this permission
notice appear with all copies of the Data Files or Software, (b) both the
above copyright notice(s) and this permission notice appear in associated
documentation, and (c) there is clear notice in each modified Data File or
in the Software as well as in the documentation associated with the Data
File(s) or Software that the data or software has been modified.

THE DATA FILES AND SOFTWARE ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY
KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF
THIRD PARTY RIGHTS. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR HOLDERS
INCLUDED IN THIS NOTICE BE LIABLE FOR ANY CLAIM, OR ANY SPECIAL INDIRECT OR
CONSEQUENTIAL DAMAGES, OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF
USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER
TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR
PERFORMANCE OF THE DATA FILES OR SOFTWARE.

Except as contained in this notice, the name of a copyright holder shall
not be used in advertising or otherwise to promote the sale, use or other
dealings in these Data Files or Software without prior written
authorization of the copyright holder.

Unicode and the Unicode logo are trademarks of Unicode, Inc., and may be
registered in some jurisdictions. All other trademarks and registered
trademarks mentioned herein are the property of their respective owners.

### KISS FFT

[Mark Borgerding, revision febd4ca](https://github.com/mborgerding/kissfft/tree/febd4caeed32e33ad8b2e0bb5ea77542c40f18ec).
[Copyright](https://github.com/mborgerding/kissfft/blob/febd4caeed32e33ad8b2e0bb5ea77542c40f18ec/COPYING)
and [BSD 3-Clause terms](https://github.com/mborgerding/kissfft/blob/febd4caeed32e33ad8b2e0bb5ea77542c40f18ec/LICENSES/BSD-3-Clause)
for the real and complex transforms used by kaldi-native-fbank.

```text
Copyright (c) 2003-2010 Mark Borgerding . All rights reserved.
Copyright (c) 2003-2004, Mark Borgerding. All rights reserved.

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
this list of conditions and the following disclaimer in the documentation
and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors
may be used to endorse or promote products derived from this software without
specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE
USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### hclust-cpp and fastcluster

[Copyright and BSD terms for version 2026-02-25](https://github.com/csukuangfj/hclust-cpp/blob/2026-02-25/LICENSE)

```text
Copyright:
  * fastcluster_dm.cpp & fastcluster_R_dm.cpp:
     © 2011 Daniel Müllner <http://danifold.net>
  * fastcluster.(h|cpp) & demo.cpp & plotresult.r:
     © 2018 Christoph Dalitz <http://www.hsnr.de/ipattern/>
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

  * Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
  * Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### nlohmann/json v3.12.0

[MIT terms for the version used by sherpa-onnx](https://github.com/nlohmann/json/blob/v3.12.0/LICENSE.MIT)

```text
MIT License

Copyright (c) 2013-2025 Niels Lohmann

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## On-device speaker matching in MuseSori 0.2.0

**내 목소리 · My voice · 自分の声**

[WeSpeaker](https://github.com/wenet-e2e/wespeaker) authors and contributors.
[CN-Celeb ResNet34 model](https://huggingface.co/Wespeaker/wespeaker-cnceleb-resnet34/tree/c2c6282460dd5958d8eec16785f035d92e4a2d77).
Released under the [Apache License, Version 2.0](LICENSE).

Modified by mraz125 for MuseSori. The private build script `tools/prepare-owner.py`
adds the sherpa-onnx feature configuration and packs 37 weight tensors as per-channel
int8 values for floating-point inference. The conversion uses no enrollment data.

- Original model SHA-256 `78817ca21a9707ad886d50745162231027a09c997fbf2ecf741c5d8ff4db1bf8`
- Bundled model SHA-256 `4afac14f5e6bb1c00ea9e1d3f2b8f122b9f125f989e9cdd141fb311fe0b48325`

## Android connection recovery in MuseSori 0.2.0

Muse Gadget SDK for Linux, Copyright (c) Meta Platforms, Inc. and affiliates.
[Apache License, Version 2.0](LICENSE).
mraz125 adapted recovery for unreachable Muse instances to Android from
[SDK commit 1ac9c40](https://github.com/meta/muse-gadget-sdk/tree/1ac9c405169f719d8cea52755c2105275df2a38e).
