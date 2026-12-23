# PETH-GET オーディオ事象相関検定
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pouncingant/PETH-GET_bird_call_urban_noise/blob/main/urban_bird_noise_peth_get.ipynb)

本プロジェクトはグローバルエンベロープ検定を活用する事象周辺時間ヒストグラム（PETH; peri-event time histograms）を用いて事象の相関の有無を確認するもの。具体的にはJupyterノートブック形式で都会音環境データベースから野鳥の鳴き声と人為的音事象を焦点とするが、理念は広く適用可能と思われる。（対象のデータベースでは鳴き声の人為的音の間に有意義な相関は見られなかった。）

## データベース:

本ノートブックはCitySounds2017trainのデータベースを用いる。本データベースはロンドンの44か所で録音した1000を超える1分間の録音を含む。

## 方法: 

*　データベースの録音ファイルはBirdNET 2.4とYAMNetというAIモデルにより処理され、それぞれ野鳥の鳴き声アノテーションと一般的なアノテーションが作成される。
* Histograms are then generated for the number of bird calls for each time bin since a target noise event.
* These histograms are weighted by the number of noise events and bird call events in an effort to normalize differences between sites so they are more comparable.
* To test whether the observed histogram shows a real relationship between the two events, it is first necessary to determine what would be expected if no relationship exists. This is modeled by 1000 null simulations, where audio files are swapped, thereby destroying any event-response relationships.
* Finally, the histograms are tested using GET, which ranks the observed histogram alongside the null histograms to determine how extreme the observed histogram is when compared against the set of null histograms...
* Because 25 pairs of species and noise event classifications are tested, the Holm-Bonferroni method is used to redefine the significance thresholds to account for the large number of significance tests.
* Specifically, the top 5 species identified by BirdNET (Erithacus rubecula (European Robin), Turdus merula (Eurasian Blackbird), Troglodytes troglodytes (Eurasian Wren), Pica pica (Eurasian Magpie), and Fulica atra (Eurasian Coot)), were tested against 5 categories of anthrophony (Speech, Car, Human/Activity, Industrial/Mechanical, Road Vehicles).

## Results
Of 25 tests, the smallest p-value was 0.069 against a Holm-Bonferroni threshold of 0.002, so the results were not statistically significant, and the null hypothesis, that anthrophony does not have a relationship with the temporal structure of bird vocalizations at the study sites, could not be rejected.

## Example Output
The method outputs the P-values for each histograms as well as a graph of the actual histograms and their envelopes as shown below.
![Example output](Img/example_result.png)
Global p-value for Erithacus rubecula_European Robin - Car: 0.1628

The p-value of 0.1628 is not significant versus the Holm-Bonferroni threshold of 0.002273 for this test.

Deviations from the null envelope represent where the histogram is more extreme than would be expected given the null simulations. Note that a p-threshold of 0.05 is used for the diagram, but because multiple tests were implemented, Holm-Bonferroni thresholds were used to test for significance.

## Limitations
* We assume that the swapping simulations are interchangeable; however, it is possible that location, habitat, weather, day of the week, and other factors may impact vocalization and noise patterns, thereby conflicting with our assumption. The weighting of the histograms by the number of noise/bird events partially mitigates this, but it could be further mitigated by identifying such factors and only swapping between recordings with similar factors.
* A 3-second window for bin sizes was used, motivated by BirdNET 2.4's 3-second window. BirdNET 3 would allow for higher temporal resolution; however, this will increase the number of ties, which are broken using a random jitter. This could be resolved by using the increased resolution to create a "during" bin with coarser bins thereafter.
* Initially there was a large proportion of redwing detections, but inspection of the dataset revealed the data was taken during months when redwings are not expected to be present. This was resolved by adding week-of-year information into the BirdNET model, after which redwing detections no longer ranked in the top 10 species. Although this issue was fixed, it demonstrates how the quality of the results is highly dependent upon correct configuration of the models, that scrutiny of the data, and application of knowledge of species behavior are both crucial components of this kind of analysis.
* There are instances where BirdNET misclassified a car alarm with a blackbird call. This kind of error will cause systematic spurious correlation between biophony and anthrophony and is another strong argument for checking your raw data. 

## Execution
* You can execute the code on colab using the button at the top of the README
* It is recommended that you generate an authentication token on Zenodo and register it in the colab secrets to ensure smooth downloading of the BirdNET model.
* Note that the first run installs R and the GET packages, which takes 10s of minutes. 
