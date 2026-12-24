# Reddit

Claude's tools cannot read Reddit, so this came from two places: one full thread I pasted, and a third-party research tool I ran with prompts Claude wrote. GummySearch, which I meant to use, shut down on 1 Dec 2026.

Raw inputs are in `../raw/`.

## The thread I pasted (solid)

r/malefashionadvice. Title, roughly: is it just me, or do men's outfits rely on layers, which makes them impractical in warm weather. Posted about five months before 23 Dec 2026. 913 upvotes, 114 comments, top reply 468 upvotes.

The poster's complaint: take the layers off and you are "just a dude in a shirt, nothing interesting".

Claude's hand count of about 62 substantive comments. A comment can sit in more than one row.

| What the comment says | About |
|---|---|
| Options exist (prep, resort, tropical styles) | 23 |
| Names linen | 20 |
| Agrees summer is harder or more boring | 16 |
| You can still layer, with lighter fabrics. Every example is linen or seersucker | 15 |
| Body: layers hide fat, "get jacked" | 10 |
| Denies the premise | 5 |
| Layers are impossible in real heat | 5 |

What it shows:

- The complaint is common and men state it outright.
- Style hobbyists already believe in a summer layer. For them the idea is not counterintuitive. They just have only linen and seersucker to do it with.
- So the unmet part is the look, not the layer.
- One overweight commenter: "Layers suck." The doubt is strongest in my own first customer.
- A detailed comment makes the weave point: fresco, hopsack, tropical wool and panama weave are open weaves, and weave matters more than fibre.
- Competitor named: Billy Reid Woodsman Jacket in cotton seersucker.

## The tool outputs (unverified)

Treat every number here as a lead, not a finding.

Why: the tool returned different thread sets between runs; it gave wrong dates (it dated the thread above to Feb 2026); one "2,000 upvotes" claim could not be checked; it showed only 4 of 48 rows and then 7 of 108; one quote had a bracketed insertion; several quotes read as too polished; it called a hypothesis "supported" on 51% against 46%.

### Run 1: my five assumptions

- A1 heat is a problem: marked supported.
- A2 few options: marked supported.
- A3 bigger guys hit harder: supported, moderate confidence.
- A4 linen is a default: mixed.
- A5 men keep a layer on to cover up: thin evidence.
- Linen, n=48: likes 42%, tolerates 38%, refuses 20%. Complaints: wrinkles, cheaply made, scratchy.
- Its warning: the look is easy to copy with $40 mass-market linen-blend overshirts.

### Run 2: linen sentiment

108 comments from 26 threads, 2024 to 2026.

- Loves 18, likes 32, tolerates 36, refuses 19, neutral 3.
- Shopping threads 70% positive. Doubt threads 72% negative or mixed.
- Complaints: wrinkle 48, baggy or no structure 31, beachy 15, care 12.
- Praise: cooling 64, looks good 22, ages well 8.
- Critical comments averaged 28 upvotes against 14 for positive ones.
- Bigger men, n=22: 14 tolerate, 6 like, 2 refuse.
- Open layering: 9 love it, 5 find it too hot.

Claude's recut: about 17% are attached to the look, about 63% wear it for the cooling, about 18% refuse it.

My own read: "some people like linen simply because they survive the heat". The praise count (cooling 64, looks 22) fits that.

## Where Claude got it wrong

- Claude first said the key number was how many men keep a jacket on versus give it up. I rejected it: nobody says that about a product they do not know exists, and it measures behaviour with hot jackets.
- Claude then said men would not state "I gave up" outright. The thread shows they do, in the title.
- Claude said Reddit timing matched Google Trends, then withdrew it because the tool's dates were wrong.

## The prompts

- Run 1's full prompt is at the top of `../raw/2026-12-23-reddit-tool-output-1-assumptions.txt`.
- Run 2 asked for every linen comment sorted into loves, likes, tolerates, refuses, with reason codes, split by thread type, garment, upvotes and body size. The prompt text was not saved.

## If I redo this by hand

Search Reddit directly for: linen alternative, hate linen, summer layering, overshirt summer, chore coat summer, big guy summer, fat guy summer clothes, miss fall clothes. Subreddits: malefashionadvice, mensfashion, BigMensFashion, navyblazer, AskMen, plus Austin, Dallas, Houston, Atlanta, Miami, Phoenix, nyc. Tally by hand and keep the links.
