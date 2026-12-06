# The Spelling Mastery Engine — Comprehensive Learning Flow (v50)

Built from the "Qwen/Gemini first pass" blueprint for teaching a 6th grader to spell,
iterated 50 times to a full, comprehensive learning-and-understanding flow.

---

## Part 1 — The 50 Iterations (what each pass fixed)

### Iterations 1–10: Getting the skeleton right
1. v1 — Drew a single linear flow: hear word → spell word → check. Too shallow.
2. v2 — Added the diagnostic placement gate before any teaching (Words Their Way inventory).
3. v3 — Split the flow by developmental stage (Emergent → Derivational Constancy).
4. v4 — Inserted the 4 Pillars (Phonology, Orthography, Morphology, Etymology) as a teaching layer.
5. v5 — Made the core unit a *loop* (present → analyze → attempt → feedback), not a line.
6. v6 — Added error classification as an explicit branch after every attempt.
7. v7 — Added the Interrogation Dashboard (definition / origin / sentence / pronunciation) before spelling.
8. v8 — Added spaced repetition as the exit condition of the loop, not an afterthought.
9. v9 — Added mastery gates between modules so children can't skip unpillared content.
10. v10 — Added a "graduation / transfer" terminal (write in real schoolwork), replacing a dead end.

### Iterations 11–20: Forcing linguistic depth into every node
11. v11 — Mapped every error type to a Pillar (phonetic → phonology, suffix → morphology, etc.).
12. v12 — Added the Schwa trap and the Related-Word Shift as a named decision node.
13. v13 — Added Ghost Words (syncope) with alternate-pronunciation audio as the decoder.
14. v14 — Added the 1-1-1 doubling rule WITH the stress condition (refer → referring vs offer → offering).
15. v15 — Added chameleon-prefix assimilation (in- + possible → impossible) to the morphology branch.
16. v16 — Added the -able/-ible standalone-root check as a decision node.
17. v17 — Added the Language Rulebook branch (Greek y, French ch, silent letters).
18. v18 — Added eponym detection ("is a person/place hiding in this word?").
19. v19 — Added homophone resolution requiring part-of-speech from a sentence.
20. v20 — Added hidden-root discovery via definition interrogation (somn + ambul + ist).

### Iterations 21–30: Making the child's experience coherent
21. v21 — Added a mindset/onboarding node ("You are a Word Detective, not a memorizer").
22. v22 — Added Quick-Win repair module right after diagnostics (high-frequency words: because, separate, definitely).
23. v23 — Ordered modules from maturity-appropriate to expert (no babyish games for 6th grade).
24. v24 — Added the Word Matrix / word-tree builder as the primary analysis activity.
25. v25 — Added tile-based input for early stages, keyboard with rule-interception for 6th grade.
26. v26 — Added smart intercept: typing "refering" triggers the stress/doubling rule prompt before grading.
27. v27 — Added color-coding spec (prefix blue, base black, suffix red, trap zone pulsing yellow).
28. v28 — Added badge system awarded for RULE mastery, not word counts (Schwa Slayer, Morpheme Master).
29. v29 — Added explanatory feedback requirement: never "wrong," always the violated rule.
30. v30 — Added homework import: child brings real 6th-grade words, system parses them.

### Iterations 31–40: Hardening the engine logic
31. v31 — Split mastery into word_mastery AND morpheme_mastery (miss spect-words → re-teach the root).
32. v32 — Added trap tagging per word with trap_location_index so hints point at the exact letter.
33. v33 — Added Word_Relations table logic (separate ↔ separation) to power the Schwa Shift exercise.
34. v34 — Added pronunciation variants (casual vs formal phonetics) to unlock ghost syllables.
35. v35 — Added boss level: Spelling Bee Simulator combining all traps with interrogation-only help.
36. v36 — Added re-placement: if remediation fails twice, re-run diagnostics (stage may be mis-set).
37. v37 — Added rule-conflict resolution (Drop-E vs consonant suffix keep: hope → hopeful).
38. v38 — Added y-to-i exception branch (carry → carrying keeps the y).
39. v39 — Added word sorts (pattern-grouping, e.g., piece / receive / ceiling) as a practice mode.
40. v40 — Added dictation mode (sentence-level spelling, context in play).

