By Weng (Weng Fei Fung)

![Last Commit](https://img.shields.io/github/last-commit/Siphon880gh/skill-panel-experts/main)
<a target="_blank" href="https://github.com/Siphon880gh" rel="nofollow"><img src="https://img.shields.io/badge/GitHub--blue?style=social&logo=GitHub" alt="Github" data-canonical-src="https://img.shields.io/badge/GitHub--blue?style=social&logo=GitHub" style="max-width:8.5ch;"></a>
<a target="_blank" href="https://www.linkedin.com/in/weng-fung/" rel="nofollow"><img src="https://img.shields.io/badge/LinkedIn-blue?style=flat&logo=linkedin&labelColor=blue" alt="Linked-In" data-canonical-src="https://img.shields.io/badge/LinkedIn-blue?style=flat&amp;logo=linkedin&amp;labelColor=blue" style="max-width:10ch;"></a>
<a target="_blank" href="https://www.youtube.com/@WengTeachesCode/" rel="nofollow"><img src="https://img.shields.io/badge/Youtube-red?style=flat&logo=youtube&labelColor=red" alt="Youtube" data-canonical-src="https://img.shields.io/badge/Youtube-red?style=flat&amp;logo=youtube&amp;labelColor=red" style="max-width:10ch;"></a>

Panel of Experts writes a prompt for a panel of critics, runs that panel on the subject in front of you, and turns their feedback into one prioritized set of recommendations. You use it for a critical review of features, usability, content, a lesson plan, whether a business is sound, a technical design, an offer, a plan, or another subject that is already obvious.

This is one session, three to seven critics, and one prioritized set of recommendations. Do not deploy a large agent panel, peer-grade, or produce three options.

The skill is installed at `~/.agents/skills/panel-experts`.

## Name the subject

![Chat that names Desk Hours before the panel writes](docs/screenshots/subject.png)

Ask for a panel of experts, or ask for a review of what is already in front of you. Desk Hours, a time-off app, is the example in the screenshots. The request names features and usability, and Desk Hours is the app in the workspace, so that is the subject. When one subject is obvious, the panel reviews that subject. It asks only when two subjects are equally plausible and the wrong one would send the panel at the wrong thing.

The materials that subject lives in are read before anyone evaluates. In this example, that is the app.

## The prompt

![The features prompt, shown before the critics write](docs/screenshots/prompt.png)

The prompt is shown, then carried out. The features prompt above is used unchanged because the subject is the same as that prompt. Use a written prompt only when the subject is that prompt's subject. A new prompt is written in the same form. The fixed sentences stay word for word. What changes is the subject, the example roles, and, when one role has to look something up before judging, the research paragraph.

The research paragraph is included only when one role has to research before judging. Model that paragraph on the project manager paragraph in the features prompt. The role researches, clarifies, assesses, and checks. In the features prompt, that role is the project manager.

## Prompts already written

![Six prompts already in the skill, and who researches first](docs/screenshots/written.png)

The six above are the prompts already written. Same subject, same prompt, unchanged.

## Critics

![Project manager, employee, manager, and skeptic on Desk Hours](docs/screenshots/critics.png)

Three to seven critics. Each role is distinct and called for by this subject. The four above are the set for Desk Hours. Each critic is written in full before the next, and before the synthesis. From that role alone, each one covers what is strong, what is missing, what would fail in practice, and what needs to change.

When the prompt names a role that researches first, that role goes first. It does the research on the real subject and on comparable cases before the other critics write. Here that is the project manager.

## Recommendations

![One prioritized set of recommendations for Desk Hours](docs/screenshots/recommendations.png)

The panel's feedback becomes one prioritized set. The four above are the set for this example. The first one is the one to apply first.

## Commit, then apply

![A local commit of the recommendations before they are applied](docs/screenshots/commit.png)

A commit or a backup comes before the recommendations are applied to the thing that was reviewed. The commit above is the example. Nothing is pushed. When there is nothing to change, the prioritized recommendations are the result.
