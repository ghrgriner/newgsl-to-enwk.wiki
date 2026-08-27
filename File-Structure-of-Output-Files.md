# Summary

This documents files in the `output` directory. Note that the files in the `intermediate` subdirectory are not uploaded to the 
repository, but they will be generated if users run `run_extract_all.py` and/or `run_trans_stats_newgsl.py` and therefore
we provide documentation here.

| Subdirectory of output/ | File name | Description |
| :----------             | :------   | :--------   |
| deck | [newgsl_deck.txt](#decknewgsl_decktxt) | Words from the New General Serivces List (new-GSL) (Brezina and Gablasova, 2013)  and modifications made for this analysis. Words are often separate different entries in the new-GSL for different word classes. For cases where multiple new-GSL word classes are on a single entry, we split the entry into multiple rows. |
| intermediate | [en_sel_wide_trans_fl.txt](#intermediateen_sel_wide_trans_fltxt) | Translation table entries for all Wiktionary pages with English-language entries. Translations are provided in a 'wide' format for selected languages. |
| intermediate | [en_sel_wide_trans.txt](#intermediateen_sel_wide_transtxt) | (Deprecated) translation table entries for all Wiktionary pages with English-language entries. Translations are provided in a 'wide' format for selected languages. This is now replaced by `en_sel_wide_trans_fl.txt`. |
| intermediate | [tr_avail_by_note_newgsl.txt](#translationstr_avail_by_note_newgsltxt) | One record per note with Y/N indicator for each language whether a translation is available | 
| intermediate | [tr_lang_sense_newgsl.txt](#intermediatetr_lang_sense_newgsltxt) | The same records and fields as `tr_avail_by_note_newgsl.txt` but also with translation, the line containing the `transtop` template, and a count of the number of languages with a translation. | 
| translations | [tr_stats_newgsl.txt](#translationstr_stats_newgsltxt) | One record per language with percentage of translations completed (limited to core vocabulary) |

# deck/newgsl_deck.txt

This file contains entries from the New General Serivces List (new-GSL) (Brezina and Gablasova, 2013) and derivations / modifications made for this analysis. Words are often separate different entries in the new-GSL for different word classes. For cases where multiple new-GSL word classes are listed on a single entry, we split the entry into multiple rows in this file. In rare cases, we add additional rows, if we need different `en_hw` values for a given `ngsl_line` + `ngsl_pos` combination.

* **word_id** - The unique key for the file, initially generated as `NBG_[newgsl_word]_[newgsl_pos]`. If this key is not unique, then `_[sseq]` is appended for `sseq > 1`.

* **newgsl_entry** - The entry from the new-GSL with all provided information and retaining the capitalization. Example: 'A LOT/LOTS (OF) (x, 369)'

* **newgsl_word** - This is `newgsl_entry` without the parenthesized information with the word class and frequency and with the capitalization standardized to match Wiktionary. We do retain other parenthesized or bracketed text, however (e.g., 'due (to)'). Mostly these capitalization corrections are as expected, but note that cardinal directions are set to 'north', 'south', 'east', 'west' even though Wiktionary has pages for 'North', 'South', etc. 

* **newgsl_pos** - The part of speech (word class) abbreviation extracted from the parenthesized information in each entry. Note that each part of speech is on a separate record in this file. For example, for the entry 'A LOT/LOTS (OF) (x, 369)', this has value 'x'.

* **enwk_pos** - The part of speech section header in Wiktionary corresponding to the abbreviation in `newgsl_pos`. See LICENSE.txt for details (TBD: copy here)

* **sseq** - A sequence number starting at 1 for each `newgsl_line` value.

* **en_hw** - The headword of the Wiktionary page that has translation information for the word in `newgsl_word`. See LICENSE.txt for details (TBD: copy here).

* **enwk_def** - Currently either '_NOSENSE' or '', where '_NOSENSE' indicates there is no translation table for the given `part_of_speech`. 

* **pos_diff** - 'Y' if the `enwk_pos` is not expected based on `ngsl_pos`. See LICENSE.txt for details. (TBD: copy here)

* **pos_comment** - A comment that sometimes provides more details when `pos_diff == 'Y'`. For example, there is a case where `newgsl_pos == 'n'` and `enwk_pos == 'Verb'` because the translation table with the noun translations is incorrectly in the verb section. This is explained in this field.

* **en_hw_diff** - 'Y' if `en_hw != newgsl_word` and '' otherwise

* **newgsl_file_rank** - Gives position in the new-GSL list. This is not the frequency rank. For example, entry 'A (x, 5)' has a value of 1.

* **newgsl_freq_rank** - Gives frequency rank provided in the new-GSL entry. For example, 'A (x, 5)' has a value of 5.

# intermediate/en_sel_wide_trans_fl.txt

This has translation table entries for all pages with English-language entries in the dump file. Translations are provided in a 'wide' format for selected languages.

* **page**: page name

* **h3**: level three heading

* **h4**: level four heading

* **transtop_line**: the line in the wikitext with the header of the translation table. In particular, it's any line that starts with `{{trans-top`.

* **tr_enwk_[lang]**: the final 300+ fields are one per language with the data from the translation table extracted. For each line in a translation table, we search for selected strings that are (should be) used to identify each language. See `src/selected_langs.py` for the list. The remainder of the line after the match is contained in this field. Leading / trailing whitespace is stripped and any tabs are converted to spaces.

# intermediate/en_sel_wide_trans.txt

This has the same structure as `intermediate/en_sel_wide_trans_fl.txt` and almost the same content. This content is deprecated. The difference is that this file is created by extracting the translations from Wiktionary in a 'wide' format for selected languages. The problem with this approach is we then realized we wanted to do some analyses on _all_ languages. Therefore, we created the new export file `intermediate/en_long_trans.txt`. We then derived the wide translation file (`en_sel_wide_trans_fl.txt`) from this new file for analysis.

# intermediate/en_long_trans.txt
This is the translations extracted in 'long' format. That is, each language in a translation table entry is a record. (In contrast, the `en_sel_wide_trans_fl.txt` is in 'wide' format, where the translations for different languages are different columns.)

* **page**: page name

* **eeseq**: English entry sequence number. This is a number starting at 1 that increments each time an English entry is extracted. It's created for the purpose of ensuring the output translation file pages are ordered as in the dump/export file.

* **tteseq**: translation table entry sequence number. This is a number starting at 1 for each page that increments for each translation table entry that's processed. This is blank if the page has no translation table entries.

* **transtop_line**: the full line in the wikitext with the template that defines the start of the translation table entry. These are identified by selecting
   lines that start with '{{trans-top' (but not '{{trans_see' or '{{check-trans').

* **h3**: level three heading that the translation table entry is contained in

* **h4**: level four heading that the translation table entry is contained in

* **lev1**: The first-level heading for the language. These are lines in the translation table that are formatted like '* [LANGUAGE NAME]:'.
            Note that this file contains separate rows for each first, second, and third-level heading. For the rows identifying the second-
            or third-level headings (i.e., rows where `lev2` or `lev3` are not empty), this will still be populated as the first-level
            heading the lower-level headings are nested under.

* **lev2**: The second-level heading for the language. These are lines in the translation table that are formatted like '*: [LANGUAGE NAME]:'.

* **lev3**: The third-level heading for the language. These are lines in the translation table that are formatted like '*:: [LANGUAGE NAME]:'.

* **has_trans**: A Y/N indicator whether the translation is available. 'Y' is used when `trans` is not empty and does not contain 't-needed'.

* **trans**: The translation, if available. This is all the text that is to the right of the colon after the [LANGUAGE NAME] in the heading. This may be blank. For example, some first-level headings never have translations, they serve only to organize the second-level headings.


# intermediate/tr_avail_by_note_newgsl.txt

TBD: update intro

* **word_id** - `newgsl_deck.word_id` 

* **page** -  `newgsl_deck.page (TBD: need to add)

* **enwk_part_of_speech** - `en_sel_wide_trans.enwk_part_of_speech`

* **tt_param1** - the first parameter of the `transtop` template (i.e., gloss for a sense) extracted
                  from the token(s) of `en_sel_wide_trans.transtop_line`

* **seq_in_param1** - `en_sel_wide_trans.seq_in_param1`

* **t_[lang]** - This bullet represents about ~300 fields, one for each language. Each field is Y/N,
                 with 'N' indicating the field in `en_sel_wide_trans.txt` is blank or contains `t-needed`
                 for at least one sense in `TBD_deck.enwk_def`. 'Y' otherwise.

# intermediate/tr_lang_sense_newgsl.txt

This has similar information as `tr_avail_by_note_newgsl.txt`, but the file structure differs and 
more variables are present. The first seven variables are the same as `trans_avail_by_note_newgsl.txt`.
The remaining variables are changed as follows:

* **lang** - The `t_[lang]` variables are not present and are replaced with `lang`, `lang_desc`, and `has_trans`.
             This file is one record per `note_id` per `lang`, rather than one record per `note_id`.
             `lang` is the language code, the same short string used in the `t_[lang]` variable names.

* **lang_desc** - Language description

* **has_trans** - A True/False indicator whether the translation is available. That is, it is the Y/N
                  values from the `t_[lang]` variables, but stored as True/False instead of Y/N.

* **trans_count** - counts the number of languages with a translation for the sense. Note that here we count the presence of a translation different than elsewhere. This counts lines in the translation table that start with '* ' (TBD: change to also count indented languages), contain ':' and are not blank after the first ':' and don't contain 't-needed'.

* **trans_header**: from `en_sel_wide_trans.txt`

* **translation**: the translation field for the language from `en_sel_wide_trans.txt`

# translations/tr_stats_newgsl.txt

This has one row per language. It summarizes `has_trans` for records in `intermediate/newgsl_trans_lang_sense.txt`. This means the percentage denominator is (TBD).

* **lang**: language code

* **lang_desc**: language description

* **denom**: denominator for percentage, i.e., newgsl_deck.txt notes. By definition,
  this is the same for all languages.

* **num**: number of records with `has_trans == True` for any records for the WORD_ID.

* **pct100str**:  num * 100 / denom, rounded to one decimal place

* **pct100**: num * 100 / denom, with no rounding