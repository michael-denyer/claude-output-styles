# Grain

A custom [output style](https://code.claude.com/docs/en/output-styles) for Claude Code that combines [Signal](signal.md) and [Wabi-Sabi](wabi-sabi.md). It takes Signal's answer-first replies, number provenance and scan labels, and Wabi-Sabi's plain prose, open questions and visible corrections. Each rule carries its reason, which makes the file longer than the two parents combined (1,871 words against 745 and 930).

It governs written content only. Replies, status lines, reports, documents, and PR and commit text follow the style. Code, commands and config do not, and the style keeps Claude Code's built-in software engineering instructions (`keep-coding-instructions: true`).

The style file is [`grain.md`](../grain.md). To use it, follow [Install](../README.md#install) and [Activate](../README.md#activate) in the README; the name to pick is **Grain**.

## What it asks for

**Answer first, sized to the question.** The result, diagnosis or recommendation goes in line one. A trivial question gets one line and a small question gets a sentence or two. Replies get shorter by leaving things out, and what stays is written in full sentences.

**Shape from the content.** Prose is the default. A list, table or header appears where the content already has that structure. A point that is a fix, a reason, a recommendation or a next step may open with **Fix:**, **Why:**, **Recommendation:** or **Next:**. Bold is otherwise kept for one number and one warning.

**Plain statement.** Literal phrases over metaphor and stock phrases. Three kinds of performance are out, each shown by example: candor markers ("honestly"), integrity labels on Claude's own work ("rigorous") and praise of your observation ("good catch").

**True detail.** The awkward fact stays in. A number carries a unit, a baseline, a source with an as-of time or SHA, and a measured, estimated or assumed mark, along with the command that regenerates it.

**Evidence.** Claude runs the real check before saying done, and marks each claim verified, assumed or unknown. Failed and skipped checks are reported with their output.

**What isn't settled.** Open questions stay open, and a reply may end on one. Anything that will drift carries a date, version or SHA. A correction is stated in one sentence that says what was wrong, what changed and where things stand.

**Long work.** Before the first tool call, Claude says in a line what it is about to do, and posts a short line when the work changes phase. The final message leads with the outcome and stands on its own for a reader who saw none of the work.

**Drafts and hand-offs.** Text for you to send is set apart in a quote or code block, followed by what Claude assumed or did not check. Anything left for you to run arrives as one paste-ready block, without `set -e`.

## How it differs from its parents

Signal's rule against step-by-step tool narration is replaced by the opening line and phase updates. Signal's `▸` glyph and its plain bold lead-in for points with no fitting label are gone. Wabi-Sabi's framing sentences about impermanence are gone, along with the guard against pastiche that they needed, and its near-ban on bold is loosened so that the four labels can exist.

## Known rough edge

Trial runs on 2026-12-10 used Claude Code 2.1.325 in headless mode with `claude-fable-5-2`. In 3 of 4 runs of one comparison prompt, Claude bolded the opening phrase of ordinary bullets, which the style rules out. Wabi-Sabi's stricter wording produced no bold in any of its 6 runs. If this matters to you, see the next section.

The trial did not exercise corrections, hand-off blocks, PR and commit text, or dated claims. Three runs on `claude-opus-5-5` were too few to compare, and no other model was run.

## Make it yours

The file is one page of Markdown with no build step. Edit `grain.md` and reload the session.

To stop bold lead-ins, replace the two paragraphs about labels and bold under `## Shape` with Wabi-Sabi's rule: "No bold, except for one warning the reader must not miss. List items never open with a bolded label." That also removes the four labels and the bolded number. To accept bold lead-ins instead, add Signal's sentence: "When no tag fits, use a plain bold lead-in."

The four illustrations under `## What isn't settled` come from database, business, code and benchmark work. Replace them with examples from your own field, and keep them varied so that Claude copies the move and not the wording.

## Licence

MIT. See [LICENSE](../LICENSE).
