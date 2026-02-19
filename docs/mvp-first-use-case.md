# MVP First Use Case: Article-to-Learning Loop (Dutch -> English)

## Use Case Summary
**Use case name:** Article-Guided Intermediate Dutch Learning  
**Primary user:** Intermediate Dutch learner (English interface)  
**Goal:** Turn one Dutch article into targeted grammar learning, vocabulary practice, and translation drills.

The learner submits a Dutch article (Markdown or plain text). An AI teacher analyzes the text and returns:
- Top 3 grammar rules that matter most for this specific article.
- Top 10 words/phrases with practical learning value.
- A vocabulary test (10 questions).
- Translation quizzes (10 English -> Dutch and 10 Dutch -> English).

The learner can also ask follow-up questions about any sentence, phrase, or grammar point from the same article.

## User Flow
1. **Submit article**
   - User pastes or uploads a Dutch article.
   - System validates language and stores the article.

2. **Run analysis**
   - AI teacher reads the article and ranks:
     - 3 most relevant grammar rules.
     - 10 most relevant words/phrases.

3. **Review teaching output**
   - User sees grammar explanations in English with in-article examples.
   - User sees vocabulary list with meanings and context.

4. **Practice exercises**
   - User completes vocabulary test (10 items).
   - User completes translation quizzes:
     - 10 English -> Dutch.
     - 10 Dutch -> English.

5. **Ask follow-up questions**
   - User asks for explanation of specific sentence/phrase/rule.
   - AI teacher answers with context tied to the article.

6. **Get feedback**
   - User receives score and correction feedback.
   - System highlights weak grammar/vocabulary points for review.

## AI Outputs
### 1) Top 3 Grammar Rules
For each rule, AI must provide:
- **Rule name**
- **Explanation in English** (short and clear)
- **1-2 examples from the submitted article**
- **Why it matters for intermediate learners**

Quality rules:
- Must be grounded in the submitted article.
- Must prioritize intermediate-level relevance (not beginner basics unless essential).
- Must avoid generic grammar lists disconnected from the text.

### 2) Top 10 Words/Phrases
For each item, AI must provide:
- Dutch word/phrase
- English meaning
- Short context usage line linked to the article
- Part of speech (when applicable)

Selection rules:
- Prioritize high-value vocabulary for comprehension and discussion.
- Include both single words and useful multi-word expressions.
- Avoid trivial beginner-only items unless central to article meaning.

### 3) Follow-up Q&A
AI teacher supports on-demand explanation of:
- Any sentence from the article
- Any phrase or idiomatic expression
- Any grammar structure in context

Response style:
- English explanation first
- Keep concise and practical
- Include Dutch example from article when relevant

## Exercise Specification
### A) Vocabulary Test (10 Questions)
Question mix:
- Meaning recognition
- Usage in context
- Fill-in-the-blank

Minimum distribution:
- 4 meaning-focused
- 3 context/usage-focused
- 3 fill-in/cloze

Per question output:
- Prompt
- Correct answer
- Short explanation

### B) Translation Quiz: English -> Dutch (10)
- Sentences should reflect article themes and vocabulary.
- Minor adaptation/twisting is allowed, but each sentence must stay clearly related to article context.
- Target intermediate difficulty (word order, tense, connectors, common structures).

Per item output:
- English source sentence
- Expected Dutch translation
- Alternative acceptable answer(s) when applicable

### C) Translation Quiz: Dutch -> English (10)
- Source sentences come from article or lightly adapted variants tied to article meaning.
- Focus on comprehension, nuance, and correct transfer of meaning.

Per item output:
- Dutch source sentence
- Expected English translation
- Alternative acceptable answer(s) when applicable

### Scoring and Feedback
- Auto-score objective items first.
- For open translation answers, allow equivalent phrasing where meaning and key grammar are correct.
- Provide concise correction notes and “what to review next.”

## Success Criteria
The use case is successful when:
1. User can submit a Dutch article and receive full output in one session.
2. AI returns exactly:
   - 3 grammar rules
   - 10 vocab items
   - 10 vocab questions
   - 10 English -> Dutch items
   - 10 Dutch -> English items
3. Grammar explanations are understandable in English and linked to article evidence.
4. At least 90% of generated exercise items are clearly related to article context in manual review.
5. User can ask at least one follow-up question and receive a context-grounded answer.
6. User receives score + actionable feedback after quiz completion.

## MVP Scope / Out of Scope
### In Scope (MVP)
- Single-article workflow (one article at a time)
- Dutch article input; English instructional language
- Top-3 grammar extraction
- Top-10 vocabulary/phrase extraction
- Vocabulary test generation (10 items)
- Bidirectional translation quiz generation (10 + 10)
- Follow-up Q&A tied to the same article
- Basic scoring and feedback

### Out of Scope (MVP)
- Multi-article curriculum planning
- Spaced repetition scheduler
- Audio/video ingestion
- Speaking assessment
- CEFR adaptive personalization engine
- Multiplayer/classroom features
- Full SaaS account/billing capabilities
