This page will be completed with additional documentation on the various model/prediction engines, and their behaviour.

Trie model:

MLE model: 
This model trains on the files imputed to it by creating a dictionary that maps each pair of word bigrams to their count. Next it extracts the previous word based on the current cursor. Finally, it predicts the most likely next word by using maximum likelihood estimation, calculated by (bigram count + 1) / (previous word count + vocab count). This model uses Laplace smoothing and returns the top 3 next words based on which had the highest probability. 

Combination model:
This model combines the Trie and MLE models into one. It first trains on mass files to populate the Trie and MLE data structures. When utilized, this model will predict an autocompletion using the Trie model and whenever a space is entered, signaling a word is finished, it switches to the MLE model which will predict the next word. See details of these models above. 

Transformer model: