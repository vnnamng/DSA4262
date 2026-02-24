## 📊 Dataset Column Description

| Column                | Description                                                                                          | Type / Example                           |
| --------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `subreddit`           | Name of the Reddit subreddit where the post was published                                            | Categorical (e.g., `ptsd`, `assistance`) |
| `post_id`             | Reddit post identifier                                                                               | String (e.g., `8601tu`)                  |
| `sentence_range`      | Index range of sentences extracted from the post                                                     | String (e.g., `(15, 20)`)                |
| `text`                | The actual text content of the selected sentence(s)                                                  | Text                                     |
| `id`                  | Unique dataset row identifier                                                                        | Integer                                  |
| `label`               | Binary classification label (1 = positive class, 0 = negative class; often distress vs non-distress) | Integer (0/1)                            |
| `confidence`          | Annotation confidence score from annotators or model                                                 | Float (0–1)                              |
| `social_timestamp`    | Unix timestamp of post creation                                                                      | Integer                                  |
| `social_karma`        | Reddit karma score of the post                                                                       | Integer                                  |
| `social_upvote_ratio` | Ratio of upvotes to total votes                                                                      | Float (0–1)                              |
| `social_num_comments` | Number of comments on the post                                                                       | Integer                                  |
| `sentiment`           | Sentiment score (likely compound sentiment polarity)                                                 | Float                                    |

---

## 🧠 Syntax & Readability Features

| Column            | Description                       | Type  |
| ----------------- | --------------------------------- | ----- |
| `syntax_ari`      | Automated Readability Index (ARI) | Float |
| `syntax_fk_grade` | Flesch-Kincaid grade level        | Float |

---

## 📘 LIWC Lexical Features (`lex_liwc_*`)

These are Linguistic Inquiry and Word Count (LIWC) features — percentage of words in each psychological/linguistic category.

### 🔹 General Linguistic Metrics

| Column            | Description                                  |
| ----------------- | -------------------------------------------- |
| `lex_liwc_WC`     | Word count                                   |
| `lex_liwc_WPS`    | Words per sentence                           |
| `lex_liwc_Sixltr` | Percentage of words > 6 letters              |
| `lex_liwc_Dic`    | Percentage of words found in LIWC dictionary |

---

### 🔹 Summary Variables

| Column               | Description                           |
| -------------------- | ------------------------------------- |
| `lex_liwc_Analytic`  | Analytical thinking score             |
| `lex_liwc_Clout`     | Social status/confidence indicator    |
| `lex_liwc_Authentic` | Authentic/self-disclosure score       |
| `lex_liwc_Tone`      | Emotional tone (positive vs negative) |

---

### 🔹 Function & Grammar

| Column              | Description           |
| ------------------- | --------------------- |
| `lex_liwc_function` | Function words        |
| `lex_liwc_pronoun`  | All pronouns          |
| `lex_liwc_ppron`    | Personal pronouns     |
| `lex_liwc_i`        | First-person singular |
| `lex_liwc_we`       | First-person plural   |
| `lex_liwc_you`      | Second-person         |
| `lex_liwc_shehe`    | Third-person singular |
| `lex_liwc_they`     | Third-person plural   |
| `lex_liwc_ipron`    | Impersonal pronouns   |
| `lex_liwc_article`  | Articles              |
| `lex_liwc_prep`     | Prepositions          |
| `lex_liwc_auxverb`  | Auxiliary verbs       |
| `lex_liwc_adverb`   | Adverbs               |
| `lex_liwc_conj`     | Conjunctions          |
| `lex_liwc_negate`   | Negations             |
| `lex_liwc_verb`     | Verbs                 |
| `lex_liwc_adj`      | Adjectives            |
| `lex_liwc_compare`  | Comparisons           |
| `lex_liwc_interrog` | Question words        |
| `lex_liwc_number`   | Numbers               |
| `lex_liwc_quant`    | Quantifiers           |

---

### 🔹 Psychological Processes

