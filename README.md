# LLaVA-Pretrain-part6（LLaVA-Pretrain 558K，第 6／7 個）

這個 repo 放：`images.zip` part393～part472。

LLaVA-Pretrain 558K 整份 27.68 GB，分成 7 個 repo，每個約 4 GB，給有大小限制的鏡像工具下載。要用某個檔案，放它的 repo 都要下載，對照表在下面。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 圖片配短說明 |
| 訓練步驟 | ③ 對齊 |
| 規模 | 約 55.8 萬筆 |
| 用到的訓練框架 | LLaVA-OneVision-2.5 |
| 授權 | 依 CC-3M 與 BLIP 的授權 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `LLaVA-Pretrain/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[liuhaotian/LLaVA-Pretrain](https://huggingface.co/datasets/liuhaotian/LLaVA-Pretrain)，revision `70f9d1e5e1a697fe35830875cfc7de1dd590d727`，2026-12-18 下載，收錄 4 個檔案、27,683,982,372 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`LLaVA-Pretrain/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 2,681 | part1 |
| `blip_laion_cc_sbu_558k.json` | 180,506,011 | part1:00-03 |
| `blip_laion_cc_sbu_558k_meta.json` | 147,365,298 | part1:00-02 |
| `images.zip` | 27,356,108,382 | part1:000-072,part2:073-152,part3:153-232,part4:233-312,part5:313-392,part6:393-472,part7:473-532 |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。每個 repo 另外都有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。`stored_as` 的 `part2:007-016` 表示 part2 放 `.part007`–`.part016`。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/LLaVA-Pretrain-part1) | `README.md`、`blip_laion_cc_sbu_558k.json` part00～part03、`blip_laion_cc_sbu_558k_meta.json` part00～part02、`images.zip` part000～part072 | 4.08 GB |
| [part2](https://github.com/chihyu-wang-tsmc/LLaVA-Pretrain-part2) | `images.zip` part073～part152 | 4.11 GB |
| [part3](https://github.com/chihyu-wang-tsmc/LLaVA-Pretrain-part3) | `images.zip` part153～part232 | 4.11 GB |
| [part4](https://github.com/chihyu-wang-tsmc/LLaVA-Pretrain-part4) | `images.zip` part233～part312 | 4.11 GB |
| [part5](https://github.com/chihyu-wang-tsmc/LLaVA-Pretrain-part5) | `images.zip` part313～part392 | 4.11 GB |
| [part6](https://github.com/chihyu-wang-tsmc/LLaVA-Pretrain-part6) | `images.zip` part393～part472 | 4.11 GB |
| [part7](https://github.com/chihyu-wang-tsmc/LLaVA-Pretrain-part7) | `images.zip` part473～part532 | 3.05 GB |

## 還原

全部 7 個都下載後，疊到同一個資料夾再合併分割檔：

```bash
for i in $(seq 1 7); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/LLaVA-Pretrain-part$i.git; done
mkdir -p LLaVA-Pretrain-full
for i in $(seq 1 7); do cp -r LLaVA-Pretrain-part$i/LLaVA-Pretrain LLaVA-Pretrain-full/; done
cp LLaVA-Pretrain-part1/{MANIFEST.tsv,SHA256SUMS} LLaVA-Pretrain-full/
cd LLaVA-Pretrain-full
for p in $(find LLaVA-Pretrain -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `LLaVA-Pretrain/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./LLaVA-Pretrain")` 讀，或直接讀裡面的檔案。
