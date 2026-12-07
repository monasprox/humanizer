# Writing patterns

Read this reference when rewriting prose or reviewing why prose sounds generated. It is adapted from [blader/humanizer](https://github.com/blader/humanizer) and Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

Use patterns as evidence, not a ban list. One deliberate dash, triad, heading, or formal word is not proof of artificial writing. Edit when the construction is automatic, repetitive, or poorly matched to the reader.

Do not optimize prose for detector scores, perplexity, burstiness, or a universal
quota for passive voice, hedges, sentence lengths, transitions, or personal
pronouns. Those measurements can reveal a passage worth rereading; they cannot
decide whether the passage is right for its meaning, author, field, or audience.

## Fidelity before fluency

Follow the rewrite scope in SKILL.md. The source is the object to edit, not
evidence of independently verified facts. In strict and editorial modes, preserve
the author's assertions even when their style is inflated; remove empty rhetoric
only when doing so does not erase a quantity, degree, comparison, stance or
rhetorical purpose. When evidence is missing, keep the attribution or original
confidence and flag a material concern separately instead of inserting your own
more plausible story. Do not introduce blanket skepticism or cautious wording
merely because it sounds more credible.

Use a lightweight source-to-draft mapping when the passage contains more than a
few claims:

- Anchor: the entity or event, claim, qualifier, attribution and protected span.
- Coverage: where the claim appears in the draft, with its original scope.
- Reverse check: identify draft claims that have no source counterpart. Remove
  them unless the user explicitly authorized new content.

A rewrite is not a summary. Length can change to remove actual redundancy, not
to make an arbitrary word target. A list can become prose in editorial mode,
but each item and distinction still needs a counterpart. Keep meaningful
headings, list structure, quotations and technical labels in strict mode unless
the user requests a different format.

## Strong patterns

Edit these on one clear occurrence unless the context makes them useful.

### Staging instead of stating

Remove openers that announce a point instead of making it: `let's dive in`, `here's the thing`, `real talk`, `to be clear`, `honestly?`, or their equivalents in the target language.

Before:

> Here's the thing: this isn't just a caching issue. It's a reliability problem.

After:

> Stale cache entries make the service return inconsistent results.

### Empty contrast

Watch for `not X but Y`, `not only X`, or a negative sentence followed by a positive restatement. Keep the contrast only if both halves carry information or correct a belief the reader is likely to hold.

### Dramatic closer

Remove a short final line that only repeats or labels the paragraph before it: `That is the real win`, `Let that sink in`, `This changes everything`.

### Inflated significance

Replace claims that ordinary events are `pivotal`, `transformative`, `a testament`, `a broader shift`, or `the future` with a concrete fact or consequence already in the source,
without dropping a substantive claim about significance.

### Borrowed authority

Do not use `experts say`, prestige outlet lists, follower counts, or unnamed critics as substitutes for a source and its actual claim. Never invent the source.

### Chat residue

Remove greetings, praise, canned agreement, process narration, and offers that are not part of the artifact: `Great question`, `Certainly`, `I hope this helps`, `Would you like me to continue?`.

## Cumulative patterns

These matter when several appear together or one is repeated.

- ideas forced into groups of three;
- every sentence using the same opening or length;
- dashes used as the default connector;
- stacked qualifiers that obscure the actual confidence level;
- passive voice that hides the actor;
- abstract AI vocabulary such as `delve`, `landscape`, `tapestry`, `robust`, `vibrant`, or `showcase` used in clusters;
- shallow `-ing` riders that add unsupported meaning;
- decorative bold labels, emojis, title case, or horizontal rules on every section;
- headings followed by a sentence that repeats the heading;
- documentation that narrates the previous draft instead of the current behavior;
- replies that re-explain shared context before reaching the decision.

## Vietnamese prose: look beyond translated AI vocabulary

Use idiomatic contemporary Vietnamese suited to the intended publication, field
and reader. For journalism, preserve named sources, reporting verbs, exact
figures and distinctions between a source's statement and the writer's view.
For technical prose, keep terms the audience needs, including English labels
and acronyms. For personal essays, preserve the author's deliberate emphasis
and irregularity. Do not import chat address, filler particles or the
assistant's own opinion into an article.

Look for recurrent structures rather than individual forbidden words:

- Inflated openings: "trước làn sóng ...", "trong bối cảnh ...", "đánh dấu bước
  chuyển mình", "mở ra kỷ nguyên mới". State the actual event or claim directly
  when that communicates the same thing.
- Default contrast: "không chỉ ... mà còn ...", "không nhất thiết ... nhưng ...",
  "không nằm ở ... mà ở ...", "câu hỏi không còn là ... mà là ...". Keep these
  when the contrast genuinely matters, not as a universal paragraph shape.
- Generic bridges: "sự thay đổi ấy", "câu chuyện ở đây", "điều đáng quan tâm
  hơn là", "trường hợp ... cho thấy mọi chuyện không nhất thiết ...". Prefer
  an actual relationship between adjacent ideas; often no bridge is needed.
- Manufactured endings: a new lesson, a vague "giá trị thực/bền vững", a
  motivational question, or the same "chọn bài toán, thử nghiệm, đo hiệu quả,
  mở rộng" prescription appended to unrelated texts. Preserve advice or a
  rhetorical question when it is the author's own point; otherwise do not add it.
- Calqued or overloaded phrasing: excessive "việc ...", noun chains, empty
  "giúp nâng cao ...", repeated topic restatement. Choose a clear subject and
  action already present in the source.

Examples (illustrative, not reusable templates):

> Trước áp lực cạnh tranh khốc liệt, công ty cho biết năng suất đã tăng hơn 20%
> sau khi đưa AI vào khâu điều phối.

Possible edit:

> Trong bối cảnh cạnh tranh gay gắt, công ty đưa AI vào khâu điều phối.
> Theo công ty, năng suất sau đó tăng hơn 20%.

The number, attribution, intensity and chronology survive. Do not convert
"tăng hơn 20%" to "cải thiện đáng kể", or imply a causal study was conducted.

> Việc ứng dụng AI vẫn khiến nhiều lãnh đạo e dè.

Possible edit:

> Nhiều lãnh đạo vẫn e dè khi ứng dụng AI.

Do not add that they lack money, staff or an implementation plan: none of those
reasons appears in the source.

Across consecutive rewrites of the same genre, reread available recent outputs
for recycled openings, transitions, contrasts and closing sentences. Change
them only when the current passage supports a better structure. If past
outputs are unavailable, do not claim a cross-document check.

## Vary rhythm through meaning, not random edits

Natural rhythm often changes because the writer is doing different things:
setting context, making a claim, qualifying it, giving an example, or landing a
point. Vary sentence length and structure where those functions change. Do not
alternate long and short sentences mechanically or fragment prose merely to
produce visible variation.

Read the draft at speaking pace. Repair places that force an unnatural breath,
hide the main verb, repeat the same launch, or connect ideas with a formal linker
that the relationship and genre do not need.

## Calibrate uncertainty instead of decorating with hedges

Hedging can express real evidential caution, disciplinary convention, or a
genuine alternative interpretation. It should not be added wholesale to make a
text appear thoughtful or human.

- Keep direct claims direct when the source supports them.
- Qualify the smallest claim whose evidence is incomplete.
- In academic writing, follow the target field's conventions and distinguish
  results from interpretation.
- When the requested task includes factual verification, check an accessible
  source instead of surrounding the claim with vague uncertainty. In a pure
  rewrite, preserve the source's own uncertainty and attribution; do not
  silently change its factual content.
- Do not add filler, hesitation, or competing viewpoints without a reason in the
  source, evidence, or task.

## Use concrete detail without inventing a life

Replace vague examples with real details already present in the source or
provided by the user. If a specific detail is necessary and absent, request it or
leave the claim general. Never invent a number, anecdote, memory, personal
experience, quotation, or citation to make prose feel authentic.

First person is appropriate when the author has supplied a viewpoint or
experience, the genre calls for an authorial position, or the assistant is giving
its own grounded assessment of the visible work. It is not a license to fabricate
biography or emotion.

When prose sounds abstract, look for noun-heavy descriptions of processes and
replace them where possible with an actor, a verb, an object, and a concrete
consequence. Preserve technical terms that the intended reader actually needs.

## Voice matching

When a reliable sample exists, preserve its deliberate quirks: sentence length, contractions, punctuation rate, preferred terms, uncertainty, humor, and asides. Do not erase a writer's specific detail or mixed feelings merely because they are irregular.

Do not add first-person reactions, memories, preferences, or experiences just because the target voice is personal. A source may justify style; it does not supply new facts.

## Rewrite method

1. List the claims and details the source actually contains.
2. Mark fixed spans before editing: names, numbers, dates, quotations, citations,
   formulas, code, technical terms, links, and required keywords.
3. Identify the few patterns doing the most damage.
4. Rewrite around the paragraph's or section's work instead of swapping synonyms
   or randomizing each sentence independently.
5. Compare the draft with the source for dropped or added claims and every fixed
   span. Preserve the distinction between findings, interpretation, examples,
   quotations, and hypothetical scenarios.
6. Check that uncertainty and first-person language are supported rather than
   added for texture.
7. Read for rhythm. Keep variation that serves meaning; remove variation
   manufactured to display personality.

Before release, repeat the mapping in both directions. A stylistically stronger
draft that loses a distinct claim, changes its scope or attribution, or invents a
conclusion fails in strict and editorial mode. Revise the affected passage and
check again. Shortening is allowed for genuine repetition or filler; do not
remove a substantive claim under the label of unsupported significance. A
material factual concern may be flagged separately, not silently edited away.