| Column             | Description         |
| ------------------ | ------------------- |
| `lex_liwc_affect`  | All affect words    |
| `lex_liwc_posemo`  | Positive emotions   |
| `lex_liwc_negemo`  | Negative emotions   |
| `lex_liwc_anx`     | Anxiety words       |
| `lex_liwc_anger`   | Anger words         |
| `lex_liwc_sad`     | Sadness words       |
| `lex_liwc_social`  | Social words        |
| `lex_liwc_family`  | Family              |
| `lex_liwc_friend`  | Friends             |
| `lex_liwc_female`  | Female references   |
| `lex_liwc_male`    | Male references     |
| `lex_liwc_cogproc` | Cognitive processes |
| `lex_liwc_insight` | Insight words       |
| `lex_liwc_cause`   | Causation           |
| `lex_liwc_discrep` | Discrepancies       |
| `lex_liwc_tentat`  | Tentative           |
| `lex_liwc_certain` | Certainty           |
| `lex_liwc_differ`  | Differentiation     |

---

### 🔹 Perceptual & Biological

| Column             | Description          |
| ------------------ | -------------------- |
| `lex_liwc_percept` | Perception words     |
| `lex_liwc_see`     | See                  |
| `lex_liwc_hear`    | Hear                 |
| `lex_liwc_feel`    | Feel                 |
| `lex_liwc_bio`     | Biological processes |
| `lex_liwc_body`    | Body                 |
| `lex_liwc_health`  | Health               |
| `lex_liwc_sexual`  | Sexual               |
| `lex_liwc_ingest`  | Eating/drinking      |

---

### 🔹 Drives & Motivation

| Column                 | Description    |
| ---------------------- | -------------- |
| `lex_liwc_drives`      | Drives overall |
| `lex_liwc_affiliation` | Affiliation    |
| `lex_liwc_achieve`     | Achievement    |
| `lex_liwc_power`       | Power          |
| `lex_liwc_reward`      | Reward         |
| `lex_liwc_risk`        | Risk           |

---

### 🔹 Time Orientation

| Column                  | Description   |
| ----------------------- | ------------- |
| `lex_liwc_focuspast`    | Past focus    |
| `lex_liwc_focuspresent` | Present focus |
| `lex_liwc_focusfuture`  | Future focus  |

---

### 🔹 Relativity

| Column             | Description |
| ------------------ | ----------- |
| `lex_liwc_relativ` | Relativity  |
| `lex_liwc_motion`  | Motion      |
| `lex_liwc_space`   | Space       |
| `lex_liwc_time`    | Time        |

---

### 🔹 Personal Concerns

| Column             | Description |
| ------------------ | ----------- |
| `lex_liwc_work`    | Work        |
| `lex_liwc_leisure` | Leisure     |
| `lex_liwc_home`    | Home        |
| `lex_liwc_money`   | Money       |
| `lex_liwc_relig`   | Religion    |
| `lex_liwc_death`   | Death       |

---

### 🔹 Informal Language

| Column              | Description       |
| ------------------- | ----------------- |
| `lex_liwc_informal` | Informal language |
| `lex_liwc_swear`    | Swear words       |
| `lex_liwc_netspeak` | Internet slang    |
| `lex_liwc_assent`   | Agreement words   |
| `lex_liwc_nonflu`   | Nonfluencies      |
| `lex_liwc_filler`   | Fillers           |

---

### 🔹 Punctuation

| Column             | Description       |
| ------------------ | ----------------- |
| `lex_liwc_AllPunc` | All punctuation   |
| `lex_liwc_Period`  | Periods           |
| `lex_liwc_Comma`   | Commas            |
| `lex_liwc_Colon`   | Colons            |
| `lex_liwc_SemiC`   | Semicolons        |
| `lex_liwc_QMark`   | Question marks    |
| `lex_liwc_Exclam`  | Exclamation marks |
| `lex_liwc_Dash`    | Dashes            |
| `lex_liwc_Quote`   | Quotes            |
| `lex_liwc_Apostro` | Apostrophes       |
| `lex_liwc_Parenth` | Parentheses       |
| `lex_liwc_OtherP`  | Other punctuation |

---

## 📖 DAL (Dictionary of Affect in Language) Features

These measure emotional properties of words.

| Column                     | Description            |
| -------------------------- | ---------------------- |
| `lex_dal_max_pleasantness` | Max pleasantness score |
| `lex_dal_max_activation`   | Max activation/arousal |
| `lex_dal_max_imagery`      | Max imagery            |
| `lex_dal_min_pleasantness` | Min pleasantness       |
| `lex_dal_min_activation`   | Min activation         |
| `lex_dal_min_imagery`      | Min imagery            |
| `lex_dal_avg_activation`   | Average activation     |
| `lex_dal_avg_imagery`      | Average imagery        |
| `lex_dal_avg_pleasantness` | Average pleasantness   |
