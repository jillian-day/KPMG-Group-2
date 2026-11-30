# Lab 8: AI Social Media Assistant

**Author:** Aiden Kortze
**Course:** IS 3060, Fall 2026
**Completed:** November 4, 2026

## Summary

A ChatGPT Project that acts as a social media drafting assistant for Patagonia, focused on care, repair and useful community content. It combines a reusable organization brief (knowledge base) with structured user inputs (platform, audience, objective, tone, call to action and creativity). It returns a reviewable draft: post copy, hashtags, an original image concept with alt text, and a review note. Every draft requires human approval, and nothing was published.

**Recommendation to management:** run a limited internal drafting pilot, with a human editor approving every post. Keep an approved fact register, documented reviews, restricted inputs and a revision log before considering broader use.

## Artifacts in this folder

| File | Contents |
|------|----------|
| `Lab8_AI_Social_Media_Assistant_Evidence.pdf` | The full 12-page Lab 8 report, with all screenshots and evidence |
| `AGENTS.md` | Reusable assistant instructions, including the version 3 review controls |
| `Patagonia-Public-Source-Organization-Brief.txt` | Public-source organization knowledge and approved facts |

## Recreate the assistant

1. Download `AGENTS.md` and `Patagonia-Public-Source-Organization-Brief.txt` from this folder.
2. Create a new ChatGPT Project (or equivalent AI workspace).
3. Copy the contents of `AGENTS.md` into its project instructions and upload the organization brief as a knowledge file.
4. Start a conversation using the sample request below. Review the draft before any publication.

**Sample request:** Platform: Instagram; audience: college students who hike; objective: repair awareness; tone: friendly; creativity: medium; topic: gear repair; approved facts: the Patagonia repair page offers DIY repair guides; call to action: visit https://www.patagonia.com/repairs/.

This is a classroom prototype, not an official Patagonia service. The repository files are sufficient to recreate it without access to the original private ChatGPT Project.

### What the PDF covers

| Evidence the lab requires | Where it is in the PDF |
|---------------------------|------------------------|
| Organizational brief and social strategy | Page 1 |
| Social media information-system workflow diagram (inputs, processing, outputs, control, feedback) | Page 2 |
| ChatGPT Project setup and knowledge-source file (`Patagonia-Public-Source-Organization-Brief.txt`) | Page 3, Figure 1 |
| Complete Project instructions, including structured input questions and the required output format (versions 2 and 3) | Page 4 |
| Screenshot of the saved Project instructions | Page 5, Figure 2 |
| Four test cases across different platforms, audiences, tones, objectives and creativity levels | Pages 6–9, Figures 3–6 |
| One testing failure and the fix to the instructions | Page 10, Figure 7 |
| Sources, validation and the independent character-count check | Page 11 |
| Reflection, management recommendation and learning-outcome connection | Page 12 |

### Test cases

| # | Platform | Audience | Objective / tone / creativity | Result |
|---|----------|----------|-------------------------------|--------|
| 1 | Instagram | College students who hike | Repair awareness; friendly; medium | Passed. Human edit: reduce emoji use |
| 2 | LinkedIn | Apparel industry professionals | Brand trust and care awareness; professional; low | Passed. Human edit: shorten the introduction |
| 3 | Facebook | Local outdoor community | Community engagement; warm and light humor; high | Flagged: "mystery stain" and "bonus points" were removed, and the prompt was updated to version 3 |
| 4 | X | Busy outdoor customers | Product-care education and link clicks; practical; low | Passed. Character count checked separately |

## Reviewer access

The evidence PDF, reusable instructions and public-source organization brief are stored directly in this folder. Reviewers can assess the design, test cases, revisions and governance controls without signing into the author's ChatGPT account.

## Connection to the WOC project

This lab shows how an AI assistant can be governed in practice: approved knowledge, structured inputs, human approval, and a feedback loop that updates the prompt after a failure. The same controls apply to any AI or automation the team recommends for WOC.