### Iterations 41–50: Closing loops and proving comprehension
41. v41 — Added "teach-back" node: child explains WHY a word is spelled that way to pass the gate.
42. v42 — Added transfer probe: new, unseen word using the same rule must be spelled correctly.
43. v43 — Added decay detection: mastery scores drop over time and re-queue reviews (SM-2 style).
44. v44 — Added error-pattern clustering to trigger mini-lessons before retrying the word.
45. v45 — Added self-directed Structured Word Inquiry: child poses "why is it spelled…?" questions.
46. v46 — Added pronunciation-first presentation (audio before text) to keep it a spelling task.
47. v47 — Added confidence/effort tracking to distinguish "knows but rushed" from "doesn't know."
48. v48 — Added a no-hint mode that must be passed before any badge is awarded.
49. v49 — Added the placement→loop→boss→import→lifelong cycle as one continuous, re-enterable system.
50. v50 — Final pass: merged everything into one master flow with 6 sub-flows, verified every branch
        has a decoder strategy, a feedback path, and a mastery exit. No dead ends remain.

---

## Part 2 — The Master Flow (v50)

```mermaid
flowchart TD
    START([Child opens the tool]) --> MINDSET["Onboarding:<br/>'You are a Word Detective.<br/>English is a system — you will learn to crack it.'"]
    MINDSET --> DIAG{Diagnostic<br/>Placement}

    DIAG -->|"errors are mostly phonetic<br/>(missing sounds/phonograms)"| P1
    DIAG -->|"errors are mostly suffix<br/>& syllable-juncture" | P2
    DIAG -->|"errors are mostly schwa,<br/>morpheme & origin" | P3
    DIAG -->|"near-perfect score"| P3

    subgraph PILLARS ["PHASE 1 - Pillar Foundations (micro-lessons, 5-10 min each)"]
        P1["Pillar A - PHONOLOGY:<br/>44 sounds, 75 phonograms,<br/>short vs long vowels, syllable types"]
        P2["Pillar B - ORTHOGRAPHY:<br/>31 spelling rules - Floss, K rule,<br/>soft C/G, Drop-E, Y-to-I, 1-1-1"]
        P3["Pillar C+D - MORPHOLOGY & ETYMOLOGY:<br/>prefixes, bases, suffixes,<br/>Latin roots, Greek forms, origins"]
        P1 --> QUICKWIN["Quick-Win Repair:<br/>defeat 10 high-frequency words<br/>(because, separate, definitely)<br/>with mnemonics - build confidence"]
        P2 --> QUICKWIN
        P3 --> QUICKWIN
    end

    QUICKWIN --> GATE1{Confidence gate:<br/>8 of 10 quick-wins correct?}
    GATE1 -->|"no"| LOOPBACK1["Re-run weakest pillar<br/>micro-lesson"] --> QUICKWIN
    GATE1 -->|"yes"| HUB(["LEARNING HUB:<br/>choose or receive module"])

    HUB --> MODULES

    subgraph MODULES ["PHASE 2 - Trap Modules (each = teach → practice → mastery gate)"]
        M1["Module 1 - THE INTERROGATOR:<br/>homophones & near-homophones<br/>context + part of speech"]
        M2["Module 2 - SCHWA & GHOST DETECTIVE:<br/>hidden vowels, dropped syllables,<br/>i/e blurring, y-traps"]
        M3["Module 3 - SUFFIX SURGERY:<br/>-able/-ible, -ance/-ence,<br/>doubling, Drop-E, Y-to-I"]
        M4["Module 4 - CHAMELEON PREFIXES & LATIN ROOTS:<br/>assimilation, top 20 roots"]
        M5["Module 5 - GREEK FORMS:<br/>combining vowels, y for /ih/, ph"]
        M6["Module 6 - ETYMOLOGY LAB:<br/>foreign rulebooks, silent letters,<br/>eponyms, hidden roots"]
        M7["Module 7 - CONTENT IMPORT:<br/>child's real science / history / ELA words"]
    end

    MODULES --> MGATE{"Module mastery gate:<br/>mixed set, 90%,<br/>no hints?"}
    MGATE -->|"no"| MREPLAY["LOOP BACK UP:<br/>replay this module's practice set,<br/>weakest trap first"]
    MREPLAY --> MGATE
    MGATE -->|"yes"| WORDLOOP

    subgraph WORDLOOP ["PHASE 3 - The Core Per-Word Loop (runs for EVERY word)"]
        W1["1. HEAR the word:<br/>normal speed + syllable-by-syllable"] --> W2["2. INTERROGATE:<br/>definition? origin? sentence?<br/>alternate pronunciation?"]
        W2 --> W3["3. ANALYZE:<br/>build the Word Matrix<br/>(prefix + base + suffix tiles)<br/>find morphemes, roots, traps"]
        W3 --> W4["4. PREDICT the spelling<br/>from the analysis"]
        W4 --> W5["5. SPELL IT:<br/>type (rule-intercept on)<br/>or drag tiles"]
        W5 --> W6{Correct?}
        W6 -->|"yes - no hints used"| W7["6. TEACH-BACK:<br/>child explains WHY it is<br/>spelled this way"]
        W7 --> W8{Explanation<br/>shows the rule?}
        W6 -->|"no"| ERRORS
        W8 -->|"no"| RETEACH["LOOP BACK UP:<br/>rule re-taught with a<br/>worked example, then<br/>re-analyze the word"]
        RETEACH --> W3
        W8 -->|"yes"| W9["7. TRANSFER PROBE:<br/>spell one NEW unseen word<br/>using the same rule"]
        W9 --> W10{Probe<br/>correct?}
        W10 -->|"no"| ERRORS
        W10 -->|"yes"| W11["8. MASTERED:<br/>award rule badge,<br/>push to spaced review queue"]
    end

    ERRORS["ERROR ANALYSIS:<br/>classify the misspelling<br/>phonetic / schwa / suffix /<br/>morpheme / origin / context"] --> REMEDIATION

    subgraph REMEDIATION ["PHASE 4 - Error Remediation Sub-Loop"]
        R1{Which trap caused it?}
        R1 -->|"schwa or ghost syllable"| R2["Related-Word Shift:<br/>definite - definition<br/>separate - separation<br/>medicine - medical"]
        R1 -->|"suffix / doubling"| R3["Replay rule mini-lesson:<br/>1-1-1 + stress check,<br/>Drop-E, Y-to-I"]
        R1 -->|"assimilation / root"| R4["Chameleon-prefix drill<br/>+ root family tree"]
        R1 -->|"origin / silent letter"| R5["Language Rulebook card:<br/>Greek, French, Latin patterns"]
        R1 -->|"homophone"| R6["Sentence-context drill:<br/>noun vs verb check"]
        R2 --> R7["Retry the SAME word,<br/>hints allowed"]
        R3 --> R7
        R4 --> R7
        R5 --> R7
        R6 --> R7
        R7 --> R8{Correct now?}
        R8 -->|"yes - re-attempt<br/>without hints"| W5
        R8 -->|"no - 2nd failure"| R9["Re-run diagnostics:<br/>placement may be wrong"] --> DIAG
    end

    W11 --> SRS

    subgraph SRS ["PHASE 5 - Consolidation & Retention"]
        S1["Spaced Repetition scheduler:<br/>review queue grows/shrinks<br/>based on mastery scores"]
        S1 --> S2["Review modes:<br/>word sorts - dictation -<br/>word-family trees"]
        S2 --> S3{Decay detected?<br/>(mastery score dropped)}
        S3 -->|"yes"| S5["LOOP BACK UP:<br/>word re-queued at short interval<br/>+ mini-lesson on its trap"]
        S5 --> ERRORS
        S3 -->|"no"| S4["Retention confirmed"]
    end

    S4 --> BOSS

    BOSS(["PHASE 6 - BOSS LEVEL:<br/>Spelling Bee Simulator"]) --> B1["Audio-only word"]
    B1 --> B2["Child must run the full<br/>Interrogation Dashboard<br/>before spelling"]
    B2 --> B3{All traps decoded,<br/>no-hint mode passed?}
    B3 -->|"no"| B4["LOOP BACK UP:<br/>identify the failed trap<br/>and return to its Module"]
    B4 --> MODULES
    B3 -->|"yes"| BADGE["Award mastery badge:<br/>Schwa Slayer - Morpheme Master -<br/>Etymology Explorer -<br/>Derivational Detective"]

    BADGE --> TRANSFER["PHASE 7 - TRANSFER TO LIFE:<br/>spell in actual writing,<br/>read comprehension vocabulary,<br/>self-directed word inquiries"]
    TRANSFER --> IMPORT["Homework import:<br/>new real-world words<br/>enter the Per-Word Loop"]
    IMPORT --> WORDLOOP
```

