English | [日本語](README.ja.md)

# PETH-GET Audio Event Correlation Testing
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pouncingant/PETH-GET_bird_call_urban_noise/blob/main/urban_bird_noise_peth_get.ipynb)

This project demonstrates the use of peri-event time histograms (PETH) leveraging the global envelope test (GET) to determine whether events are correlated. Specifically, the notebook focuses on bird calls and various anthrophony events in an urban soundscape dataset, but in principle the method should be fairly broadly applicable. (The notebook does not find a significant correlation between bird calls and the anthrophony events.)

## Dataset:

The notebook uses the CitySounds2017train dataset, which contains over 1000 1-minute recordings taken from 44 sites around London. 

## Method: 

* Dataset audio files are processed by the AI models BirdNET 2.4 and YAMNet to generate bird call annotations and general annotations.
* Histograms are then generated for the number of bird calls for each time bin since a target noise event.
* These histograms are weighted by the number of noise events and bird call events in an effort to normalize differences between sites so they are more comparable.
* To test whether the observed histogram shows a real relationship between the two events, it is first necessary to determine what would be expected if no relationship exists. This is modeled by 1000 null simulations, where the bird call annotations of audio files are swapped, thereby destroying any event-response relationships.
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
* A 3-second window for bin sizes was used, motivated by BirdNET 2.4's 3-second window. BirdNET 3 would allow for higher temporal resolution; however, this will increase the number of ties during the bin ranking process of GET, which are broken using a random jitter, thus increasing p-value noise. This could be resolved by using the increased resolution to create a "during" bin with coarser bins thereafter.
* Initially there was a large proportion of redwing detections, but inspection of the dataset revealed the data was taken during months when redwings are not expected to be present. This was resolved by adding week-of-year information into the BirdNET model, after which redwing detections no longer ranked in the top 10 species. Although this issue was fixed, it demonstrates how the quality of the results is highly dependent upon correct configuration of the models, that scrutiny of the data, and application of knowledge of species behavior are both crucial components of this kind of analysis.
* There are instances where BirdNET misclassified a car alarm with a blackbird call. This kind of error will cause systematic spurious correlation between biophony and anthrophony and is another strong argument for checking your raw data. 

## Execution
* You can execute the code on colab using the button at the top of the README
* It is recommended that you generate an authentication token on Zenodo and register it in the colab secrets to ensure smooth downloading of the BirdNET model.
* Note that the first run installs R and the GET packages, which takes 10s of minutes. 
