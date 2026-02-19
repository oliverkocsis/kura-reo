# Pedagogical Review: `mvp-first-use-case.md`

## Summary Verdict
The current MVP use case is strong for product clarity and scope control, but pedagogically it is slightly over-weighted toward extraction and testing. For intermediate learners, it should add a clearer comprehension-first step, controlled production step, and short review loop to improve retention and transfer.

## Strengths
- Uses authentic article input, which supports real-world language use.
- Focuses on intermediate needs, not beginner topic drills.
- Requires article-grounded grammar and vocabulary outputs.
- Includes bidirectional translation, which is useful for form-meaning mapping.
- Supports follow-up Q&A for targeted clarification.

## Weaknesses
- Comprehension is implicit, not an explicit learning phase.
- Grammar output risks becoming explanation-heavy instead of usage-focused.
- Vocabulary test does not explicitly require active recall before recognition.
- Translation can become sentence conversion practice without communicative intent.
- No required learner reflection step (error analysis or correction rewrite).

## Pedagogical Risks
- `Coverage over mastery`: 3 grammar rules + 30 exercises may create shallow processing in one session.
- `Recognition bias`: learners may perform well on recognition but fail in spontaneous production.
- `Form-context drift`: lightly twisted translation sentences may drift from article meaning.
- `Feedback under-specification`: without error categories, feedback may be too generic to improve output.
- `No retention loop`: no short delayed review means gains may decay quickly.

## Improved Learning Method (Rewritten Version)
### Phase 1: Article Comprehension
1. Learner reads the Dutch article.
2. AI gives a 4-6 line English gist and asks 3 comprehension questions.
3. Learner answers before seeing full teaching output.

Purpose:
- Ensure meaning is established before form-focused work.

### Phase 2: Grammar-in-Context
1. AI selects top 3 grammar rules from the article.
2. For each rule, AI provides:
- Rule name
- Plain-English explanation
- 1-2 article examples
- One minimal-pair contrast or common mistake correction
3. Learner completes one micro-task per rule (rewrite or choose-best-form).

Purpose:
- Shift from passive explanation to guided form use.

### Phase 3: Vocabulary Retention
1. AI selects top 10 words/phrases by relevance and reuse potential.
2. For each item, AI provides meaning, part of speech, and article-context example.
3. Vocabulary test sequence:
- Step A: active recall (EN prompt -> NL target)
- Step B: context fill
- Step C: meaning check

Purpose:
- Prioritize retrieval practice before recognition.

### Phase 4: Translation and Production
1. Generate 10 English -> Dutch items and 10 Dutch -> English items.
2. Keep all items anchored to article intent, topic, and key structures.
3. Add 2 short production prompts:
- One Dutch summary sentence
- One Dutch opinion sentence related to article theme

Purpose:
- Move from controlled translation to limited free production.

### Phase 5: Feedback and Progression
1. Score outputs and classify errors by type:
- Word order
- Verb tense/form
- Function words/prepositions
- Lexical choice
2. Provide:
- Corrected version
- One-line reason
- One retry item per weak category
3. End with a short next-step plan for the next article session.

Purpose:
- Convert mistakes into actionable improvement.

## Concrete Changes to `mvp-first-use-case.md`
- Add a required comprehension gate before grammar/vocabulary output.
- Update grammar section to require one learner micro-task per rule.
- Update vocabulary section to enforce active recall first, recognition second.
- Constrain translation generation to preserve article intent and key structures.
- Add two short free-production prompts to complement translation drills.
- Add error taxonomy in scoring feedback instead of only total score.
- Add a mini retry loop with 3-5 targeted follow-up items.

## Revised Mini-Template (Paste-Ready)
```md
## User Flow (Revised)
1. Submit Dutch article.
2. Comprehension gate:
   - AI provides English gist.
   - Learner answers 3 comprehension checks.
3. Grammar-in-context:
   - AI returns top 3 grammar rules with article examples.
   - Learner completes 1 micro-task per rule.
4. Vocabulary retention:
   - AI returns top 10 words/phrases.
   - Test order: active recall -> context fill -> meaning check.
5. Translation and production:
   - 10 English -> Dutch items.
   - 10 Dutch -> English items.
   - 2 short Dutch production prompts.
6. Feedback and progression:
   - Score + error categories + corrections.
   - 3-5 retry items based on weakest areas.
   - Next-step recommendation for the next article.

## Exercise Specification (Revised Constraints)
- All exercises must remain semantically tied to article meaning.
- Grammar tasks must test use, not only rule recall.
- Vocabulary tasks must include at least 50% active-recall items.
- Translation feedback must allow equivalent correct phrasing.
- End each session with targeted retries and one actionable study goal.
```
