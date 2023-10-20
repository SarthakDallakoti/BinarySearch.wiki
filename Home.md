# Binary Search to Levenshtein distance

## Phase 1: Initial Spellcheck with Limited Dictionary

In the first phase, we started with a basic approach where our dictionary consisted of a limited set of words, primarily fruits. The goal was simple: a user would input a word, and the system would verify if the word was correctly spelled based on this small set. If the word wasn't found in the list, it was flagged as potentially misspelled.

## Phase 2: Suggestion Mechanism

Building upon the first phase, Phase 2 introduced a mechanism to not just flag misspellings but also provide suggestions for corrections. For instance, if a user input "graps," the system would identify the misspelling and suggest a more likely correct spelling like "grape." This phase primarily relied on the concept of the Levenshtein distance, a measure of similarity between two strings. The closer the strings, the smaller the distance. This enabled the system to offer the closest matches from the dictionary as suggestions.

## Phase 3: Expanded Dictionary and Testing

In this phase, we significantly expanded the scope of our dictionary. We transitioned from a simple list of words to an SQLite database containing a much larger collection of words. With this larger database, the system was able to cross-check user inputs against a more comprehensive dictionary and offer a wider range of suggestions. Furthermore, this phase introduced testing scripts to evaluate the performance and accuracy of the suggestion system. By comparing the system's output with expected results, we were able to identify areas of improvement and refine the algorithm for better accuracy.




