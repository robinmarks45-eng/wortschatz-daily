# Wortschatz Daily — Local-first German Reader

> **Merged into [Wortschatz](https://github.com/robinmarks45-eng/wortschatz) (Dec 2026).** Its Myanmar meanings and example
> translations now feed Wortschatz's Myanmar layer (`data/my.json`), and Wortschatz → Settings → *Import Daily backup*
> copies Known/Studied/Weak marks and notes from this app's JSON backup. This app stays online so the backup can still be
> exported; no new days are planned here.

**App:** https://robinmarks45-eng.github.io/wortschatz-daily/

Independent app from https://github.com/robinmarks45-eng/wortschatz (original unchanged).

## Daily curriculum (from Day 1 revision 3)

**68 entries/day, 60 General + 8 Medical Extra**

| Track | Active | Passive | Total |
|---|---:|---:|---:|
| General | 25 (10 verbs, 6 adj/adverbs, 5 nouns, 4 function words/phrases) | 35 (mostly nouns) | 60 |
| Medical Extra | 3 patient-friendly verbs/questions | 5 symptom nouns | 8 |

Medical detail reader shows patient-friendly German and professional/clinical example sentences with German TTS.

### Vocabulary prioritization

Proposed hybrid **curriculum-selection** weights (not verified per-word corpus ranks):

- Goethe A1/A2 and CEFR appropriateness — **25%**
- Spoken German: SUBTLEX-DE subtitles + IDS FOLK spontaneous conversation — **30%**
- Written frequency context: Leipzig Corpora and Duden — **15%**
- Everyday usefulness and practical Germany situations — **20%**
- Grammar, collocations, productive patterns — **10%**

The current app sorts by **editorial Core/High tier and qualitative frequency estimate**, *not* numerical, normalized corpus ranks. It does not download or score raw SUBTLEX/FOLK/Leipzig frequencies for each word, and makes no claim to. Terms with no measured source data have no invented frequency count. Language priority is a curriculum guideline, not a scientifically validated score.

References:
- https://www.goethe.de/pro/relaunch/prf/zh/A1_SD1_Wortliste_02.pdf
- https://pubmed.ncbi.nlm.nih.gov/21768069/
- https://agd.ids-mannheim.de/folk.shtml
- https://www.wortschatz.uni-leipzig.de/en/documentation/faq
- https://www.duden.de/hilfe/haeufigkeit

## Passive → Active, without counting the word as new

Passive words can be manually **Promoted to Active** from the Word Detail after the learner can independently produce a new German sentence. The Review screen suggests candidates after being marked Known at least twice, but never promotes just because the learner read a word.

The promotion is saved as a **personal `goalMode` in IndexedDB progress**, so GitHub lesson revisions do not overwrite it. Promote/Return to Passive is reversible; study state and notes persist. An earlier passive lemma promoted for review must **not** be counted again among a future day's 60 *new* General words.

## iPhone App Features

- Sticky German column with horizontally scrollable essential forms, Myanmar meaning, example sentences
- Study order / editorial Priority sort
- All / General Active / General Passive / 🩺 Medical filter
- Word Detail with Back/Next, conjugation/plural, TTS, patient/clinical examples
- Studied / Known / Weak and list-based review, resume, active-recall candidate suggestions
- Offline caching (after first successful online launch) and private IndexedDB progress
- Manual JSON backup/restore, optional manual lesson import

## Publish future daily lessons to GitHub

Upload `lessons/day2.json`, `lessons/day3.json`, etc., and append corresponding items to `lessons/catalog.json` with id, path, releaseDate and revision. A standard new day needs **68 nonduplicated** entries with `track` = `general` or `medical`. The app auto-imports published lessons when online and keeps downloaded lessons locally, no copy/paste required.

To edit an already published lesson, increase both its lesson revision and catalog revision. From v8, every published day can refresh in place while preserving notes, progress, review history, reading position, and manual Passive → Active promotions. Removed studied entries are archived instead of silently deleted.

**GitHub only backs up published vocabulary, not personal data.** Export JSON backup from Settings and save to Files/iCloud Drive. Use it when changing devices, reinstalling Home Screen app, or after clearing website data. Safari and Home Screen PWA can have different local storage containers.

No OpenAI API required. The app **downloads** newly published days automatically, but an external scheduled publisher (automation or workflow) is still needed if future daily lesson generation/upload should happen without a chat request.

## Day 1–6 comprehension re-audit · v9 (2026-10-29)

All 408 published entries were re-read for learner comprehension after the first structural audit. Version 9 adds 12 verified plurals with usage notes where singular is normal in the lesson context, teaches `die Beschwerde → die Beschwerden` as a proper singular/plural pair, and clarifies ambiguous German/Myanmar meanings and examples such as `Freund`, `Rechnung`, `Puls`, `Gleis`, `Stift`, and `Fuß`. It also retains the first audit's TTS cleanup and safe revision migration. See `AUDIT-2026-10-29-MM.md` and `COMPREHENSION-REAUDIT-2026-10-29-MM.md`. Run `node tests/audit.mjs` for repeatable checks.

## iPhone installation

Safari → open https://robinmarks45-eng.github.io/wortschatz-daily/ → Share → Add to Home Screen. If old UI persists after deployment, reopen/refresh while online so service worker v3 and app v3 can update.


## Day 1 v4 — repair if the Medical words are missing

Day 1 must contain **68 entries**: 25 General Active, 35 General Passive, and 8 Medical Extra (3 active, 5 passive). The first screen shows three section shortcuts; choose **🩺 Medical 8/8** to display the medical list immediately. The All list also contains three visible category headings.

If a Home Screen installation previously cached the 60-word lesson, open the app with internet access and reload. The app compares **expectedWords: 68** and **expectedMedical: 8** from the lesson catalog against local IndexedDB. When counts differ, it downloads the canonical Day 1 again, even if the local revision number is already current. A visible **Repair Day 1** button appears if counts are incomplete; Settings also includes **Repair Day 1 (68 words)**.

The repair migrates progress/notes for matching words and preserves previously studied words no longer in the main curriculum in an Archive. Don't uninstall the Home Screen app or clear Safari website data as a troubleshooting step before exporting a JSON backup, as personal learning data is stored locally.

Manual deployment checks: verify `lessons/catalog.json` revision 4 and counts; `lessons/day1.json` revision 4 and 68 words; deploy updated `app.js?v=4`, `styles.css?v=4`, Service Worker v4. GitHub Pages publishing confirms site deployment, not all individual iOS cache states.


## v5 — grammar filters and larger iPhone reading text

The vocabulary toolbar offers **Word type: All types / Nouns / Verbs / Adj / Adv / Other**. The **Nouns** option reveals a second **der / die / das** filter; this uses the article in each noun's German headword. Word-type filters can be combined with General Active, General Passive, Medical, search and review filters. The Day 1 Medical shortcut intentionally clears grammar subfilters so all eight medical words are visible.

Vocabulary list text is now larger by default (**18 px German headwords**, previously 14 px), with increased Myanmar-translation size, row spacing and a wider frozen German column. Use **List text A− / A+** (15–22 px) to adjust it. The choice is saved in the browser's private IndexedDB settings. Changes do not erase notes, study progress or saved promotions.

If an installed iPhone PWA still shows the old controls, open online, refresh and reopen; the deployment includes versioned JavaScript/CSS and a new service-worker cache.


## Day 2 — A1 Foundation (published 2026-10-25)

Day 2 adds **68 new entries** to Day 1's 68 (136 distinct German headwords/phrases overall): General Active 25, General Passive 35, Medical Active 3, Medical Passive 5. Topic: **Food, Time, Family, Travel & Basic Patient Questions**.

- General Active verbs: `essen, trinken, lesen, schreiben, hören, sehen, fahren, nehmen, geben, schlafen`
- Active adj/adverb: `schön, schnell, langsam, teuer, kalt, heute`
- Active nouns: `der Tag, die Woche, der Morgen, der Abend, die Nacht`
- Active function words: `oder, nicht, bitte, auch`
- General Passive: 35 essential nouns on people, home, shopping, time and travel
- Medical Extra: `atmen, schlucken, Haben Sie Allergien?, die Allergie, der Blutdruck, der Puls, die Wunde, die Atemnot`

The file is `lessons/day2.json` and `lessons/catalog.json` must include an entry with `expectedWords:68` and `expectedMedical:8`. The App opens a newly published lesson on its first online import and shows Day 2's General/Medical sections. Existing Day 1 progress and notes remain stored locally. New and old words are checked against Day 1's German headwords after removing articles; no exact lemma collision exists in this release.

Importance and frequency tags remain **editorial estimates**, not verified numeric corpora ranks. Day 2's 68 entries are stored publicly in GitHub, while personal annotations and progress still require local backup.


## Day 3 — Shopping, Directions, Food & Body Parts (2026-10-25)

Published as `lessons/day3.json` and registered in `lessons/catalog.json`. Contains 68 new entries with no exact case-folded/article-stripped lemma duplicates across Days 1–3 (204 total entries): 25 General Active, 35 General Passive, and 8 Medical (3 Active, 5 Passive).

General Active verbs: `kaufen, bezahlen, suchen, finden, fragen, antworten, verstehen, öffnen, schließen, bestellen`. Other new core concepts include `warm, billig, wichtig, richtig, früh, oft, der Monat, die Nummer, die Antwort, der Weg, das Datum, ja, nein, sehr, kein`.

Medical Extra: `zeigen, bewegen, beschreiben, der Kopf, der Bauch, der Rücken, die Brust, das Bein`. Each medical entry includes patient-friendly German and a clinical example.

To retrieve on iPhone: open the app online; the catalog is fetched fresh and Day 3 automatically imports and becomes the selected Today lesson. Alternatively, tap Settings → Check new lessons. Previous lessons and local notes/progress are retained. A1 framework and qualitative ranking labels are editorial, not measured numeric corpus ranks.


## Day 4 — Modal Verbs, Daily Routines, Documents & Patient Care

Published `lessons/day4.json` and registered in `lessons/catalog.json` on 2026-10-25. Exactly **68 new entries**: 25 General Active (10 verbs, 6 adjectives/adverbs, 5 nouns, 4 pronouns), 35 General Passive, and Medical Extra 8 (3 active, 5 passive).

General Active verbs: `können, müssen, wollen, dürfen, mögen, helfen, warten, treffen, bleiben, kochen`. Common modifiers: `gesund, krank, hungrig, durstig, spät, immer`. Basic pronouns: `ich, du, Sie, wir`. Passive words cover home, work, clothing, German documentation, travel and meals.

Medical Extra: `abhören, einnehmen, Wie lange haben Sie diese Beschwerden?, das Medikament, die Tablette, der Ausschlag, die Schwellung, die Verletzung`. The reader displays patient-friendly German and clinical expressions.

No article-stripped, case-folded German headword duplicates against Days 1–3. **272 unique entries** published across Days 1–4; 240 general and 32 medical. App auto-downloads the day and opens it in Today when online, while maintaining locally stored previous progress, notes, saved filters/font settings, and review history. The app doesn't perform automatic backup of personal state. Importance/frequency tags are editorial teaching estimates, not measured corpus rank positions.


## v7 — Pronounce Essential Forms in Word Detail

Each Word Detail now has a **🔊 Forms** button beside Essential forms when pronounceable inflections are available. The bottom reader navigation is **← Back | 🔊 Word + Forms | Next →**, and the center button reads the German headword followed by its essential forms. If a noun has no supplied plural or a word has only grammatical labels, the middle button reads the main German word only. A separate **🔊 Listen** main-word button and example / patient / clinical pronunciation remain.

- Verbs: German first/second/third-person conjugations (`ich bin · du bist · er ist`, separable forms such as `ich nehme ein`)
- Nouns: spoken plural with article (e.g., `die Woche` → `die Wochen`), not the English label "Plural" or annotations
- Adjectives: positive / comparative / superlative when supplied (e.g., `schön · schöner · am schönsten`)
- Inflected question phrases: short usable forms when explicitly provided
- Forms-only buttons are omitted when the word has no pronounceable essential form. Speech queued using German (`de-DE`) browser text-to-speech, currently at 0.82 rate; playback cancels on Back, Next and closing Word Detail.

iOS Safari speech engine availability and specific German voices are device dependent. This feature uses local Web Speech synthesis, not pre-recorded audio or cloud speech files. Published vocabulary, private notes, marks, review history and backup schema are unchanged.


## Day 5 — Daily Routines, Transport, Appointments & Medical History (2026-10-26)

Published as `lessons/day5.json`, registered in `lessons/catalog.json` with `expectedWords:68` and `expectedMedical:8`. General Active 25 (10 verbs, 6 adjectives/adverbs, 5 nouns, 4 function/preposition words), General Passive 35, and Medical Extra 8 (3 Active + 5 Passive). All 340 entries across Days 1–5 have unique casefolded German headwords after removal of nominative articles. No numeric corpus frequency ranks were invented.

- Active verbs: `aufstehen, anfangen, anrufen, einkaufen, ausfüllen, einsteigen, aussteigen, bringen, sitzen, liegen`
- Focus: separable verbs, transit, scheduling, prepositions (`in, nach, zu, von`), work and home
- Medical Extra: `bluten, sich hinlegen, Haben Sie Vorerkrankungen?, der Notfall, die Beschwerden, die Untersuchung, die Behandlung, das Rezept`
- Medical entries include separate patient-friendly and clinical German utterances.

On app launch while online, a new day is automatically downloaded from the GitHub lesson catalog and opened in Today. Existing personal notes, study marks, font preferences and user-promoted Active words stay in IndexedDB and are not changed by public lesson updates. Use Settings → Check new lessons if the day does not immediately appear; avoid deleting the app or browser data before exporting a JSON backup.


## Day 6 — A1 Questions, Study, Weekdays and Physical Examination (2026-10-28)

Published as `lessons/day6.json`, with an entry in `lessons/catalog.json` (`expectedWords:68`, `expectedMedical:8`). 25 General Active + 35 General Passive + 8 Medical Extra (3 Active / 5 Passive).

- Active verbs: `wissen, kennen, sagen, nennen, wiederholen, buchstabieren, schicken, abholen, tragen, stehen`.
- Questions: `wer, was, wo, wann`. Learning and identity: `das Wort, der Satz, der Vorname, der Nachname, der Geburtstag`.
- Passive words: all seven weekdays, transport arrivals/departures, school vocabulary, home, daily shopping and practical places.
- Medical Extra: `heben, strecken, Können Sie Ihre Finger bewegen?, der Arm, die Hand, der Finger, der Fuß, das Auge`. The medical words include patient-friendly and clinical German phrases.

Quality checks: 408 distinct German headwords/phrases across Days 1–6, by case-insensitive, article-stripped comparison; no identical lemmas repeated. All sections add up to 68/day, and the new Day 6 content is imported once only. Notes, learning progress, manual Passive→Active promotions and font settings remain in device-local IndexedDB.

As with earlier days, priority and frequency labels are qualitative editorial judgments, *not* retrieved or computed corpus frequency statistics.

Open the app online to auto-download Day 6; if necessary, use Settings → Check new lessons. Do not uninstall the iPhone Home Screen app or clear browser data before exporting a JSON backup of personal study data.


## Day 7 — Leisure, Travel, Places & Breathing Examination (2026-10-30)

Published `lessons/day7.json` with `lessons/catalog.json` entry (`expectedWords:68`, `expectedMedical:8`) against the **current corrected** Day 1–6 revision files (Day 1 v6, Days 2–6 v3). Exactly **68 new words** — 25 General Active (10 verbs, 6 adjectives/adverbs, 5 nouns, 4 question words), 35 General Passive, and 8 Medical Extra (3 Active + 5 Passive). In total, **476 distinct headword entries across seven days**: 420 General and 56 Medical.

- Active verbs: `arbeiten, reisen, besuchen, umsteigen, ankommen, abfahren, putzen, waschen, planen, erklären`. This includes separable verbs and a Dative/Akkusative example (`erklären`).
- Question words: `wie, warum, woher, wohin`.
- Passive nouns cover leisure, travel destinations, weather, public holidays, and work.
- Medical Extra: `einatmen, ausatmen, sich setzen, das Herz, die Lunge, der Hals, die Schulter, das Handgelenk`. Each medical entry includes patient-friendly German and a professional clinical sentence.

Validation: zero duplicate headwords against latest corrected Day 1–6 (article-insensitive, normalized case), 68 unique entries, noun article/plural schema, verb conjugation schema, and patient/clinical fields checked. Simulated auto-import from six installed lessons to seven successfully brought in all 68 new entries without changing local notes, statuses, user-specific Active promotion, or list font size; reopening did not duplicate the lesson. Language content has been editorially reviewed but no actual speech synthesis audio can be verified on an individual user's iPhone, so report TTS problems by specific word/form.

The app uses local `de-DE` text-to-speech with audio buttons for the main word, essential forms, and combined Word + Forms. Data backup of personal notes and progress remains a separate user action.


## Day 8 — Household, Daily Activities, Appointments & Clinical Questions (2026-10-31)

Published in `lessons/day8.json` and registered in `lessons/catalog.json`. Adds 68 entries: General Active 25 (10 verbs, 6 adjectives/adverbs, 5 nouns, 4 prepositions), General Passive 35, and Medical Extra 8 (3 Active, 5 Passive). Total published Days 1–8: **544 unique headword entries** (480 General + 64 Medical). German lemma/case-normalized headwords, including noun-article stripping, were compared against the latest corrected Days 1–7 and the new day itself.

- General Active verbs: `spielen, laufen, schwimmen, tanzen, telefonieren, benutzen, vergessen, verlieren, aufräumen, vereinbaren`.
- Other Active items: `ruhig, nervös, glücklich, traurig, bereit, selten, der Anfang, das Ende, der Alltag, die Gesundheit, die Verabredung, bei, aus, ohne, gegen`.
- General Passive: 35 distinct household, living situation, social events and everyday objects, with gender and plural entries.
- Medical Extra: `drücken, drehen, Haben Sie Schmerzen beim Wasserlassen?, die Niere, die Blase, der Urin, der Verband, das Blut`, with patient-friendly and clinical German examples.
- Device TTS uses the German headword and essential grammar forms. No audio is prerecorded and an actual iPhone voice quality/phoneme check is not possible in automated Node tests.

The app automatically finds new lessons from the catalog when online; alternatively go to Settings → Check new lessons. Local notes, marks, review history, personal Active promotions and font settings are preserved. Learning data remains device-local unless the user exports a separate JSON backup. The "frequency" and importance categories are qualitative editorial study choices, not numeric corpus rankings.


## Day 9 — Clothing Shopping, Spatial Prepositions & Joint Examination (2026-11-02)

Published in `lessons/day9.json` and registered in `lessons/catalog.json`. This adds 68 new vocabulary entries: General Active 25 (10 verbs, 6 adjectives/adverbs, 5 nouns and 4 two-way prepositions), General Passive 35, and Medical Extra 8 (3 Active + 5 Passive). All **612 entries across Days 1–9** have distinct article-stripped, casefolded German headwords/phrases (540 General and 72 Medical).

- Active verbs: `anziehen, ausziehen, anprobieren, passen, wechseln, einschalten, ausschalten, denken, erzählen, lachen`, with present-tense ich/du/er forms and practical example translations.
- Adjectives/adverbs: `bequem, eng, weit, hell, dunkel, vielleicht`.
- Essential two-way prepositions: `vor, hinter, über, unter` (Dativ for static location and Akkusativ for direction).
- Shopping nouns and product vocabulary: `der Laden, die Kasse, der Kunde, die Auswahl, das Angebot` plus 35 passive nouns on clothing, receipts, returns, and product guarantees.
- Medical Extra: `abtasten, beugen, verbinden, das Knie, der Ellenbogen, der Knöchel, die Haut, die Spritze`. Each contains a natural patient-facing sentence and clinical German phrasing.

Quality controls: 68 expected words (25/35/3/5), no duplicate IDs or headwords with prior days, noun article/plural format, present-tense verb forms, and German-only essential-form TTS extraction validated. An auto-sync simulation verified that a local 8-day user state receives all 68 words and Medical 8, selects Day 9, and preserves notes, Known status, manually promoted Active mode, saved reading position and text size, without reimporting on the next sync.

Important: TTS uses the iPhone/browser German de-DE voice; automated tests verify the text sent to TTS, **not real acoustic pronunciation** on the user's device. Importance and frequency tiers are editorial estimates, not independent corpus counts. User data remains device-local unless a separate export backup is performed.


## Day 10 — Daily Routines, Work, Relationships, Location & Clinical Symptoms (2026-11-04)

Published `lessons/day10.json` and registered it in `lessons/catalog.json` (`revision:1`, `expectedWords:68`, `expectedMedical:8`). Exactly 25 General Active, 35 General Passive, and 8 Medical Extra (3 active + 5 passive) terms. Days 1–10 now contain **680 distinct article-normalized, case-insensitive German headword entries**: 600 General and 80 Medical.

- General active verbs: `aufwachen, duschen, frühstücken, sich freuen, einladen, mitbringen, mitkommen, feiern, hoffen, glauben`.
- General active adjectives/adverb: `wach, pünktlich, sicher, gefährlich, vorsichtig, bald`.
- General active nouns: `die Idee, der Wunsch, die Zukunft, der Grund, die Meinung`.
- General active two-way prepositions: `an, auf, neben, zwischen`.
- General passive nouns cover work, commute, personal relationships, daily life and healthcare workplaces.
- Medical Extra: `niesen, sich übergeben, kontrollieren, der Durchfall, die Verstopfung, das Erbrechen, die Entzündung, die Ohnmacht`. Every medical entry includes patient-friendly and clinical German utterances.

Validation covers category counts, noun gender/plural structure, three ich/du/er forms for verbs, missing fields, duplicate IDs/entries, and text extraction for word/essential-form TTS (not device-level audio). A simulated app auto-import preserved a Day 9 user's notes, known/progress state, manually promoted Active word, selected reading position, font setting and theme; repeat sync did not re-download.

Frequency tags are qualitative editorial study judgments, not independently measured ranks. The app uses the device's German text-to-speech; acoustics and voice selection must be checked on the actual device. Local study data should be exported before deleting the app or clearing site storage.


## Day 11 — Communication, Appointments, City Life & Vital Signs (2026-11-07)

Published `lessons/day11.json` and updated `lessons/catalog.json` with `revision: 1`, `expectedWords: 68`, `expectedMedical: 8`. Day 11 has 25 General Active, 35 General Passive and 8 Medical Extra (3 Active + 5 Passive). Days 1–11 total **748 article-normalized distinct vocabulary entries** (660 General + 88 Medical).

- Active verbs: `bekommen, erreichen, reservieren, verschieben, absagen, unterschreiben, benötigen, entscheiden, empfehlen, vorbereiten`.
- Adjective/adverb study: `möglich, nötig, verfügbar, besetzt, dringend, sofort`.
- Useful causal/contrast linking: `weil, denn, deshalb, trotzdem`, with deliberately contrasted sentence structures.
- Passive nouns: official letters, signed records, appointments at public offices, city travel, digital forms, and administration, including `der Empfang`, `die Ausländerbehörde`, `die Frist`, `das Bürgerbüro`.
- Medical Extra: `prüfen, zählen, Fällt Ihnen das Atmen schwer?, die Atemfrequenz, die Sauerstoffsättigung, das Stethoskop, das Thermometer, der Herzschlag`. Each medical entry includes patient-friendly and clinical German.

Day 11 QA confirms the 25/35/3/5 split, no duplicate German headwords against Days 1–10 under article-stripping casefold normalization, complete noun articles/plural and verb conjugation schema, German text sent to TTS, and no medical grammar labels accidentally spoken. Simulated new lesson import preserves user notes, known status, Active promotion, saved position, font size and theme, and does not repeat on subsequent sync.

Frequency tier fields are editorial estimates rather than measured corpus scores. Automated TTS checks validate *the text to be spoken*, not an iPhone speaker or installed German voice. Notes and study progress are local; export a backup before clearing browser storage.


## Day 12 — Food, Shopping, Money, Time & Symptom Questions (2026-11-07)

Published `lessons/day12.json` and registered it in `lessons/catalog.json` (revision 1; 68 new German headwords/phrases: 25 General Active + 35 General Passive + 8 Medical Extra, of which 3 are active and 5 passive). Days 1–12 now have **816 distinct article-normalized German headwords/phrases**: 720 General and 96 Medical.

- Active verbs: `schmecken, probieren, teilen, fehlen, gehören, leihen, sparen, verdienen, überweisen, erledigen`, including useful dative constructions and money transfer.
- Adjectives/adverbs: `lecker, satt, salzig, süß, zufrieden, besonders`; useful nouns: `die Menge, der Betrag, die Mahlzeit, die Hälfte, die Kosten`.
- Time prepositions: `seit, bis, ab, um` with real-life example sentences and explicit case/usage patterns.
- Passive nouns: 35 culinary, grocery, kitchen and payment concepts, including gender, natural plurals or a declaration for normally uncountable nouns.
- Medical Extra: `schwitzen, frieren, Haben Sie Schmerzen beim Atmen?, die Kopfschmerzen, die Bauchschmerzen, die Müdigkeit, der Appetit, die Infektion`, with patient-friendly questions and clinical German equivalents.

QA checked: allocation (25/35/3/5), no duplicate German article-stripped headwords among the full 816, complete entry fields, noun article and plural conventions, present-tense verb forms, textual TTS inflections (including the additional medical question variant), and app syntax. Simulated app auto-sync imported Day 12 exactly once and maintained existing personal notes, learned/Active statuses, saved reading position, font size and theme.

All frequency tiers are editorial teaching priorities, **not measured numeric corpus frequency**. Device-based TTS quality cannot be verified from the automated German-text checks. Personal progress is stored locally; export a backup before clearing the iPhone's app or browser storage.


## Day 13 — Housing, Registration, Work & Medication Safety (2026-11-09)

Published as `lessons/day13.json` and added to `lessons/catalog.json`, revision 1, with 68 new entries (25 General Active, 35 General Passive, 3 Medical Active, 5 Medical Passive). Days 1–13 now total **884 distinct article-normalized headword/phrase entries**: 780 General + 104 Medical.

- Active verbs: `ändern, mieten, umziehen, sich anmelden, abgeben, hochladen, ausdrucken, kündigen, verlängern, einrichten` (with present-tense forms and accurate separable/reflexive constructions).
- Adjectives/adverbs: `allein, gemeinsam, kostenlos, gültig, regelmäßig, voll`.
- Active nouns: `der Umzug, der Mietvertrag, die Änderung, die Erlaubnis, der Zugang`; possessive determiners `mein, dein, unser, euer` and their inflected essentials.
- Passive nouns: 35 practical rental, residential registration, salary and everyday-building terms, including `der Aufenthaltstitel, die Nebenkosten, die Warmmiete, die Meldebescheinigung, die Staatsangehörigkeit, das Bruttogehalt`.
- Medical Extra: `impfen, desinfizieren, Nehmen Sie regelmäßig Medikamente?, die Impfung, die Dosis, die Nebenwirkung, die Diagnose, das Symptom`. All eight include patient-friendly and clinical German examples.

QA: 68 entries total, 25/35/3/5 split, zero casefolded article-stripped headword collisions across all 884 published entries, required metadata and noun article/plural fields, present-tense conjugations, and expected text extracted for iPhone German TTS. Simulated auto-import from Days 1–12 to Day 13 added exactly 68 words (8 medical) with no duplicate import, and preserved existing user notes, study progress, Active promotion, reading position, theme and list font size. German TTS tests validate text submitted to the browser voice engine, not actual acoustic output on an individual iPhone.

Priority/frequency tiers are qualitative editorial judgments, not numeric corpus measurements. Personal study notes and progress remain device-local; export backups before clearing Safari/site storage or uninstalling the home-screen app.


## Day 14 — Communication, Job Applications, Work & Medical Results (2026-11-11)

Published `lessons/day14.json` and added the day to `lessons/catalog.json`, revision 1. Exactly **68 new vocabulary entries**: 25 General Active, 35 General Passive, and Medical Extra 8 (3 Active + 5 Passive). Days 1–14 total **952 casefolded, article-normalized distinct headwords/phrases**: 840 General and 112 Medical.

- Active verbs: `aufhören, versuchen, vergleichen, auswählen, sich erinnern, sich beschweren, anbieten, zusagen, ablehnen, teilnehmen`. Includes separable verbs, reflexive verbs and case-government examples.
- Everyday descriptors: `trocken, nass, deutlich, geduldig, ähnlich, wahrscheinlich`. Useful nouns: `der Vorteil, der Nachteil, die Lösung, das Ergebnis, der Vorschlag`.
- Essential A2 subordinate clauses: `wenn, dass, als, ob`, each with a simple grammatically correct clause showing verb-final order.
- General Passive: 35 work, application, qualifications, contract, employee-rights, payslip and professional-life nouns with articles, plurals and natural German examples. Note `Krankmeldung` (notification of illness) differs from `AU-Bescheinigung` (medical evidence of incapacity for work).
- Medical Extra: `verabreichen, beobachten, auftragen, der Befund, die Blutprobe, die Überweisung, die Dosierung, das Labor`, each with patient-facing and clinical German examples. `Überweisung` here means a medical referral; in finance it also means a bank transfer.

Testing: 952 unique words/IDs (article-insensitive and case-normalized), required fields and daily allocation, article/plural formats, present-tense verb conjugation schema, text passed to TTS, and JavaScript syntax. Simulated app auto-import from 13 to 14 days inserted exactly 68 words, kept notes, Known/progress status, user-promoted Active mode, reading position, theme and font size, and avoided duplicate import on the next sync. These tests cannot verify an actual iPhone German voice's acoustic quality.

Frequency tiers are qualitative editorial judgments, not computed corpus ranks. Local study data remains on the device until explicitly exported; back up progress before clearing local browser/app data.