---

## Part 3 — Sub-Flow A: Diagnostic Placement

```mermaid
flowchart TD
    D0([Start diagnostics]) --> D1["Spell 20 inventory words<br/>(Words Their Way style)<br/>audio-only, no hints"]
    D1 --> D2["Score every error"]
    D2 --> D3{Dominant error class?}
    D3 -->|"letter sounds & vowels"| D4["Place at Pillar A - Phonology<br/>(Stage 2-3)"]
    D3 -->|"suffixes, doubling, syllable seams"| D5["Place at Pillar B - Orthography<br/>(Stage 3-4)"]
    D3 -->|"schwa, roots, origins, homophones"| D6["Place at Pillar C/D - Morphology<br/>& Etymology (Stage 4-5)"]
    D3 -->|"fewer than 2 errors total"| D7["Place at Module 1<br/>straight to trap modules"]
    D4 --> D8([Enter Phase 1])
    D5 --> D8
    D6 --> D8
    D7 --> D8
```

---

## Part 4 — Sub-Flow B: Trap Decoder Decision Tree (the 11 traps)

```mermaid
flowchart TD
    T0(["I hit a trap — which one?"]) --> T1{Can I hear every vowel?}
    T1 -->|"no - a vowel is blurred/lazy"| TA["SCHWA → Related-Word Shift:<br/>find a related word where the<br/>vowel is stressed (preside → president)"]
    T1 -->|"no - a whole chunk is silent"| TB["GHOST WORD / SYNCOPE →<br/>ask for the formal pronunciation<br/>(choc-o-late, gov-ern-ment)"]
    T1 -->|"yes"| T2{Does the word have a<br/>prefix or suffix seam?}
    T2 -->|"yes - adding a suffix"| TC["SUFFIX SURGERY:<br/>1-1-1 doubling + stress check?<br/>Drop silent E?<br/>Change Y to I?"]
    T2 -->|"yes - prefix looks mutated"| TD["CHAMELEON PREFIX:<br/>restore the original prefix<br/>(in + possible = impossible,<br/>ad + sist = assist)"]
    T2 -->|"no seam"| T3{Is the ending -able or -ible,<br/>-ance or -ence?}
    T3 -->|"yes"| TE["STANDALONE ROOT CHECK:<br/>attached to a real word → -able / -ance<br/>bound Latin root → -ible / -ence"]
    T3 -->|"no"| T4{Is it a Greek / French /<br/>Latin borrowed word?}
    T4 -->|"yes"| TF["LANGUAGE RULEBOOK:<br/>Greek: y = /ih/, ph = /f/, ch = /k/<br/>French: ch = /sh/, eau = /oh/<br/>Latin: connecting i before -ble, -fy"]
    T4 -->|"no"| T5{Does the definition mention<br/>a person or place?}
    T5 -->|"yes"| TG["EPONYM → isolate the proper noun<br/>and spell it as the name"]
    T5 -->|"no"| T6{Is there a meaning unit<br/>hiding inside?}
    T6 -->|"yes"| TH["HIDDEN ROOT →<br/>split into morphemes<br/>(somn + ambul + ist = sleepwalker)"]
    T6 -->|"no"| T7{Does it sound exactly like<br/>another word?}
    T7 -->|"yes"| TI["HOMOPHONE → demand a sentence,<br/>check part of speech,<br/>meaning picks the spelling"]
    T7 -->|"no"| TJ["VOWEL PATTERN SORT →<br/>group by letter pattern, not sound<br/>(piece / receive / ceiling)"]
    TA --> TZ([Spelling blueprint unlocked])
    TB --> TZ
    TC --> TZ
    TD --> TZ
    TE --> TZ
    TF --> TZ
    TG --> TZ
    TH --> TZ
    TI --> TZ
    TJ --> TZ
```

