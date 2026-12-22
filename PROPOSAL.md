# Proposal: keep questions and findings only in GitHub issues

Status: proposal for discussion. Nothing is decided and nothing is removed.
This file leaves the branch before a merge.

## Goal

- Open questions (Q) and findings (F) exist only as GitHub issues.
- The TO is a clean document that a reader can use on its own.
- REQ, AV, ADR, risk (R) and quality scenario (QS) numbers stay.

## What is in the repo today

Counted on `main`, commit `e42ca1c`.

| Item | Count |
|---|---|
| Mentions of a Q or F | 2,722 in 98 files |
| Links in running text, in brackets that hold only IDs | 649. A script can remove most of them |
| Links in running text, as part of a sentence, list or table | 550. A person or an agent must rewrite them |
| Mentions in the "Traceability" footers | 651 |
| Entries without an issue | 75: 57 closed findings and 18 answered questions |
| Issues that link to a Q or F page | 117. These links break if the pages go |
| ADRs with the status "waits for Q-…" | 3: ADR-0040, ADR-0041, ADR-0042 |
| ADRs with a Q or F in the line "Deliberation" | 30 |

These parts also depend on the Q and F pages: `gen_traceability.py` (CI
runs it), `coverage.md`, the page "How to trace", `mkdocs.yml`,
`STYLE.md` and `README.md`.

## Choices to make

Each choice has a suggestion. A suggestion is not a decision.

### 1. How does the TO show that something is open?

- (a) In plain words, without a number or a link. For example: "Who
  registers the service is not decided yet."
- (b) In plain words, with a link to the issue.
- (c) Not at all.

Suggestion: (a). With (b), the TO still depends on the issues. With (c), a
reader thinks that everything is decided.

### 2. Where do the 75 entries without an issue go?

- (a) Two closed archive issues: one for findings and one for questions.
- (b) One closed issue for each entry.
- (c) Only the git history.

Suggestion: (a). It keeps the text searchable, without 75 notifications.

### 3. Which number does a question or finding have?

- (a) Only the issue number. The labels show the type.
- (b) The Q or F number stays in the issue title.

Suggestion: (a) for new issues. Two numbers are in use twice today: Q-96
(#181 and #193) and F-104 (#171 and #184).

### 4. What happens to the reasons behind the ADRs?

An ADR often names a question or finding as its reason.

- (a) Write the reason in the ADR in one or two sentences.
- (b) Remove the reference only.

Suggestion: (a) if the ADR does not give the reason yet, and (b) if it does.

### 5. What happens to the other content on these pages?

- "Summary for the PSA" in `findings.md`: an issue, or a page of its own.
- `standards-feedback.md` (E1 to E10): it stays, or it becomes issues.
- `coverage.md`: it stays with only ADRs and requirements, or it goes.

No suggestion yet.

### 6. When does it happen?

- (a) After the open PRs that add Q or F lines: #9, #14, #18, #140, #199,
  #201, #202, and #124.
- (b) Directly after #124. The other PRs then remove their Q and F lines.
- (c) In parts, one section of the TO for each PR.

Suggestion: (b). With (a), new references keep arriving. With (c), the TO
follows two rules for some time.

## Possible steps

1. Agree on the choices with the authors of the open PRs.
2. Stop adding Q and F entries to the repo.
3. Save the 75 entries and the "Summary for the PSA".
4. Compare each open entry with its issue, and add what is missing. A word
   count finds no issue that is much shorter than its entry. That does not
   prove that the content is equal.
5. Remove the references that a script can remove. Rewrite the others.
6. Remove the four pages. Change the scripts, the navigation, `STYLE.md`
   and `README.md`.
7. Repair the links in the issues.
8. Add a check to CI that refuses a new Q or F number in `docs/`.

## Risks

- A sentence can lose its meaning when its reference goes. For example, a
  working assumption can start to read as a decision. A review must look
  for this.
- Other sites can link to the Q and F pages. Check GBO-PSA and GBO-GO first.
- The open PRs get merge conflicts.
