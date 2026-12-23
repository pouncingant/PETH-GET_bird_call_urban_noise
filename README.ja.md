# PETH-GET オーディオ事象相関検定
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pouncingant/PETH-GET_bird_call_urban_noise/blob/main/urban_bird_noise_peth_get.ipynb)

本プロジェクトはグローバルエンベロープ検定を活用する事象周辺時間ヒストグラム（PETH; peri-event time histograms）を用いて事象の相関の有無を確認するもの。具体的にはJupyterノートブック形式で都会音環境データベースから野鳥の鳴き声と人為的音事象を焦点とするが、理念は広く適用可能と思われる。（対象のデータベースでは鳴き声の人為的音の間に有意義な相関は見られなかった。）

## データベース:

本ノートブックはCitySounds2017trainのデータベースを用いる。本データベースはロンドンの44か所で録音した1000を超える1分間の録音を含む。

## 方法: 

* データベースの録音ファイルはBirdNET 2.4とYAMNetというAIモデルにより処理され、それぞれ野鳥の鳴き声アノテーションと一般的なアノテーションが作成される。
* 次にそれぞれの対象人為的騒音事象から経過時間ごとの対象野鳥の鳴き声回数を表現するヒストグラムが生成される。
* これらのヒストグラムを比較しやすくするために、それぞれの録音ファイルの対象騒音事象と対象鳴き声の総数で加重されることで録音地間の違いをある程度正常化される。
* このヒストグラムが対象の事象の間に関係が実在することを表していることを検証するために、まずは関係が存在しない場合を知る必要がある。鳴き声アノテーションが録音ファイルの間で交換される１０００帰無シミュレーションすることで、この場合をモデルされ、騒音事象と鳴き声事象のあらゆる関係を破壊する
* 最後に、計測されたヒストグラムを帰無ヒストグラムと合わせて順位つけするGETで計測ヒストグラムが帰無ヒストグラムに比べてどの程度極端かを検証される。
* ２５の野鳥の種と騒音区分の組み合わせを検証しているため、Holm-Bonferroni法を使用し、有意水準を再定義し、優位検証が多数あることを対応される。
* 具体的に、BirdNETが特定した上順位５種（Erithacus rubecula (ヨーロッパコマドリ；European Robin), Turdus merula (クロウタドリ；Eurasian Blackbird), Troglodytes troglodytes (ミソサザイ；Eurasian Wren), Pica pica (カササギ；Eurasian Magpie), and Fulica atra (オオバン；Eurasian Coot)）が５区分の人為的騒音（Speech（人声）, Car（車）, Human/Activity（人間・活動）, Industrial/Mechanical（産業・機械）, Road Vehicles（自動車））に対して検証された。

## 結果
２５検証の内、最も低いｐ値は０．０６９でHolm-Bonferroni法の閾値（０．００２）を超えるもので、得られた結果では有意差は認められず、人為的騒音が野鳥の鳴き声の時間軸での構造に関係がないという帰無仮説を棄却できない。

## 出力例
上記の方法が、それぞれのヒストグラムとそのGETエンベロープとともにそのヒストグラムのｐ値を以下の様に出力する
![Example output](Img/example_result.png)
Global p-value for Erithacus rubecula_European Robin - Car: 0.1628
（ヨーロッパコマドリ対車のグローバルｐ値：０．１６２８）

ここで、p値の０．１６２８がHolm-Bonferroni法で得られる閾値の０．００２２７３に対して有意義ではない。

帰無エンベロープからの乖離はヒストグラムの曲線が帰無シミュレーションより極端になっている箇所を表す（上記図では示されていない）。
※図では０．０５の有意水準が使われているが、実際では多数の検証が行われたのでHolm-Bonferroni法を有意水準が使われた。

## 制限
* 本プロジェクトではシミュレーションが録音ファイルの交換性を前提としているが、所在地、環境、天気、曜日等の因子が野鳥の鳴き声と人為的騒音の発生パターンを影響する可能性があり、前提が現実的ではないかもしれない。騒音事象と鳴き声事象の総数で加重をつけることである程度この懸念を部分的に緩和できたかもしれまないが、上記のような因子を特定し、因子が異ならない録音ファイルの間のみ交換を行うことでさらに緩和することが可能と思われる。
* ヒストグラムのビンサイズはBirdNET２.４の３秒ウィンドウに合わせらてたが、BirdNET3.0を使用することで時間軸の分解能を高められる。しかし、これはビンレベルでの順位つけの引き分けを増やすものとし、引き分けが無作為で解決される [Add that this creates p-value noise (in EN too)] 
* A 3-second window for bin sizes was used, motivated by BirdNET 2.4's 3-second window. BirdNET 3 would allow for higher temporal resolution; however, this will increase the number of ties, which are broken using a random jitter. This could be resolved by using the increased resolution to create a "during" bin with coarser bins thereafter.
* Initially there was a large proportion of redwing detections, but inspection of the dataset revealed the data was taken during months when redwings are not expected to be present. This was resolved by adding week-of-year information into the BirdNET model, after which redwing detections no longer ranked in the top 10 species. Although this issue was fixed, it demonstrates how the quality of the results is highly dependent upon correct configuration of the models, that scrutiny of the data, and application of knowledge of species behavior are both crucial components of this kind of analysis.
* There are instances where BirdNET misclassified a car alarm with a blackbird call. This kind of error will cause systematic spurious correlation between biophony and anthrophony and is another strong argument for checking your raw data. 

## Execution
* You can execute the code on colab using the button at the top of the README
* It is recommended that you generate an authentication token on Zenodo and register it in the colab secrets to ensure smooth downloading of the BirdNET model.
* Note that the first run installs R and the GET packages, which takes 10s of minutes. 
