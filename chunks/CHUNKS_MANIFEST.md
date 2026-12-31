# CHUNKS_MANIFEST · givegpt.rar · base64 分块（11 块）

**目标文件**：`givegpt.rar`，63494 字节，SHA-256 `0718555ccf471d36a60b2837c2e4e463f48be14fff1da4953481138d1dcdbbab`。
**拼法**：按 part01 → part11 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 84660 个字符的 base64 串；`base64.b64decode(...)` 后应为 63494 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `ca73569e7044affb1e36d9e789b1cb21967c8bc37b83583bd8a405e5928f75c9` | 6000 | `77d87b4ccd3b4410d6b6fb5dfc7801d41e1b106e32cf77fd668175467be0ab47` |
| `part02.txt` | 8000 | `5cbd786bcce1bbf8f37e54f1e627a0ff7448e7d3056b2e37df019347d91879d9` | 6000 | `8e6b5a6853309206f50ea3767a40ffd7346d6f3b84caca8dd714990fa671ebeb` |
| `part03.txt` | 8000 | `aa2f168f9fa0273548cc98b3a4e345c932a175f27f11f54064b17c9959c80111` | 6000 | `8023f5f586714812cceff163aca954d92189555ef0b9503a4e00a0d3197f2afd` |
| `part04.txt` | 8000 | `ccbcbe76b1a75966d1018ab18b44b20cfbf941e33819fc5672f39da9c51e2210` | 6000 | `5dcbc1403c4b69d560fe638b7f1ff8d88f4da4e5eb32a1a8edc046b00a526ca8` |
| `part05.txt` | 8000 | `ffdfc1cbe1270797fe4ed65027360a0f2276dad27f310aaef7e97444ef6baae7` | 6000 | `0d01bb9185aa14c1eb40b946121cccf122c229f67ee080b4576c1255c2423197` |
| `part06.txt` | 8000 | `cd11ce8a18f6d38d07e071a67586033ff1ab70813bf00ac0d11f6d2fac12ab22` | 6000 | `02ab28caf395b2de4da0ef2fc71d6f1092ec8891b3d2bd0be2c7483a160901d3` |
| `part07.txt` | 8000 | `a1e8f706cd2cb26a250cd5801e675b6150bfe5a31c1c2c6c9627bbdda78f3e03` | 6000 | `8e8537799588b9ea7014d758ffe3891b44907e66ebfac2322b2fc82361e78c25` |
| `part08.txt` | 8000 | `61599c9d1c8a9aa34665d863fd566f0187e9dbaabf63679ab7fd0f9c22bb9e9a` | 6000 | `4e74764ca2c3d95a87380a2a65909046f5d4101fb6d8c74692bd802ba4c2bca1` |
| `part09.txt` | 8000 | `bb4f723adc90588853cfe127d18c30264ec5eea10bc586bd64e3130727b61662` | 6000 | `d961467e86a9c5b2a13183e79c3563471918bfd0e9a05f99dbebe5b4f84f5bb9` |
| `part10.txt` | 8000 | `1c89d7a8e15ed24862db298f35cff48d9eeef810c9f6f03b5aec7f10097f653a` | 6000 | `3e3c84e7e09474a3c149bdc9ec10d1c702a395ce8f8a4038b940665a9c5f517f` |
| `part11.txt` | 4660 | `f8c5bdc500d022e359c7eed78007bdabe880729ed56ee0ca6139199521ec591b` | 3494 | `09113253508ee4b1b4ea024773f2fead441cc8e0a4e14f982fd35c7617276497` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "ca73569e7044affb1e36d9e789b1cb21967c8bc37b83583bd8a405e5928f75c9", "decoded_bytes": 6000, "decoded_sha256": "77d87b4ccd3b4410d6b6fb5dfc7801d41e1b106e32cf77fd668175467be0ab47"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "5cbd786bcce1bbf8f37e54f1e627a0ff7448e7d3056b2e37df019347d91879d9", "decoded_bytes": 6000, "decoded_sha256": "8e6b5a6853309206f50ea3767a40ffd7346d6f3b84caca8dd714990fa671ebeb"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "aa2f168f9fa0273548cc98b3a4e345c932a175f27f11f54064b17c9959c80111", "decoded_bytes": 6000, "decoded_sha256": "8023f5f586714812cceff163aca954d92189555ef0b9503a4e00a0d3197f2afd"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "ccbcbe76b1a75966d1018ab18b44b20cfbf941e33819fc5672f39da9c51e2210", "decoded_bytes": 6000, "decoded_sha256": "5dcbc1403c4b69d560fe638b7f1ff8d88f4da4e5eb32a1a8edc046b00a526ca8"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "ffdfc1cbe1270797fe4ed65027360a0f2276dad27f310aaef7e97444ef6baae7", "decoded_bytes": 6000, "decoded_sha256": "0d01bb9185aa14c1eb40b946121cccf122c229f67ee080b4576c1255c2423197"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "cd11ce8a18f6d38d07e071a67586033ff1ab70813bf00ac0d11f6d2fac12ab22", "decoded_bytes": 6000, "decoded_sha256": "02ab28caf395b2de4da0ef2fc71d6f1092ec8891b3d2bd0be2c7483a160901d3"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "a1e8f706cd2cb26a250cd5801e675b6150bfe5a31c1c2c6c9627bbdda78f3e03", "decoded_bytes": 6000, "decoded_sha256": "8e8537799588b9ea7014d758ffe3891b44907e66ebfac2322b2fc82361e78c25"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "61599c9d1c8a9aa34665d863fd566f0187e9dbaabf63679ab7fd0f9c22bb9e9a", "decoded_bytes": 6000, "decoded_sha256": "4e74764ca2c3d95a87380a2a65909046f5d4101fb6d8c74692bd802ba4c2bca1"}, {"part": "part09.txt", "chars": 8000, "text_sha256": "bb4f723adc90588853cfe127d18c30264ec5eea10bc586bd64e3130727b61662", "decoded_bytes": 6000, "decoded_sha256": "d961467e86a9c5b2a13183e79c3563471918bfd0e9a05f99dbebe5b4f84f5bb9"}, {"part": "part10.txt", "chars": 8000, "text_sha256": "1c89d7a8e15ed24862db298f35cff48d9eeef810c9f6f03b5aec7f10097f653a", "decoded_bytes": 6000, "decoded_sha256": "3e3c84e7e09474a3c149bdc9ec10d1c702a395ce8f8a4038b940665a9c5f517f"}, {"part": "part11.txt", "chars": 4660, "text_sha256": "f8c5bdc500d022e359c7eed78007bdabe880729ed56ee0ca6139199521ec591b", "decoded_bytes": 3494, "decoded_sha256": "09113253508ee4b1b4ea024773f2fead441cc8e0a4e14f982fd35c7617276497"}]
```

