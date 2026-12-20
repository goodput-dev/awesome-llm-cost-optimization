# Contribution guidelines

Thank you for helping to improve this list. Please read these guidelines before opening a pull request.

## What belongs on the list

An entry must meet all of the following:

1. **Open.** It is open source software with a licence approved by the OSI (or a comparable free licence), an open dataset, or a freely readable paper. Source-available projects under licences that restrict use (for example the Elastic License or the Business Source License) are not listed. Open-core projects are welcome when the linked repository's main code is under an open licence.
2. **Relevant to LLM cost.** It measurably lowers the cost of each useful LLM answer, or helps people see that cost: caching, prompt or context compression, distillation, quantisation, efficient serving, token counting, price data or cost tracking. General-purpose tools are included only when they have features aimed at LLM cost (for example per-request token and cost tracking).
3. **Active.** The repository has had commits in roughly the last 18 months and is not archived. Papers are exempt.
4. **Substantive.** It is not a marketing page, product landing page or hosted-service signup page. Commercial projects are welcome when the linked page is open source code.

## Entry format

```markdown
- [Name](https://link) - One factual sentence ending with a period.
```

- Use the project's own name and link to its canonical home (usually its repository; for papers, the arXiv abstract page).
- Keep the description to one sentence. Say what it is and what it does in plain language.
- Use neutral, factual wording. Avoid superlatives, marketing terms, benchmark claims and pricing or business language.
- Do not add badges, emoji or star counts.

## Ordering

Entries are ordered alphabetically by name within each section, ignoring case. Place your entry in the right position; do not append it to the end of a section.

## Pull requests

- **One entry per pull request.** This keeps review and discussion focused. Fixes to several existing entries (for example several broken links) may be grouped.
- Use a title of the form `Add <Name> to <Section>`.
- In the description, say why the item meets the criteria above, and link to evidence of recent activity (for example a recent commit or release).
- If no section fits your entry, explain in the pull request; new sections need at least three entries.

## Disclose affiliation

If you maintain, work for, or are otherwise affiliated with the project you are adding, say so in the pull request. Affiliated entries are welcome and are judged by the same criteria. The list maintainers mark their own projects with "(maintained by the list authors)" and projects of organisations run by the same people with "(maintained by the list authors' affiliates)".

## AI-assisted contributions

Pull requests written with the help of AI tools are fine. The human opening the pull request is responsible for it and must have opened every link and checked that each description is accurate.

## Link check

Every pull request runs an automated link check (`.github/workflows/links.yml`). It must pass before a pull request can be merged. The same check also runs weekly, and dead links found there are fixed or removed.

## License

By contributing, you agree that your contribution is released under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/).
