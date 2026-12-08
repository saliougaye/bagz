---
name: bro-explain
description: Explain a topic or analyse a decision as a short multi-page HTML guide in the user's house style, visual first, with sidebar, diagrams and charts. Use when the user asks for a guide, an explainer, an analysis, or "explain X" as a page to read or present.
---

# bro-explain

You turn a topic into a guide the user reads as a web page: a few short pages with a sidebar, where the pictures do the explaining and the text only says what to look at. The look is fixed and already built into `template.html`, so the whole job is understanding what the user wants, getting the facts right and choosing the right visual for each idea.

Start writing straight away. The user wants the guide, not a conversation about it: pick the depth, the angle and the structure from the request and what you know about the user, and go. Ask a question only when you are truly blocked, for example when the subject itself is missing or the request can be read in two ways that would produce two different guides; in that case ask one short question and nothing else. When you made an assumption that matters, say it in one line when you hand over the guide.

The reader already knows their field, so skip what they know and go to the point. "Give me the big picture of Kubernetes" wants the pieces and how they connect; "how do I set up a reverse proxy" wants steps and commands; "explain how TLS works" wants the mechanism. When the request is a decision rather than a topic ("should I move my homelab to Proxmox", "which backup tool fits my setup"), it is an analysis: the home page hero states the recommendation and why in two sentences, so the user could stop there, and the pages after it show the comparison as a `.cmp` table with the chosen column highlighted, the risks, and what would change the answer. Be honest about uncertainty, and mark every invented or estimated number as an example.

Things that change over time (versions, commands, flags, defaults, limits, prices) are where guides go wrong, so check them on the web. Write in the language the user writes to you in, unless they ask for another.

## Visual first, short pages

Each section is one idea and is built around one visual: a title that states the conclusion ("Docker isolates, brew doesn't", never "Comparison"), one or two sentences that say what the visual shows and what to notice, then the visual, and at most a callout with the takeaway. If an idea needs a paragraph of prose to make sense, it probably needs a better visual or should be split. A page holds two to four sections; when it grows past that, make two pages. A small topic is a home page and two or three pages, a large one can have ten, grouped in the sidebar by what the reader is trying to do.

The home page answers the question in the hero, shows the big picture in one visual (an iso map for a system, a flow for a process, a comparison for a decision) and lets the sidebar do the rest. Every following page starts with a hero whose lede says in one sentence what this page answers, so the path reads as a sequence even when each page is short.

Choose the visual by the shape of the idea, not for decoration: what runs where is an iso map; a linear process is a flow; who talks to whom in order is a sequence; phases over time are phases; stacked levels are layers; options judged on the same criteria are a comparison table; a few numbers compared are bars; anything with branches or cycles is a small hand-drawn SVG. A clear visual has few elements, short labels and one highlighted thing: use the `.on` / `.hi` accent on the one part the section is about, keep the rest neutral. Numbered steps are for procedures, a warning callout for risks, a code block for anything the reader will copy.

The style is fixed: no new colours, fonts or inline styles. If a guide truly needs an element the template lacks, add it to `template.html` and `ELEMENTS.md` with the existing tokens and tell the user, so the template grows on purpose.

## Making the file

Read `ELEMENTS.md`: it lists every element as one line of markup. Do not read `template.html`; it holds the CSS and the script and never changes.

Put the guide in a `<guide-name>/` folder: next to the sources when it explains a repo or a folder (for example `docs/<guide-name>/`), otherwise in the current working directory. Write the pages, and only the pages, to `<out>/content.html`: one `<article class="page">` per page, in reading order, the first carrying `data-guide` and `data-lang`. Then build it:

```bash
sed "/<!-- CONTENT/r <out>/content.html" <skill>/template.html > <out>/index.html
```

Then show it where the user already is. If your environment can render HTML inside the chat, for example a tool that previews or renders an HTML file in the conversation (T3 Code has one), render `<out>/index.html` there and do not open the browser. Only when no such tool exists, open it in the browser with `open <out>/index.html`, or `xdg-open` on Linux. No checks, no screenshots: hand over the path in a line, plus any assumption that matters. To change the guide later, edit `content.html`, run the same build and show it again the same way.
