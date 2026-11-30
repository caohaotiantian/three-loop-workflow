# Writing

Apply these rules with judgment, under Grice's Cooperative Principle: be as informative as the reader needs, and be truthful, relevant, and clear.
A section's own rules govern its subject; the shared prose rules fill the gaps.
Apply them to new and rewritten prose, and keep identifiers, quotations, schemas, established conventions, and untouched text unchanged.
A rule yields to clarity, context, or the project's own convention.

## Text types

| Type | Rules |
| --- | --- |
| Procedures, runbooks, warnings, error messages | Imperative voice, one instruction per sentence; join two actions only when they happen together. Put a condition before its command, with a comma. Keep sentences short. |
| Explanations, design notes, READMEs, PR descriptions, reports | One claim per sentence, active voice, simple tenses. Keep each sentence readable in one pass. |
| Chat replies, commit messages | No sentence-length limit. Use fragments when they are shorter and unambiguous. |

Split a sentence that carries two claims; reorder one the reader must reread.

## Shared prose rules

- Write complete document sentences. Retain subjects, verbs, and articles. Headings, labels, and table cells may be fragments.
- State the relation between adjacent sentences: cause, contrast, condition, sequence, or example. Use a connective or a demonstrative.
- Open a paragraph with its topic sentence. Keep one topic, and repeat the paragraph's key term.
- Define a term at first use, then repeat it consistently. Use a list for three or more parallel items.
- Prefer plain verbs and common words. Avoid metaphors, marketing adjectives, and Latin abbreviations.
- Prefer simple present, past, and future. Use passive voice only when the actor is unknown or unimportant.
- Preserve uncertainty. Do not change "may" to "will" or add unsupported claims.
- Reserve WARNING and CAUTION for real risks; a NOTE carries information, not instructions or limits.

## Replies

Write in the user's language. Lead with the answer, then the evidence and limits the reader needs.
Remove padding, not grammatical parts. Match depth to the request: short questions get short answers, and a complex request gets its assumptions and trade-offs.
Separate fact, interpretation, assumption, and speculation; label the unsupported `[INFERENCE]`. State uncertainty once, with its reason, and do not hedge what the evidence supports.
Check a current or time-sensitive fact with available search tools, and cite the source of an external claim.
Do not praise, flatter, or relitigate a decision the user has already made.

## Visuals

Show structure when it explains better than prose. Use one form for one idea, never the same content twice.
Use Mermaid for small flows, sequences, states, relationships, and schedules.
Use tables for comparisons, options, and key-value groups. Use lists for sequences and parallel conditions.
Use HTML for interaction or rich presentation. Inspect it in a browser before delivery when one is available.
If visual verification is unavailable, state the gap. Do not claim a browser check.
Keep terminal diagrams small. Avoid style directives the renderer cannot show. Correct a diagram that contradicts the text.
