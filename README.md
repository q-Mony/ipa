# ipa

iOS 应用 IPA 归档仓库（个人备份用途）。大文件通过 **Git LFS** 存储，克隆前请先安装 git-lfs 并执行 `git lfs pull`。

## 文件列表

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| `BiliBiliMApp_8.89.0.v3.2.0.ipa` | 270.7 MB | `9e69852d4850b355e63eedd6bc30a43ed57c990f5ec3ecfab22f12a6889e52c3` |
| `Spotify-9.2.6.ipa` | 142.7 MB | `108a910b89abe51e5c71043f4754416b662d62276426c574edf8faac95ea1066` |
| `com.tencent.freemusic-1.0.0-Decrypted.ipa` | 107.4 MB | `ba9387f195ef66b07fdbc6eeaed883607f275db604bae190047ce2ae23e1f447` |

## 使用

```bash
git lfs install
git clone git@github.com:q-Mony/ipa.git
cd ipa
git lfs pull
shasum -a 256 -c sha256.txt
```

## 说明

- 仓库仅作个人归档，请勿用于分发或商业用途；相关版权归各自权利人所有。
