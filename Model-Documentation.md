### Trie Model

The trie model was the very first modeling attempt and thus the basis for future iteration in our modeling efforts. Tries are general search tree data structures that are used for efficiently looking up elements of a set. Specifically, in our application of the trie model, these set elements are strings and links between nodes in the underlying tree are defined by individual characters.

To train the trie model, we start by splitting a file of code into individual tokens. These tokens are then loaded into the trie by doing a depth-wise insertion of each character in each parsed token. At inference time, we can then determine the most likely subsequent character sequence for a new token prefix by performing an iterative depth-first search through our trained Trie model on the token prefix's individual characters.

This method is an ideal starting point because it allows us to test both general training of the model, as well as the benefits of fine-tuning. To this point, we can perform a general training of the Trie model on a lexicon of reserved Python terms, popular variable names, and references in the current file -- then, we can explore the benefits of fine-tuning by continuing to train the Trie model on an entire user repository. We've found that even with this very naive model, this fine-tuning approach provides useful autocomplete recommendations based on token patterns defined in other files in the repository. Given how naive this initial attempt is, there are nonetheless many drawbacks. First, the model isn't space-efficient. While inference will always run in `O(log n)` time with respect to the average token length `n`, the size of Trie will scale linearly with respect to amount of inputted training data. Second, the Trie inference and training don't generalize to multi-token predictions. One of the most useful applications of the code autocomplete system is the ability to provide long sequences of scaffolding code that includes more complicated patterns than the Trie model can handle. These two points will be areas of focused improvement in next iterations of the models.

### MLE Model

This model trains on the files imputed to it by creating a dictionary that maps each pair of word bigrams to their count. Next it extracts the previous word based on the current cursor. Finally, it predicts the most likely next word by using maximum likelihood estimation, calculated by (bigram count + 1) / (previous word count + vocab count). This model uses Laplace smoothing and returns the top 3 next words based on which had the highest probability. 

### Combination Model

This model combines the Trie and MLE models into one. It first trains on mass files to populate the Trie and MLE data structures. When utilized, this model will predict an autocompletion using the Trie model and whenever a space is entered, signaling a word is finished, it switches to the MLE model which will predict the next word.

### Transformer Model