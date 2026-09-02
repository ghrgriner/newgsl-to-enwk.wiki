Readers who are not familiar with how Wiktionary and its pages are organized should read the [Wiktionary Background](Wiktionary-Background) page.

We provide translation completion statistics for three vocabulary lists (sources). Depending on the source, we provide the statistics for either all languages or a subset of languages.

# Vocabulary Source 1: Wiktionary

The first vocabulary list used was all English-language entries in Wiktionary. Note that many English-language entries (such as inflectional forms) by design do not have translation tables, so in practice the list analyzed was English-language entries with translation tables. We did not attempt to assess whether a page should or should not have a translation table. 

# Vocabulary Source 2: New General Services List (Brezina and Gablasova)

The second vocabulary list used was the New General Services List (new-GSL) (Brezina and Gablasova, 2013). This is a list of words along with word classes (which we refer to as parts of speech) and a frequency rank (among the words in the list). However, senses for the words are not provided. We mapped each word to the Wiktionary page that should have the translations. That is, we first checked the page for the word as given in the new-GSL and checked the matching part of speech section (see [Output File Structure](File-Structure-of-Output-Files#decknewgsl_decktxt) for details). If the translation table existed in the section with translations, we used it. If not, we checked to see if the page was a spelling variant or plural form or had a translation table that referred the user to a synonym and if so, we used that page instead.

Our aim was to create a file that was one record per new-GSL word and part of speech. This gives a slightly larger list than the original new-GSL since the new-GSL sometimes has multiple part of speeches of the same line for a word. However, for a small number of new-GSL + part-of-speech combinations we have multiple lines in our file per combination because different senses in the translation table referred to different translation table pages.

# Vocabulary Source 3: _Deutsch im Blick_ and _Grimm Grammar_ (first-year German textbook and grammar)

The third vocabulary list used was the English translations used for the open-source first-year German textbook _Deutsch im Blick_ and its companion grammar _Grimm Grammar_. Note that we do track whether words are introduced in the textbook or grammar or both, but this isn't considered in our analysis here and for brevity we use '_Deutsch im Blick_ list' to refer to words from both sources. This list contained both words and phrases. For each list entry, we selected one or a few senses from Wiktionary. These senses were often uniquely defined or at least restricted by the German translation and/or the context in which the word was presented. For example, the word 'blue' is presented in Chapter 1 in a section titled 'The colors' so we chose the sense for the color and not the sense meaning, for example, 'sad'. The German translation is also used in this example, as the lack of article or capitalization makes it clear that the adjective should be matched as opposed to the noun. For words were there was not a clearly matching sense, we selected what we felt would be most appropriate for first-year learners.

We identified a small number of words in the _Deutsch im Blick_ vocabulary list as 'German-specific vocabulary'. These are words and phrases that we consider to be included in the vocabulary list because they are important for studying German but would probably not be in a first-year course for another language. Note that we did not designate country names, nationalities, geographical features, or holidays as 'German-specific vocabulary'. All other words and phrases we designate as 'core vocabulary'. This analysis is limited to the 'core vocabulary'.

In some cases, a phrase was in the vocabulary list but not in Wiktionary, but an important word from the phrase was in Wiktionary. In such cases, we marked the mapping as a partial match and assessed the presence of translations in the partial match. For example, the phrase 'do yoga' is not in Wiktionary, but 'yoga' is. Plurals were handled similarly and for reporting purposes we include them we report 'matching or partially matching' if the translation exists on the singular form.

Note that although we describe here the methods for analyzing the Deutsch im Blick vocabulary list, the analysis was conducted in the [deutsch-im-blick](https://github.com/ghrgriner/deutsch-im-blick) repository and the resulting counts imported to this one for presentation.

# Languages Analyzed

When analyzing translation completeness for all English-language entries in Wiktionary, we considered all languages entered in Wiktionary translation tables. Wiktionary translation tables allow names to be presented in a hierarchical / indented manner, and we considered all combinations of the first three levels of the hierarchy.

When analyzing the new-GSL and _Deutsch im Blick_ vocabulary, we selected for reporting languages the languages that were used for translations on at least 150 pages in English-language entries across Wiktionary.

# Statistical Analysis

For the analyzed languages in a translation table entry, we considered a translation to be completed when the text was not blank and did not contain the string 't-needed'. In particular, we considered the translation complete even when the templates 'no equivalent translation' or 'not used' were entered.

For English-language entries in Wikipedia, we report the number of translations by language, the total number of translations summed across all languages, the number of translation table entries with at least one translation, and the number of pages with at least one translation.

When calculating translation completion proportion for the new-GSL and _Deutsch im Blick_, we exclude from the denominator list items that do not have translation table entries and are likely not eligible for Wiktionary pages or translations due to their meaning being 'sum of parts'. We also exclude from the denominator list items where we have assigned a matching page, part of speech, and/or sense, but the match no longer exists. (This can occur if we run the translation completion analysis on translations extracted from a new
monthly dump file without reassigning the match. This is something we might due in the future as reassigning the match each month seems like overkill.)

For the new-GSL, we report for each language the number of list entries where at least one matching  translation table entry has a translation, where the matching is by part of speech. We report the number and percentage overall and then stratified by frequency quintile.

For _Deutsch im Blick_, we report for each language the number of list entries where all matching or partially matching translation table entries have a translation, where the matching is by sense. We report the number and percentage overall. Frequency information was not provided with the list, so we do not stratify by frequency quintile.
