# Speech Recognition: From Sound to Text

**Parisa Mohammadi** · [Course on Prutor](https://prutor.ai/courses/86?overview=1) · 9 modules · 49 notebooks

*How does a speech recogniser find the words in a recording when there are no clear pauses between them?*

I started by looking at short pieces of speech and how their frequencies change over time. I then explored how different models match sounds to words, from hidden Markov models to end-to-end systems that transcribe speech as it arrives.

## Course notebooks

Select a module title to browse its folder or a topic to open the notebook.

### [01 · Speech Recognition Basics](ASR_01_Foundations/)

1. [Speech Recognition as a Problem](ASR_01_Foundations/01_01_Speech_Recognition_as_a_Problem.ipynb)
2. [Sound as Numbers](ASR_01_Foundations/01_02_Sound_as_Numbers.ipynb)
3. [The Parts of a Recogniser](ASR_01_Foundations/01_03_The_Parts_of_a_Recogniser.ipynb)
4. [Word Error Rate](ASR_01_Foundations/01_04_Word_Error_Rate.ipynb)
5. [Building a Simple Speech Recogniser](ASR_01_Foundations/01_05_A_Toy_Recogniser_End_to_End.ipynb)
6. [From Pipelines to End-to-End Models](ASR_01_Foundations/01_06_From_Pipelines_to_End_to_End_Models.ipynb)

### [02 · Speech Signals and Features](ASR_02_Speech_Features/)

1. [How Speech Is Produced](ASR_02_Speech_Features/02_01_How_Speech_Is_Produced.ipynb)
2. [Frames and Windows](ASR_02_Speech_Features/02_02_Frames_and_Windows.ipynb)
3. [The Spectrum and the Spectrogram](ASR_02_Speech_Features/02_03_The_Spectrum_and_the_Spectrogram.ipynb)
4. [The Mel Scale and Filterbanks](ASR_02_Speech_Features/02_04_The_Mel_Scale_and_Filterbanks.ipynb)
5. [The Cepstrum and MFCCs](ASR_02_Speech_Features/02_05_The_Cepstrum_and_MFCCs.ipynb)
6. [Deltas, Normalisation and Augmentation](ASR_02_Speech_Features/02_06_Deltas_Normalisation_and_Augmentation.ipynb)

### [03 · Hidden Markov Models for Speech](ASR_03_Hidden_Markov_Models/)

1. [Phones and the Pronunciation Lexicon](ASR_03_Hidden_Markov_Models/03_01_Phones_and_the_Pronunciation_Lexicon.ipynb)
2. [Template Matching with Dynamic Time Warping](ASR_03_Hidden_Markov_Models/03_02_Template_Matching_with_Dynamic_Time_Warping.ipynb)
3. [A Hidden Markov Model for a Phone](ASR_03_Hidden_Markov_Models/03_03_A_Hidden_Markov_Model_for_a_Phone.ipynb)
4. [The Forward Algorithm for Speech](ASR_03_Hidden_Markov_Models/03_04_The_Forward_Algorithm_for_Speech.ipynb)
5. [Viterbi and Forced Alignment](ASR_03_Hidden_Markov_Models/03_05_Viterbi_and_Forced_Alignment.ipynb)
6. [Gaussian Mixtures and EM Training](ASR_03_Hidden_Markov_Models/03_06_Gaussian_Mixtures_and_EM_Training.ipynb)

### [04 · Context-Dependent Acoustic Models](ASR_04_Acoustic_Modelling/)

1. [Coarticulation and Triphones](ASR_04_Acoustic_Modelling/04_01_Coarticulation_and_Triphones.ipynb)
2. [Tying States with Decision Trees](ASR_04_Acoustic_Modelling/04_02_Tying_States_with_Decision_Trees.ipynb)
3. [Training a Context-Dependent Acoustic Model](ASR_04_Acoustic_Modelling/04_03_The_Training_Recipe.ipynb)
4. [Discriminative Training](ASR_04_Acoustic_Modelling/04_04_Discriminative_Training.ipynb)
5. [Speaker Adaptation](ASR_04_Acoustic_Modelling/04_05_Speaker_Adaptation.ipynb)

### [05 · Language Models and Decoding](ASR_05_Language_and_Decoding/)

1. [Language Models in a Recogniser](ASR_05_Language_and_Decoding/05_01_Language_Models_in_a_Recogniser.ipynb)
2. [Neural Language Models and Rescoring](ASR_05_Language_and_Decoding/05_02_Neural_Language_Models_and_Rescoring.ipynb)
3. [Weighted Finite-State Transducers](ASR_05_Language_and_Decoding/05_03_Weighted_Finite_State_Transducers.ipynb)
4. [Composing the Lexicon and the Grammar](ASR_05_Language_and_Decoding/05_04_Composing_the_Lexicon_and_the_Grammar.ipynb)
5. [Beam Search and Lattices](ASR_05_Language_and_Decoding/05_05_Beam_Search_and_Lattices.ipynb)

### [06 · Neural Acoustic Models](ASR_06_Neural_Acoustics/)

1. [Hybrid Neural-HMM Systems](ASR_06_Neural_Acoustics/06_01_Hybrid_Neural_HMM_Systems.ipynb)
2. [Frame Classification with a Network](ASR_06_Neural_Acoustics/06_02_Frame_Classification_with_a_Network.ipynb)
3. [Convolutions over Time and Frequency](ASR_06_Neural_Acoustics/06_03_Convolutions_over_Time_and_Frequency.ipynb)
4. [Recurrent Acoustic Models](ASR_06_Neural_Acoustics/06_04_Recurrent_Acoustic_Models.ipynb)
5. [Sequence-Level Training of Hybrid Models](ASR_06_Neural_Acoustics/06_05_Sequence_Level_Training_of_Hybrid_Models.ipynb)

### [07 · End-to-End Recognition with CTC and Transducers](ASR_07_CTC_and_Transducers/)

1. [Why Use End-to-End Recognition?](ASR_07_CTC_and_Transducers/07_01_Why_End_to_End.ipynb)
2. [Connectionist Temporal Classification (CTC) and the Blank Symbol](ASR_07_CTC_and_Transducers/07_02_CTC_Alignments_and_the_Blank.ipynb)
3. [The CTC Loss](ASR_07_CTC_and_Transducers/07_03_The_CTC_Loss.ipynb)
4. [Decoding CTC Outputs](ASR_07_CTC_and_Transducers/07_04_Decoding_CTC_Outputs.ipynb)
5. [The RNN Transducer](ASR_07_CTC_and_Transducers/07_05_The_RNN_Transducer.ipynb)
6. [Streaming Recognition](ASR_07_CTC_and_Transducers/07_06_Streaming_Recognition.ipynb)

### [08 · Attention and Self-Supervised Learning](ASR_08_Attention_and_Self_Supervision/)

1. [Attention Encoder-Decoders for Speech](ASR_08_Attention_and_Self_Supervision/08_01_Attention_Encoder_Decoders_for_Speech.ipynb)
2. [Transformer and Conformer Encoders](ASR_08_Attention_and_Self_Supervision/08_02_Transformer_and_Conformer_Encoders.ipynb)
3. [Self-Supervised Speech Representations](ASR_08_Attention_and_Self_Supervision/08_03_Self_Supervised_Speech_Representations.ipynb)
4. [Large Weakly Supervised Models](ASR_08_Attention_and_Self_Supervision/08_04_Large_Weakly_Supervised_Models.ipynb)
5. [Combining End-to-End Models with Language Models](ASR_08_Attention_and_Self_Supervision/08_05_Combining_End_to_End_Models_with_Language_Models.ipynb)

### [09 · Multilingual Speech Recognition and Speech Synthesis](ASR_09_Multilingual_and_Synthesis/)

1. [Multilingual Recognition](ASR_09_Multilingual_and_Synthesis/09_01_Multilingual_Recognition.ipynb)
2. [Low-Resource Recognition](ASR_09_Multilingual_and_Synthesis/09_02_Low_Resource_Recognition.ipynb)
3. [Code-Switching and Indian Languages](ASR_09_Multilingual_and_Synthesis/09_03_Code_Switching_and_Indian_Languages.ipynb)
4. [Speech Synthesis](ASR_09_Multilingual_and_Synthesis/09_04_Speech_Synthesis.ipynb)
5. [Evaluating and Deploying a Recogniser](ASR_09_Multilingual_and_Synthesis/09_05_Evaluating_and_Deploying_a_Recogniser.ipynb)

---

Each notebook links to the original lesson on Prutor. Run the cells in order. To try your own example, change `sample_input` in the worked exercise.
