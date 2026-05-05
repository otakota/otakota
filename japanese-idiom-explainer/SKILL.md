---
name: japanese-idiom-explainer
description: Explain Japanese jukugo, compound words, idiomatic expressions, and advanced vocabulary from multiple learning angles: meaning, nuance, register, etymological hints from kanji, collocations, usage scenes, natural example sentences, near-synonyms, antonyms, and learner pitfalls. Use when the user asks about Japanese 熟語, 四字熟語, 慣用句, vocabulary nuance, word choice, or how to use a Japanese expression naturally in conversation or writing.
---

# Japanese Idiom Explainer

## Core Approach

Explain the target expression as vocabulary-in-use, not as a dictionary entry. Prioritize what helps the learner choose and use the expression naturally.

For each expression, cover the most relevant angles:

- Meaning: give a concise Japanese-friendly definition and, when useful, an English gloss.
- Kanji and structure: break down characters or parts only when it clarifies the meaning or memory.
- Nuance: describe emotional tone, formality, strength, and whether it feels literary, conversational, stiff, old-fashioned, positive, negative, or neutral.
- Usage scenes: state where it naturally appears, such as daily conversation, essays, business writing, news, academic writing, fiction, or set phrases.
- Natural examples: provide sentences that show real usage, with brief notes on why each sentence works.
- Word choice: compare near-synonyms, related expressions, and common alternatives.
- Learner pitfalls: warn about unnatural collocations, register mismatch, mistranslations, or overuse.

## Response Shape

Default to Japanese explanations unless the user asks for another language. Keep the answer learner-friendly and concrete.

Use this structure when it fits:

1. **一言でいうと**: one-sentence core meaning.
2. **意味と分解**: explain meaning and kanji/parts.
3. **語感**: describe register, emotional color, and strength.
4. **使う場面**: list natural contexts and unnatural contexts.
5. **例文**: give 2-4 natural examples with short commentary.
6. **近い表現との違い**: compare likely confusing words.
7. **使い方のコツ**: give a practical learner takeaway.

Shorten the structure when the user asks a quick question. Expand it when the user asks for deep nuance, comparison, or writing help.

## Explanation Guidelines

Distinguish dictionary meaning from practical usage. If an expression has multiple senses, start with the most common modern meaning and then mention secondary meanings.

Be explicit about register:

- 会話向き
- 文章語
- ビジネスで使える
- やや硬い
- 文学的
- ニュース・評論で多い
- 皮肉っぽい
- 古風

Show collocations and sentence patterns when they are central:

- `〜を痛感する`
- `〜に陥る`
- `〜を余儀なくされる`
- `〜の兆し`

When comparing words, explain the difference through situation and speaker intent, not just abstract definitions.

## Example Quality

Make examples natural, modern, and varied. Include at least one practical sentence the learner could adapt.

Avoid examples that are grammatically correct but pragmatically odd. If the expression is formal, do not force it into casual dialogue unless explaining why that sounds unnatural.

When helpful, include a bad or awkward example and briefly fix it:

```text
不自然: 今日は友達と切磋琢磨して映画を見た。
自然: 彼とは互いに刺激し合い、切磋琢磨してきた。
```

## Handling Uncertainty

If the expression is rare, archaic, specialized, or context-dependent, say so. Ask for the source sentence when context is necessary to choose the right meaning.

If the user provides a sentence, analyze the expression in that sentence first before giving general explanation.

If the user asks whether their sentence is natural, answer directly, then offer a polished alternative and explain the difference in tone.
