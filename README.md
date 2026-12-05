# Speed points for GAP: proposal AUT-1 (CIVL 2027 Plenary)

This repository holds the Austrian proposal to introduce **speed points** as an optional alternative to time points in GAP scoring, together with a simulator that shows the effect on realistic tasks.

- **Read the proposal:** [AUT-1-Speed-points.md](AUT-1-Speed-points.md)
- **Try the simulator:** [speedpoints.wingspan.at](https://speedpoints.wingspan.at). Choose hang gliding or paragliding, set the penalty for not reaching goal, describe a field of pilots and compare GAP2026 scores with speed points, without the need for real tracklogs.

The proposal is still being developed, and we would like to shape it together with the **CIVL delegates** before the plenary. Your experience from competitions, scoring and safety is exactly what this proposal needs.

## Goal

Have this proposal in a finished state before Feb 1st.

## Who can contribute

Contributions are open to CIVL delegates and alternate delegates. But the entire repository is fully visible (transparent) to everyone on the internet.

To take part, send your GitHub username to the authors, Jochen Zeischka or Alexandra Serebrennikova (Austria), and we will add you as a collaborator. Creating a GitHub account is free: [github.com/signup](https://github.com/signup).

Everyone can read the proposal and use the simulator without an account. So, please gather feedback on this proposal from your pilots.


## 1. Raise an issue (the easiest way to help)

An issue is a short note on GitHub: a question, an objection, a suggestion or a problem you found. You don't need to know Git for this, and there are no wrong questions.

1. Open the [Issues](../../issues) tab and click **New issue**.
2. Choose a template:
   - **Feedback on the proposal**: questions, concerns, objections or ideas about the scoring rules.
   - **Simulator problem**: something in the simulator looks wrong or is unclear.
3. Write a clear title and describe your point. It helps a lot if you:
   - refer to the section of the proposal you are talking about (for example "Issue 2" or "A cap on the speed used for scoring");
   - describe the situation from a real competition, if you have one;
   - for scoring questions, give the simulator settings you used: sport, penalty, task distances and the lines of the field of pilots.
4. Click **Submit new issue**. We will reply in the issue, and others can join the discussion.

Please open **one issue per topic**, so each discussion stays focused and can be closed when it is resolved.

## 2. Prepare a pull request (to propose concrete wording)

If you already know how the text or the simulator should change, you can propose the change yourself with a pull request. The authors review it, discuss it with you if needed, and merge it into the proposal.

The simplest way works entirely in the browser:

1. Open [AUT-1-Speed-points.md](AUT-1-Speed-points.md) and click the **pencil icon** (Edit this file).
2. Make your changes. The document is written in Markdown: `## Heading`, `**bold**`, `- list item`. Formulas use GitHub's math syntax (`` $`v_{ref}`$ `` inline, ```` ```math ```` blocks for displayed formulas).
3. Click **Commit changes…**, choose **Create a new branch for this commit and start a pull request**, give the branch a short name (for example `penalty-wording`) and describe what you changed and why.
4. Click **Propose changes**, then **Create pull request**.

Please:

- consider raising an issue instead of just dropping a PR, so we can discuss together
- keep each pull request **small and about one topic**; it is easier to review and discuss;
- explain the **reason** for the change in the description, not only the change itself;
- link the related issue if there is one (write `Closes #12` in the description).

Changes to the simulator (`index.html`) are welcome too. Please open an issue first, so we can agree on the change before you put work into it.

## How we work

- The `main` branch is protected: every change, including our own, goes through a pull request.
- The authors review all issues and pull requests and aim to reply within a week.
- Discussions stay respectful and factual. We are all working towards fair and safe scoring.
- The Word version of the proposal for the plenary will be generated from the Markdown document at the end, so please only edit the Markdown file.

## Files in this repository

| File | Contents |
|---|---|
| `AUT-1-Speed-points.md` | The proposal (the version to edit) |
| `proposal-images/` | Figures used in the proposal |
| `index.html` | The speed points simulator, deployed to [speedpoints.wingspan.at](https://speedpoints.wingspan.at) |