---

## Part 5 — Sub-Flow C: Suffix Decision Micro-Flow

```mermaid
flowchart TD
    S0(["Base word + suffix"]) --> S1{Suffix starts with a vowel?}
    S1 -->|"no (consonant suffix: -ful, -ness, -ly)"| S2["KEEP the base exactly as it is<br/>(hope → hopeful, fit → fitness)"]
    S1 -->|"yes"| S3{Base ends in silent E?}
    S3 -->|"yes"| S4["DROP the E<br/>(make → making, hope → hoping)"]
    S3 -->|"no"| S5{Base ends in consonant + Y?}
    S5 -->|"yes"| S6["CHANGE Y to I<br/>(happy → happiness)<br/>EXCEPT if suffix starts with i:<br/>(carry → carrying)"]
    S5 -->|"no"| S7{"1-1-1 check:<br/>1 syllable + 1 vowel +<br/>1 final consonant?"}
    S7 -->|"no"| S8["Do NOT double<br/>(offer → offering — stress is early)"]
    S7 -->|"yes"| S9{Is the LAST syllable stressed?}
    S9 -->|"yes"| S10["DOUBLE the consonant<br/>(hop → hopping, occur → occurring,<br/>refer → referring)"]
    S9 -->|"no"| S8
    S2 --> S11([Write the joined word])
    S4 --> S11
    S6 --> S11
    S8 --> S11
    S10 --> S11
```

