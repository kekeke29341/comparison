# 発現量の比較（edgeR）

2015 年の乳がん転移サンプル（脳と fat pad）の発現比較です。カウントの結合、edgeR、結果の平均と可視化までをスクリプトに分けています。カウントファイルはリポジトリに入れていません。保守していません。

## 手順

発現ファイルの結合:

```bash
python src/extract.py data/brain_3-3-2.counts.txt data/brain_2-4-5.counts.txt data/brain_1-2-4.counts.txt data/brain_1-2-2.counts.txt
```

edgeR。実験群のラベルは R スクリプト側に書いてあります。

```bash
R --file=src/comparison_edgeR.R --args input/input_2015_6_8_25
python src/average.py result/HER2-60_BM_2-3_and_HER2-90_BM_3-1.txt result/HER2-60-brain_and_HER2-90-brain.txt
```

可視化:

```bash
python src/align_result.py result/two_brain_3-3-2_and_fatpad.txt result/two_brain_2-4-5_and_fatpad.txt
R --file=src/visualize.R --args visualization/viz_2015_6_10_98
```

`data/` `input/` `result/` `visualization/` は `.gitignore` です。R のセッションダンプ（`.RData`, `.Rhistory`）は追跡対象から外しました。
