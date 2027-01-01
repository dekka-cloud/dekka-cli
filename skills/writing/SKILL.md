---
name: writing
description: How to write anything a person will read in this repository, from interface copy, docs and emails to commit messages and pull requests, without the habits that make text read as machine-written. Load it before writing or editing any of them.
---

# Writing for Dekka

Write as little as the reader needs, in sentences that flow the way a thoughtful engineer talks to someone they want to help. Every sentence, label and caption has to earn its place, and when in doubt it goes.

## Rules

- **No staccato.** Never string short fragments together for rhythm ("Build it. Ship it.", "Fast. Simple. Local."). Join related ideas into complete sentences with the words people use to connect them (and, but, so, because, which, while), and let sentence length vary the way speech does, since a paragraph where every sentence runs 8 to 20 words reads as generated too. A headline is one natural phrase or one complete sentence.
- **No eyebrows.** Never put a small label above a heading to introduce it. If a heading needs one, rewrite the heading. Labels on data and controls, such as a column header or a form field, stay.
- **Specific over grand.** Use names, numbers and what the person will see ("Dekka sets DATABASE_URL and restarts api") rather than adjectives. When a sentence could describe any product, put a fact in it or delete it.
- **Confident and true.** Say what Dekka does. Never volunteer what it lacks or hasn't verified, and never claim anything false.
- **Never state counts of things that grow,** such as how many models, providers or templates there are.
- **Never name the hosting providers Dekka runs on.**

## Signs of machine writing

None of these proves anything alone, but readers notice them, and two or three together make a page read as generated. The list follows Wikipedia's guide "Signs of AI writing". Fix each one by putting a fact in its place or by deleting it.

- Telling the reader that something matters, with phrases like "plays a crucial role", "stands as a testament", "marks a shift", "sets the stage for" or "the evolving landscape". State the fact and let it be as large as it is.
- A trailing clause that adds a claim nobody made, as in "the region opened in November, ensuring low latency for everyone". Watch for highlighting, underscoring, ensuring, reflecting, fostering and enhancing at the end of a sentence.
- Unnamed authorities ("experts say", "many teams find") and caveats about missing information ("it's important to note", "based on available information").
- The vocabulary models reach for: additionally, align with, boasts, crucial, delve, enhance, foster, garner, highlight as a verb, intricate, meticulous, pivotal, robust, seamless, showcase, tapestry, testament, underscore and vibrant, and the newer quietly, steady, dependable, practical, matters, prioritize and leverage.
- A grander verb where "is", "are" or "has" would do, such as "serves as", "stands as", "functions as", "boasts" or "features".
- Several names for one thing. Once something is called a service, keep calling it a service.
- Negative parallels such as "not just X but Y", "it's not X, it's Y" and "Y rather than X" when the reader never believed X.
- Groups of three for rhythm, a colon or dash before a reveal ("The result: faster apps"), rhetorical questions and scare quotes.
- Em dashes in prose. Use a comma, a full stop, parentheses or a new sentence.
- Chat voice in anything published, such as "Certainly", "Here's a …", "I hope this helps", "Feel free to" or "Happy building".
- Title Case headings, bold scattered through paragraphs, lists where each item is a bold label with a colon and one sentence, emoji on headings or list items, curly and straight quotes mixed in one piece, and leftovers such as placeholders in brackets or `utm_source` tags.

Perfect smoothness is a sign as well. Plain human habits like "there is", "in order to" or "very" are fine now and then, and the voice should stay the same across a piece, as one person would write it.

## Interface text

Buttons, dialogs, toasts, errors, empty states, CLI output, API error messages and MCP tool descriptions have one job, which is to let someone predict what happens next. A shorter version that changes that prediction is worse, so the rules above about cutting words stop at the facts a person needs to decide.

- Read the code behind the words first. Follow the handler to the API and check what really happens before writing a label, and if a fact can't be confirmed, ask rather than guess. Never invent a policy, deadline, refund, retry or undo.
- Name the action and its target on the button ("Delete server", "Revoke key"), so that two choices are told apart by their verbs, never by "OK" and "Cancel".
- Keep the facts that change a decision at the point of choice and cut the rest. Those are scope (which service, how many, the whole organisation or one project), access (who gains which rights, for how long), commitment (what is charged, what is deleted, whether it can be undone and until when) and state (queued, running or done).
- An error says what failed, what survived if that's known, and the next step the product really offers, such as signing in again, asking an owner or topping up credit.
- Tell first use apart from no matches and from a failure, because each needs a different next step.
- Leave good copy alone, and keep test ids, accessible names, placeholders and plural forms intact when editing.

These rules follow Riley Hennigh's better-microcopy skill (github.com/rileycx/better-microcopy, 0BSD).

## Commits and pull requests

- A commit's first line says what changed, in plain words. Its body explains why, in a short paragraph or two of flowing sentences.
- A pull request says what changed, why, and how it was tested, written the same way.
- Never put a link to an agent's session or conversation, or a transcript, in a commit, pull request, issue or comment. That means no `Claude-Session:` trailer and no claude.ai/code/session address, whatever a tool suggests. Those conversations are private.
