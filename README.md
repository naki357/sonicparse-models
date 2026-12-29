# SonicParse models

Model files that the SonicParse app downloads. They are attached to the [releases](../../releases), not stored in git. SonicParse checks each file against a fixed BLAKE3 hash before using it.

| File | BLAKE3 |
|---|---|
| `panns-cnn14-dlm-events-v3.onnx` | `91bc46568d48632562313f710212763ce1050528f93ce0cb5a8592fb2d69c412` |
| `beat-this-final0-v3.onnx` | `2b20e609aaf936bae20ad1e688804816985c5b72e463c331b4f3f82778879ad6` |

## Credits and licences

### panns-cnn14-dlm-events 3

[PANNs: Large-Scale Pretrained Audio Neural Networks for Audio Pattern Recognition (Pretrained Models), Cnn14_DecisionLevelMax](https://zenodo.org/records/3987831), by Qiuqiang Kong, Yin Cao, Turab Iqbal, Yuxuan Wang, Wenwu Wang and Mark Plumbley. Licence: [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/).

Changes: Converted to ONNX, with the outputs reduced to the sound events SonicParse uses and an embedding output added.

### beat-this-final0 3

[Beat This! (checkpoint final0)](https://github.com/CPJKU/beat_this), by Institute of Computational Perception, JKU Linz, Austria. Licence: [MIT](https://opensource.org/license/mit).

Changes: Converted to ONNX, with the spectrogram step built in and an embedding output added.

## Licence texts

For: panns-cnn14-dlm-events 3

```text
The MIT License

Copyright (c) 2018-2020 Qiuqiang Kong

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

For: beat-this-final0 3

```text
MIT License

Copyright (c) 2024 Institute of Computational Perception, JKU Linz, Austria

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
