# Worked examples

Two worked examples, one per Skill: the input, and the output format you should expect before installing anything. The scenario in each is a demo one — the output shape is what matters, and the numbers are illustration, not data.

---

## 1. `prompt-improver`

### Input

> write me a product description for my notion template

### What came back

**Diagnosis** — no context and no constraints. The model has to guess the product, the buyer, the price, and the format, so it will produce the average of all Notion template descriptions it has seen: "streamline your workflow", "all-in-one", "perfect for freelancers". Three specific gaps:

1. No buyer or trigger — nothing to make the copy feel addressed to anyone.
2. No format — description length, whether bullets or prose, character limit per marketplace.
3. No honesty rule — it will invent features and outcomes the template doesn't have.

**Rewritten prompt**

```
You are writing product copy for a Gumroad listing. Write as the seller, first person, no marketing voice.

PRODUCT: a Notion template that tracks freelance invoices and payment status (Sent / Viewed / Overdue / Paid) with a dashboard of what is owed this month. 14 pages, duplicate link only, no code. Price: $19.
BUYER: a freelancer with 3–10 clients who currently tracks invoices in a spreadsheet and occasionally forgets to chase one.
THE MOMENT THEY ARE IN: it is the 3rd of the month, rent is due, and they cannot answer "how much am I owed right now?" without opening four tabs.

TASK: write the listing description. One deliverable.

CONSTRAINTS
- 180–260 words.
- Open with the 3rd-of-the-month moment, not with the product name.
- No words from this list: streamline, all-in-one, effortless, seamless, game-changer, unlock, elevate, take your business to the next level.
- Only features listed above. If you want a feature I did not give you, write [NEED: feature] instead of inventing it.
- No testimonial, no "join 1,000+ freelancers", no countdown urgency.
- End with what the buyer does in the first 5 minutes after purchase.

OUTPUT FORMAT
1 paragraph (the moment), 1 short paragraph (what it does), 5 bullets (what's inside ≠ what it does), 1 line (first 5 minutes), 1 line (price + duplicate link).

FAILURE GUARDS
- If you catch yourself writing a generic benefit ("save time"), replace it with a specific consequence (you stop losing a day per month to chasing payment).
- If a sentence would fit any Notion template on Gumroad, delete it.

If you need a fact I have not given, ask before writing.
```

**What changed**

1. `a notion template` → named template, page count, price, delivery method. Without this every sentence is a guess.
2. Added the trigger moment (the 3rd of the month). This is where the first paragraph now lives; it also kills the generic opening.
3. Added a banned-word list. Negative constraints move the output further than positive instructions like "be conversational".
4. Added `[NEED: ...]` so missing facts surface instead of getting filled with plausible fiction.
5. Added a checkable test ("would this sentence fit any Notion template on Gumroad?") rather than "make it engaging".

**The two likely remaining failures**

1. It still drifts into listicle tone in the bullets — guarded by: "what's inside ≠ what it does".
2. It inflates the outcome of a $19 tracker ("stop losing money forever") — guarded by: "only features listed above" plus the specific-consequence rule.

**Test it**

- Normal input: run as written.
- Messy input: delete the BUYER line and re-run. It should ask who the buyer is, not invent "freelancers and small teams".

---

## 2. `social-repurposer`

### Input

A 1,400-word newsletter issue about why a $9 product outsold a $49 one for three months straight. The issue's argument: the $49 product required a decision, the $9 one required a click.

### What came back

**Atoms**

1. The $49 product needed the buyer to compare three plans; the $9 one had one button. — best for LinkedIn
2. "The cheaper product didn't win on price. It won on the number of decisions between seeing it and owning it." — best for X (quotable line)
3. Sellout happened on a Tuesday, not at launch, after one reply in a community thread. — best for Threads (a story with a turn)
4. Over 90 days: 61 sales at $9 vs 12 at $49 — best for LinkedIn, and it is the number that proves the argument
5. Refund rate was 4% on the $49 and 1.8% on the $9. — best for the newsletter only (it complicates the story; good for a follow-up)

**X** (241 characters)

> The $9 product outsold the $49 one for three straight months.
>
> Not because it was cheaper. Because the $49 one asked the buyer to compare three plans, and the $9 one asked for one click.
>
> Every plan comparison is a place to leave.

Alternative hook: "Cheaper didn't win. Fewer decisions did."

**Threads**

> Spent three months wondering why my $49 product was losing to a $9 one.
>
> Answer was dumb and obvious: the $9 page had one button, the $49 page had a comparison table.
>
> Have you ever abandoned a purchase purely because there were too many options to pick from?

**LinkedIn**

> For three months, my $9 product outsold my $49 product. 61 sales to 12.
>
> I assumed price. It wasn't price.
>
> The $49 page asked people to choose between three plans. The $9 page had one button. That was the whole difference — one page made the buyer do comparison work before they could buy.
>
> What I changed: killed two plans, kept the middle one, moved the feature list below the buy button.
>
> Conversion on the remaining plan went up, and revenue per visitor went up more than the price cut hurt.
>
> If a product is close to working and isn't, count the decisions on the page before you touch the price.

**Email intro**

> Last month I wrote about a pricing mistake I made for three months without noticing. This issue is the follow-up: what happened after I deleted two of the three plans, and the one number that made me stop blaming price.

**Don't post this**

- Atom 5 (refund rates) on X or Threads — a 4% vs 1.8% comparison needs a paragraph of caveats or it reads as a claim about quality. Newsletter only.
- Atom 4's numbers on Instagram without a visual — the whole point is the bar comparison, and text-only numbers get scrolled past.
- Atom 3 on LinkedIn — "it sold out on a Tuesday" is a nice beat with no business lesson, and LinkedIn readers will ask what the lesson was.

---

## What to look for in your own runs

- If `prompt-improver` gives you a prompt longer than one screen, it added context you don't need. Cut it back.
- If `social-repurposer` gives you five versions of the same post, the atoms were too thin — the source probably had one idea, not five. That's useful to know before you schedule a week of posts.
- Both Skills should occasionally tell you no. If they never do, you've edited the honesty rules out.
