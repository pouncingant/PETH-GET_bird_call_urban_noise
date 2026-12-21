# PETH-GET Audio Event Correlation Testing
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pouncingant/PETH-GET_bird_call_urban_noise/blob/main/urban_bird_noise_peth_get.ipynb)

This project demonstrates the use of peri-event temporal histograms (PETH) leveraging the global envelop test (GET) to determine whether events are correlated. Specifically, the notebook focuses on bird calls and various anthrophony events in an urban soundscape dataset, but in principle the method should be fairly broadly applicable. (The notebook does not find a significant correlation between bird calls and the anthrophony events.)

## Dataset:

The notebook uses the CitySounds2017train dataset, which contains over 1000 1-minute recordings taken from 44 sites around London. 

## Method: 

Dataset audio files are processed by the AI models BirdNET 2.4 and YAMNet to generate bird call annotations and general annotations. Histograms are then generated for the number of bird calls for each time bin since a target noise event. These histograms are weighted by the number of noise events and bird call events in an effort to normalize differences between sites so they are more comparable. To test whether the observed histogram shows a real relationship between the two events, it is first necessary to determine what would be expected if no relationship exists. This is modeled by 1000 null simulations, where audio files are swapped, thereby destroying any event-response relationships. Finally, the histograms are tested using GET, which ranks each bin of the observed histogram alongside the null histograms to determine how extreme the observed histogram is when compared against the set of null histograms.. Finally, since in this demonstration multiple species and noise event classifications are tested, the Holm-Benferroni method is used to redefine the significance thresholds to account for the large number of significance tests.

Specifically, the top 5 species identified by BirdNET (Erithacus rubecula (European Robin), Turdus merula (Eurasian Blackbird), Troglodytes troglodytes (Eurasian Wren), Pica pica (Eurasian Magpie), and Fulica atra (Eurasian Coot), were tested against 5 categories of anthrophony (Speech, Car, Human/Activity, Industrial/Mechanical, Road Vehicles).

## Results
The results were not statistically significant, so the null hypothesis, that anthrophony does not have a relationship with the temporal structure of bird vocalizations at the study sites, could not be disregarded.

## Example Output
The method outputs the P-values for each histograms as well as a graph of the actual histograms and their envelopes as shown below.
* TODO change image.
![Example output](Img/Turdus_merula_Eurasian_Blackbird-Road_Vehicles.png)
Global p-value for Turdus merula_Eurasian Blackbird - Road_Vehicles: 0.0769

Deviations from the null envelope represent where the histograms is more extreme than would be expected given the null simulations. However, this is only valid for where the p-value for GET is significant, by default, the plots use p=0.05.

## Limitations
* As noted earlier, we assume that the swapping simulations are interchangeable; however, it is possible that location, habitat, weather, day of the week, and other factors may impact vocalization and noise patterns, thereby conflicting with our assumption. The weighting of the histograms by the number of noise/bird events partially mitigates this, but it could be further mitigated by identifying such factors and only swapping between recordings with similar factors.
* A 3-second window for bin sizes was used, motivated by BirdNET 2.4's 3-second window. BirdNET 3 would allow for higher temporal resolution; however, if all bins are resized to 1 second or less, this will increase the number of histograms bins with the same number of detections, leading to more ties, which are broken using a random jitter. The jitter wasn't found to have a major impact in this demonstration, but could become severe as more ties occur. This could be resolved by using the increased resolution to create a "during" bin, and either use the same 3-second bins thereafter, or further cluster times into some definition of "soon after" "long after", etc., saving the high resolution for where it is most expected to be needed.
* Initially there was a large proportion of redwing detections, but inspection of the dataset revealed the data was taken during months when redwings are not expected to be present. This was resolved by adding week-of-year information into the BirdNET model, after which redwing detections no longer ranked in the top 10 species. Although this issue was fixed, it demonstrates how the quality of the results is highly dependent upon correct configuration of the models, that scrutiny of the data, and application of knowledge of species behavior are all crucial components of this kind of analysis.
* There are instances where BirdNET misclassified a car alarm with a blackbird call. This kind of error will cause systematic spurious correlation between biophony and anthrophony and is another strong argument for checking your raw data. 

## Execution
You can execute the code on colab.
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pouncingant/PETH-GET_bird_call_urban_noise/blob/main/urban_bird_noise_peth_get.ipynb)
It is recommended that you generate an authentication token on Zenodo and register it in the colab secrets to ensure smooth downloading of the BirdNET model and dataset.  
