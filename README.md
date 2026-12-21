# PETH-GET Audio Event Correlation Testing
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pouncingant/PETH-GET_bird_call_urban_noise/blob/main/urban_bird_noise_peth_get.ipynb)

This notebook demonstrates the use of peri-event temporal histograms (PETH) leveraging the global envelop test (GET) to determine whether biophony and anthrophony events are related. First it downloads the CitySounds2017train dataset, which contains over 1000 1-minute recordings from around London. Next, it passes the audio files through the AI models BirdNET 2.4 and YAMNet to generate bird call annotations and general annotations. Histograms are then generated to determine how much time elapsed after a specific type of noise event before a bird call of a specific species occurring. Finally, the histograms are tested using GET to obtain the p-values using a set of 1000 null simulations, where audio files are swapped, thereby destroying any event-response relationships.


