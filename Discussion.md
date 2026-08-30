[under construction]

* Translation completion varies widely by language

* Within most languages, translation completeness is higher for more frequent words (TBD (?): perform statistical test)

* We assessed translation completion for high-frequency words. We could also count overall translations and see how they compare. Similarly, could see how strongly number of L2 entries and number of total translations is related to proportion of translations completed in high-frequency words.

* The two lists used have complementary features. Frequency information is available for the new-GSL and not for _Deutsch im Blick_. The _Deutsch im Blick_ list contains phrases and proper nouns, while the new-GSL is almost exclusively single words and proper nouns are excluded.

* Although frequency information is not available for the _Deutsch im Blick_ list, we could stratify the completion percentages by the chapter the word was introduced. However, we hypothesize this will be less strongly related to translation completeness than frequency.

* We could add completion percentages for common word categories, such as seasons, days of the week, numbers, prepositions, etc. It may be helpful that related words are often introduced in the same section in _Deutsch im Blick_, or we could simply create the categorizations manually.

* We used different definitions of translation completeness for the new-GSL and _Deutsch im Blick_, which precludes direct comparison of the results. In our opinion, the definition that limits consideration to selected senses is more important. We could analyze the _Deutsch im Blick_ data using the new-GSL definition and see if the difference is small.

* Related to the above, the 2500+ entries in the new-GSL list lead to about 12000 entries in the translation tables if we don't filter by sense. (TBD: add this to 'Results' page also). It would be therefore be useful to restrict the senses to the important senses. A potentially useful proxy for importance is the count of existing translations. Filtering by the maximum value or by values greater than some threshold is likely to select an important sense.

* The results were calculated using the July 2026 dump file. We have not yet assessed the best way to update the results monthly. Updating the results will be important if the purpose is to give users who want to add translations up-to-date information.

* Things would be a bit cleaner to make the analysis level for the new-GSL portion the initial new-GSL entry x part of speech combination. This only differs from the performed analysis by a single observation.

* For the 'preposition or conjunction' word class in new-GSL, we assigned each entry to one of the two categories. But there are some words (e.g., 'before', 'after') where both parts of speech are important. The question is: (a) leave it, (b) set both categories on some words, (c) set both categories on all words.

* Deltas from previous month would be nice to have in the table.

* The 7 words in the new-GSL that have no translation table should properly be in the denominator when calculating translation completeness. Excluding them was a holdover from the _Deutsch im Blick_ analysis where the majority of words with no translation table entry are phrases that are sum of parts, which should not be in the denominator (because such phrases are generally not added to Wiktionary, unless one of a few exceptions applies).