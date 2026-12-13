# Akṣara Editions

Sanskrit texts transcribed **letter by letter** from public-domain printed editions, with every step of the work open to checking, and free to use under CC BY 4.0.

*Akṣara* means both "letter" and "imperishable".

> न जायते म्रियते वा विपश्चिन् नायं कुतश्चिन् न बभूव कश्चित् ।\
> अजो नित्यः शाश्वतोऽयं पुराणो न हन्यते हन्यमाने शरीरे ॥
>
> na jāyate mriyate vā vipaścin nāyaṃ kutaścin na babhūva kaścit |\
> ajo nityaḥ śāśvato 'yaṃ purāṇo na hanyate hanyamāne śarīre ||
>
> *The knowing self is not born and does not die. It came from nowhere and became no one. Unborn, eternal, everlasting, ancient, it is not slain when the body is slain.*

> *These editions are dedicated to Śiva and Śakti, who answered me in a time of need when all I had to offer was a plea for help. To the sages who first taught these words, the gurus who passed them on, the scribes who copied them leaf by leaf, and the families, temples and libraries who kept them safe over the centuries, so that we may read them today. To my family, who gave me the time and space to do this work. And to those who have passed from this life into the next: not lost, only gone on ahead.*
>
> *May all who read them find the same grace.*

**By:** Cory Svensson, computer engineer and independent researcher. Contact: C.J.Svensson@proton.me. ORCID: https://orcid.org/0009-0007-1628-6065.

## The editions (version 0.9, public review drafts)

| Text | What it is | Printed source | Repository |
|---|---|---|---|
| Vijñānabhairava | traditionally 112 ways (dhāraṇās) of entering awareness, a Śaiva meditation classic | Kashmir Series of Texts and Studies VIII and IX (1918) | [vijnanabhairava-1918](https://github.com/CorySvensson/vijnanabhairava-1918) |
| Parātriṃśikā (root verses) | the root text Abhinavagupta commented on in the Vivṛti | KSTS XVIII (1918) | [paratrimsika-1918](https://github.com/CorySvensson/paratrimsika-1918) |
| Janmamaraṇavicāra of Bhaṭṭa Vāmadeva | an inquiry into birth and death | KSTS XIX (1918) | [janmamaranavicara-1918](https://github.com/CorySvensson/janmamaranavicara-1918) |
| Amaraughaśāsana, attributed to Gorakṣanātha | a Nātha yoga text | KSTS XX (1918) | [amaraughasasana-1918](https://github.com/CorySvensson/amaraughasasana-1918) |
| Tantravaṭadhānikā of Abhinavagupta | a short summary of the Tantrāloka | KSTS XXIV (1918) | [tantravatadhanika-1918](https://github.com/CorySvensson/tantravatadhanika-1918) |
| Kāmakalāvilāsa of Puṇyānanda (root verses) | a core Śrīvidyā text | KSTS XII (1918) | [kamakalavilasa-1918](https://github.com/CorySvensson/kamakalavilasa-1918) |
| Stavacintāmaṇi of Bhaṭṭa Nārāyaṇa (root verses) | a hymn to Śiva in 121 verses, commented on by Kṣemarāja | KSTS X (1918) | [stavacintamani-1918](https://github.com/CorySvensson/stavacintamani-1918) |
| Ṣaṭtriṃśattattvasandoha (root verses) | the thirty-six principles (tattvas) of Śaiva cosmology in 21 āryā verses, commented on by Rājānaka Ānanda | KSTS XIII (1918) | [sattrimsattattvasandoha-1918](https://github.com/CorySvensson/sattrimsattattvasandoha-1918) |
| Manuṣyālayacandrikā (ascribed to Nīlakaṇṭha) | the Kerala treatise on building houses: site, orientation, the vāstu grid, measures, proportions, roof, doors, wells | Trivandrum Sanskrit Series LVI (1917) | [manusyalayacandrika-1917](https://github.com/CorySvensson/manusyalayacandrika-1917) |

The eight Kashmir Series texts were edited by Mukunda Rāma Śāstrī (1860-1921, per the Deutsche Nationalbibliothek authority record GND 1130592227; the title pages spell the name Mukunda Rāma Shāstrī or Mukund Rām Shāstrī); the prints are in the public domain. The Manuṣyālayacandrikā was edited for the Trivandrum Sanskrit Series by T. Gaṇapati Śāstrī (died 1926); that print is in the public domain too.

## How they are made

- **Only the page images are used.** No existing e-text is copied or consulted while transcribing ("clean room"), so the result is free of other people's rights and can be released openly. Afterwards, for the Kashmir Series editions, other readings (an outside e-text, a machine OCR comparison, and for the Vijñānabhairava an earlier transcription of our own) were used only to point to places worth re-reading on the page; no reading was taken from them. The Manuṣyālayacandrikā used no outside reading at all.
- **Two passes, kept apart.** Each text is transcribed twice, by the same AI model in separate sessions that cannot see each other's work; a script compares them and every difference is settled from a close-up of the printed page, with the image kept.
- **What is printed is what you get.** Misprints are kept and marked as such (*sic* in the text, or in the edition's comparison files), with the expected form where it is clear; nothing is silently corrected. These are faithful transcriptions of one print, not critical editions.
- **The full history is public.** Each repository's git history shows every step as it was made, from the rules (written before the first letter was transcribed; any later amendment is dated) to the release.
- **Honest limits.** The passes are made by an AI model (Claude, by Anthropic) under the author's direction. Version 1.0 of each edition follows an independent human proofreading.

## The wider library

For other Indic texts that are in the public domain (earlier editions and translations, with their publication and public-domain dates, and links to licensed e-texts hosted elsewhere), see the companion library **Granthālaya**: https://github.com/CorySvensson/indic-granthalaya

## Help wanted

Proofreaders who read Devanāgarī are very welcome: each repository explains how to check a verse against the scan and report a correction.

## Licence

Transcriptions, notes and audit files: Creative Commons Attribution 4.0 International (CC BY 4.0). Please credit "Cory Svensson, Akṣara Editions" and link to the edition used.

## Related

- [Granthālaya](https://github.com/CorySvensson/indic-granthalaya): a library of Indic texts in the public domain.
- [Indic Findings Register](https://github.com/CorySvensson/indic-findings-register): dated, evidence-based findings from these texts *(being assembled)*.
- [Sanskrit Mantra Code Engine](https://github.com/CorySvensson/sanskrit-mantra-code-engine): a Python library of the letter codes of Sanskrit mantra literature, each table with its source, tested against the texts' own stated answers. DOI [10.5281/zenodo.24704292](https://doi.org/10.5281/zenodo.24704292).
