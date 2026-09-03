# Summary

This documents files in the `output` directory. Note that the files in the `intermediate` subdirectory are not uploaded to the 
repository, but they will be generated if users run `run_extract_all.py` and/or `run_trans_stats_newgsl.py` and therefore
we provide documentation here.

| Subdirectory of output/ | File name | Description |
| :----------             | :------   | :--------   |
| deck | [newgsl_deck.txt](#decknewgsl_decktxt) | Words from the New General Serivces List (new-GSL) (Brezina and Gablasova, 2013)  and modifications made for this analysis. Words are often separate different entries in the new-GSL for different word classes. For cases where multiple new-GSL word classes are on a single entry, we split the entry into multiple rows. |
| intermediate | [en_long_trans.txt](#intermediateen_long_transtxt) | Translation table entries for all Wiktionary pages with English-language entries. Translations are provided in a 'long' format for all languages. |
| intermediate | [en_long_pages.txt](#intermediateen_long_pagestxt) | This is the page, revision, and timestamp for all Wiktionary pages with English-language entries. |
| intermediate | [en_sel_wide_trans.txt](#intermediateen_sel_wide_transtxt) | Translation table entries for all Wiktionary pages with English-language entries. Translations are provided in a 'wide' format for selected languages. |
| intermediate | [tr_avail_by_note_newgsl.txt](#translationstr_avail_by_note_newgsltxt) | One record per note per translation table entry with Y/N indicator for each language whether a translation is available | 
| intermediate | [tr_lang_sense_newgsl.txt](#intermediatetr_lang_sense_newgsltxt) | The same records and fields as `tr_avail_by_note_newgsl.txt` but also with translation, the line containing the `transtop` template, and a count of the number of languages with a translation. | 
| translations | [tr_stats_newgsl.txt](#translationstr_stats_newgsltxt) | One record per language with percentage of translations completed (limited to core vocabulary) |
| translations | [count_en_tr_all_langs.txt](#translationscount_en_tr_all_langstxt) | Number of entries with translation completed and not completed for the languages listed in translation table entries. Table is grouped by `lang_name1` - `lang_name3`. |
| intermediate | [count_en_tr_sel_langs.txt](#intermediatecount_en_tr_sel_langstxt) | Number of entries with translation completed and not completed for selected languages. Table is grouped by `lang_code` (or equivalently, `lang_desc`). |
| translations | [tr_revisions.txt](#translationstr_revisionstxt) | Revision ids of pages with translation records where `has_trans == 'Y'` |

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

# intermediate/en_long_trans.txt
This contains the translations extracted in 'long' format. That is, each language in a translation table entry is a record. (In contrast, the `en_sel_wide_trans.txt` is in 'wide' format, where the translations for different languages are different columns.)

* **page**: page name

* **eeseq**: English entry sequence number. This is a number starting at 1 that increments each time an English entry is extracted. It's created for the purpose of ensuring the output translation file pages are ordered as in the dump/export file.

* **tteseq**: translation table entry sequence number. This is a number starting at 1 for each page that increments for each translation table entry that's processed. This is blank if the page has no translation table entries.

* **transtop_line**: the full line in the wikitext with the template that defines the start of the translation table entry. These are identified by selecting
   lines that start with '{{trans-top' (but not '{{trans-see' or '{{checktrans-top').

* **h3**: level three heading that the translation table entry is contained in

* **h4**: level four heading that the translation table entry is contained in

* **lang_name_b1**: First-level header (including the language name and
                bullet) within one section of a translation table. These
                are from lines formatted as '* [LANGUAGE NAME]:', but the
                ':' is not included in the output. In cases where the
                headings are hiearchical / indented, this value is stored
                and repeated on the file records that give the later
                headings. For example, for Serbo-Croatian, there will be
                one row with `lang_name_b1 == '* Serbo-Croatian'` and
                `trans` empty, and then a row with
                `lang_name_b1 == '* Serbo-Croatian'` and
                `lang_name_b2 == '*: Cyrillic'` with `trans` populated, and
                then a row with
                `lang_name_b1 == '* Serbo-Croatian'` and
                `lang_name_b2 == '*: Latin'` with `trans` populated.
                Note that this field is simply any text starting
                with '* ' until a colon. We do not check here whether the
                text actually contains a language name. Finally, we performed a bit
                of data cleaning / recoding in the program to account for a few common
                data entry / formatting errors. See `_clean_line` function in
                `extract_enwk_tr_long.py` for corrections made.

* **lang_name_b2**: Second-level header within one section of a
                translation table. These are from lines formatted as
                '*: [LANGUAGE NAME]:'.

* **lang_name_b3**: Second-level header within one section of a
                translation table. These are from lines formatted as
                '*:: [LANGUAGE NAME]:'.

* **has_trans**: A Y/N indicator whether the translation is available. 'Y' is used when `trans` is not empty and does not contain 't-needed'.

* **trans**: The translation, if available. This is all the text that is to the right of the colon after the [LANGUAGE NAME] in the heading. This may be blank. For example, some first-level headings never have translations, they serve only to organize the second-level headings.

# intermediate/en_long_pages.txt
This is the page, revision, and timestamp for all pages with English-language entries in the dump file. The fields are `page`, `revision`, and `timestamp`.

# intermediate/en_sel_wide_trans.txt

This has translation table entries for all pages with English-language entries in the dump file. Translations are provided in a 'wide' format for selected languages. The fields are a subset of those in [en_long_trans.txt](#intermediateen_long_transtxt), except for the variables named `tr_enwk_[lang]`.

* **page**: from `en_long_trans.txt`

* **tteseq**: from `en_long_trans.txt`

* **h3**: from `en_long_trans.txt`

* **h4**: from `en_long_trans.txt`

* **h5**: from `en_long_trans.txt`

* **enwk_part_of_speech**: This is the part of speech the translation table / translation table entry occurs in. It's obtained by searching the `h3`, `h4`, and `h5` fields for values that we consider parts of speech. These are currently: 
{'Adjective','Adverb','Noun','Verb','Conjunction',
    'Contraction','Derived terms','Determiner','Interjection','Article',
    'Number','Numeral','Phrase','Prefix','Preposition','Prepositional phrase',
   'Pronoun','Proper noun','Suffix','Particle','Punctuation mark','Postposition',
   'Proverb','Interfix'}.

* **transtop_line** - from `en_long_trans.txt`

* **trans_count** - number of translations for the entry where a translation is available for top-level language code. That is, for each `page` by `tteseq` combination, it counts the entries in `en_long_trans.txt` where `has_trans == 'Y'`.

* **tr_enwk_[lang_code]**: the variables contain the value of the `trans` field from `en_long_trans.txt` for selected languages. The bullets are removed from `lang_name_b1` and `lang_name_b2` and the `lang_code` is looked up in `input/lang_names_to_code.txt`. These columns are ordered alphabetically.

# intermediate/tr_avail_by_note_newgsl.txt

This table is one record per note (`word_id`) per translation table entry. Translation table entries are kept if `enwk_part_of_speech == newgsl_deck.enwk_pos` or `newgsl_deck.enwk_pos == ''`. 

* **word_id** - `newgsl_deck.word_id` 

* **page** -  `newgsl_deck.page (TBD: need to add)

* **enwk_part_of_speech** - see `en_sel_wide_trans.enwk_part_of_speech`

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

# translations/count_en_tr_all_langs.txt

This table reports the number of entries with translation completed and not completed 
for the languages listed in translation table entries.
It summarizes the translations in `en_long_trans.txt`. It is a summary of the `has_trans`
field by the language names `lang_name_b1` - `lang_name_b3`.

Before counting, records with empty `lang_name1` and `lang_name2` are deleted. There
are a lot of these records for pages with no translation table (e.g., inflections, etc.).
Records with empty `lang_name1` but populated `lang_name_b2` are also deleted. There are
currently only a small number of these. Finally, a few other rows were deleted where
the `lang_name1` and `lang_name2` values did not look like language names. The file
`input/not_lang_names.txt` stores the values we searched for.

* **lang_name1** - `en_long_trans.lang_name_b1` with the leading bullet '* ' removed

* **lang_name2** - `en_long_trans.lang_name_b2` with '*: ' removed

* **lang_name3** - `en_long_trans.lang_name_b3` with '*:: ' removed

* **lang_code** - from `lang_names_to_code.txt` for the given `lang_name1` - `lang_name3`

* **lang_desc** - from `lang_names_to_code.txt` for the given `lang_name1` - `lang_name3`

* **n_page_w_tr** - Counts pages where `has_trans == 'Y'` for at least one translation table entry

* **n_tte_w_tr** - Counts records where `has_trans == 'Y'`

* **n_tte_wo_tr** - Counts records where `has_trans == 'N'`. We include this in the table
                    as it's a useful proxy for which language names are often used
                    to organize subheadings, since we think it's uncommon otherwise for
                    the translation to otherwise be blank, and we suspect `{{t-needed}}` template use
                    is rare. Note that this only counts the times the
                    language appears in a translation table entry without a translation.
                    There will be many more times the language doesn't appear in the translation
                    table entry at all.

* **n_tte_icho_w_tr** - For top-level records (e.g., where `lang_name2` and `lang_name3` are empty), 
                    this counts entries for which there is a translation for the language or any of
                    its child languages (languages indented below it). For non top-level records, this
                    is blank. The `icho` piece in the name is short for 'include children (once)'
                    since we add at most 1 per entry even if multiple children have translations.

# intermediate/count_en_tr_sel_langs.txt

This is the same data as in `count_en_tr_all_langs.txt`, except the aggregation is by `lang_code`
(or equivalently, `lang_desc`). Therefore, `lang_name1` - `lang_name3` are not in the output file.
The variable `n_tte_icho_w_tr` is also omitted from the output file. We have not thought about whether
it makes sense for this level of aggregation.

# translations/tr_revisions.txt

This has a single column, `revision`. The table contains the revision ids for all translations
where the translation was present. That is, for `en_long_trans.txt` records where `has_trans == 'Y'`,
this is the `revision` from `intermediate/en_long_pages.txt` for the page. This might be useful
for users who want to (attempt to) recreate an analysis using a later dump or export file.