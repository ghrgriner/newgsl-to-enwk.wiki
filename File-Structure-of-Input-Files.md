# input/lang_names_to_code.txt

This file maps combinations of names (up to three hierarchical levels) from translation table entries to `lang_code` and `lang_desc`.
Translation completion analysis for the new-GSL and _Deutsch im Blick_ vocabulary lists are limited to those with `lang_code` not empty.
If a combination is not present in this table, the `lang_code` and `lang_desc` will be set to blank (and hence omitted from the analyses just mentioned). This table can be changed by the user to control which languages are selected. The default table provided in the repository is described [below](#Default-table) after the field listing. The fields in this table are:

* **lang_name1** - `en_long_trans.lang_name_b1` with the leading bullet '* ' removed

* **lang_name2** - `en_long_trans.lang_name_b2` with the leading text '*: ' removed

* **lang_name3** - `en_long_trans.lang_name_b3` with the leading text '*:: ' removed

* **lang_code** - language code that will be used as portion of variable names in tables that have translation availability as columns by language (e.g., `en_sel_wide_trans.txt`)

* **lang_desc** - Description used as label of this language in tables and figures. Note that in the panel plots showing translation completion by language, a ':' in this is replaced with a newline when creating the subplot title.

Users who modify this table should use caution if using the same `lang_code` on multiple rows. This may not have
the intended effect, as translation table entries where the `lang_code` is duplicated are removed before analysis.
Users would want to change this code (e.g., to remove duplicates but prioritize keeping a duplicate with the translation
completed). This de-duplicated file is also used to make `output/intermediate/tr_lang_sense_newgsl.txt`, so users who want
the duplicate values there would also have to rework how that file is made.

## Default table

The default table contains combinations of `lang_name1` - `lang_name3` with at
least one translation for an English entry on at least 150 pages as of the July 2026 dump.
We used the [Wiktionary list of languages csv file (downloaded 28 August 2026)](https://en.wiktionary.org/w/index.php?title=Wiktionary:List_of_languages,_csv_format&oldid=89282371) to select
`lang_code` and `lang_desc` that are meant
to match the code used for the language/variety used in Wiktionary (when
applicable). To do this, we looked for matches in the csv list of languages.
We considered matches to be the following:
   (1) `lang_name1` matched `lang_name` in the csv fle and `lang_name2` and
       `lang_name3` were blank
   (2) `lang_name2` matched `lang_name` in the csv file and `lang_name3` was
        blank
For matches, we set `lang_code` to `code` from the csv file and `lang_desc` to
`lang_name` from the csv file. If no match was found, we enter the code
used in `input/override_lang_code.txt`. We also used this override file to
reassign codes when 'Arabic' or 'Latin' was the text matched in the
`lang_name2` position, since these typically refer to the script and not
the language. 

There are two types of codes in this override file:

(i) `lang_code` does not contain '\_'. These matches the code in:
       https://en.wiktionary.org/wiki/Wiktionary:List_of_languages/special#Etymology-only_languages (29 Aug 2026)

(ii) `lang_code` contains '\_' and the letter after the underscore is
       capitalized. These codes are of the form '[lang]\_[Script]'. We use the
       script codes as listed in:
       https://en.wiktionary.org/wiki/Wiktionary:List_of_languages

When `lang_code` was used from the override file, the `lang_desc` used was
`lang_name1 + ': ' + lang_name2`.

Note that we use this `lang_code` in our programs to provide a short
language/variant identifier in variable names. For convenience and to avoid
confusion was have attempted to use the codes used in Wiktionary for other
purposes (e.g., as the first parameter of the '{{t}}' template). However,
users who intend to edit Wiktionary pages should double-check the code we have
selected is correct before editing. Note that a code of type (ii) as a single string is
our construction and should probably not ever be used in its entirety when
editing Wiktionary, but it's possible the token before '_' is the correct code
to use.

# input/override_lang_code.txt

This stores combinations of `lang_name1` - `lang_name3` for which we overrode
the algorithm described in the [previous section](#Default-table). Users should
not change this table, as it's not used by any of the programs. It's simply
provided for documentation purposes.

# input/not_lang_names.txt

This stores combinations of `lang_name1` and `lang_name2` that are excluded
when reporting translation counts for all `lang_name1` - `lang_name3`
combinations using the population of all Wiktionary pages. The typical reason
is that `lang_name2` is used to give a sense rather than a language. Note that
records with blank `lang_name1` and non-blank `lang_name2` are also excluded
from the analysis but are not listed in this table. The same is true for records with blank
`lang_name1` and blank `lang_name2`.