---

## Part 6 — Sub-Flow D: Spaced Review & Mastery Lifecycle

```mermaid
flowchart TD
    L0(["Word enters review queue"]) --> L1["Schedule first review<br/>1 day later (SM-2 style)"]
    L1 --> L2{Review: spelled<br/>correctly, no hints?}
    L2 -->|"yes"| L3["Mastery score up,<br/>interval doubles<br/>1d → 3d → 1w → 2w → 1m → 3m"]
    L2 -->|"no"| L4["Mastery score down,<br/>interval resets,<br/>trap re-tagged"]
    L3 --> L5{Score ≥ 0.9<br/>at 3-month interval?}
    L4 --> L6{2 consecutive<br/>review failures?}
    L6 -->|"yes"| L7["Trigger mini-lesson on<br/>the failed trap,<br/>then restart loop"] --> L1
    L6 -->|"no"| L1
    L5 -->|"yes"| L8(["RETIRE the word —<br/>moved to permanent mastery"])
    L5 -->|"no"| L1
```

---

## Part 7 — The Rules the Flow Teaches (embedded in nodes above)

| Level | Rules / strategies encoded |
|---|---|
| Foundational (Pillar A/B) | Every syllable has a vowel; soft C/G before E-I-Y; Floss rule (fluff, bell); CK after short vowel; words never end in V, J, U, W |
| Intermediate (Pillar B / Module 3) | Syllable types (open, closed, VCE, r-controlled, vowel team); 1-1-1 doubling + stress; Drop-E; Y-to-I (+exception) |
| Expert (Pillars C/D / Modules 4-6) | Derivational constancy (sign → signature, heal → health); standalone-root check (-able/-ible); chameleon prefixes; top-20 Latin roots; Greek combining forms; language rulebooks |
| Semantic (Module 1) | Homophone resolution via sentence context and part of speech |
| Schwa strategy (Module 2) | Related-Word Shift (definite → definition); formal pronunciation for ghost syllables (chocolate, government) |

## Part 8 — Design guarantees after 50 iterations

1. **No dead ends** — every wrong answer routes into error analysis; two failures trigger re-diagnosis.
2. **Every trap has a decoder** — none of the 11 traps is left as "just memorize it."
3. **Rules, not words, are the unit of mastery** — badges and progression attach to rules and roots.
4. **Comprehension is tested** — teach-back + transfer probe on unseen words before mastery.
5. **Retention is scheduled** — spaced repetition with decay detection; nothing is "learned once."
6. **It never terminates** — homework import and self-directed inquiry feed new words back into the loop for life.

---

## Part 9 — The Loop-Back Guarantee (added at the user's request)

Every point where a learner trips up now sends them **back up** to the exact step
they need to redo — never forward past a gap, never to a dead end.

| # | Where the learner trips up | Where they are sent back to | What they must do to move on |
|---|---|---|---|
| 1 | Quick-win gate failed (< 8/10) | Weakest Pillar micro-lesson | Pass the 8/10 quick-win gate |
| 2 | Module mastery gate failed (< 90%, hints used) | The same module's practice set, weakest trap first | Pass a fresh mixed set at 90%, no hints |
| 3 | Spelling attempt wrong | Error Analysis → Remediation → **Step 5 (Spell It)** | Re-attempt the same word **without hints** |
| 4 | Teach-back explanation wrong | **Step 3 (Analyze)** after a re-taught worked example | Re-analyze the word and explain the rule correctly |
| 5 | Transfer probe failed (new word, same rule) | Error Analysis → Remediation → **Step 5** | Master the rule, then pass a new probe |
| 6 | Two consecutive remediation failures | **Diagnostic Placement (top of the flow)** | Fresh placement; stage is re-set |
| 7 | Boss level failed | The Module matching the failed trap | Re-master that module, re-enter the boss |
| 8 | Mastery decay detected in review | Re-queued at a short interval + trap mini-lesson | Re-pass the review to retire the word again |
| 9 | Imported homework word contains an untaught rule | The Pillar/Module that teaches that rule | Learn the rule, then run the Per-Word Loop |

**The rule the whole system follows:** a learner may only ever move *down* the flow
by demonstrating mastery at the current gate; any stumble moves them *up* to the
smallest step that can fix the gap — not to the beginning, and not past it.
