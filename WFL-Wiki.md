Please see below for a description of the table lemmas_wfr

## lemmas_wfr

The table contains word formation-based relations between input and output lemmas.

-	wfr_key
o	unique identification number of the word formation rule
-	o_id_lemma
o	id of the output lemma (see id_lemma in table “lemmario”)
-	i_id_lemma
o	id of the input lemma (see id_lemma in table “lemmario”)
-	i_ord
o	order of the input lemma in the output (used in case of compounding). Default value: 1
-	category
o	category of the word formation rule in terms of input PoS and output PoS. Format: PoSinput-To-PoSoutput (for derivation); PoS1+PoS2=PoSoutput (for compounding)
-	type
o	type of the word formation rule: Derivation (Suffix, Prefix, Conversion); Compounding
-	affix
o	name of the affix involved in the word formation rule
