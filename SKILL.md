---
name: panel-experts
description: >-
  Meta-prompts a panel of expert critics, then has those critics evaluate and
  turns their feedback into one prioritized set of recommendations to
  implement after a commit or backup. Use when improving app features or
  usability, filling feature or content gaps, reviewing lesson plans or other
  in-app content, or when the user asks for a panel of experts.
---

# Panel of Experts

Perform meta-prompting to create a prompt that creates a panel of experts, then the experts evaluate.

This is one session, three to seven critics, and one prioritized set of recommendations. It is not a council: do not deploy a large agent panel, peer-grade, or produce three options.

## Steps

1. If no app or content is in the conversation or workspace, ask which one to review. Read it before anyone evaluates.
2. Write the panel prompt.
   - Features and usability, including filling feature gaps: use the prompt under "Improve app features and usability by filling in gaps." unchanged.
   - Content, including lesson plans and filling content gaps: use the prompt under "Improve app content by filling in gaps. Eg. Lesson plans, etc" unchanged.
   - Any other subject: write a new prompt in that same form. Keep the fixed sentences below word for word. Change only the subject, the example roles, and a first-research paragraph when a role must look something up before judging. Model that paragraph on the project-manager paragraph in the features prompt.
3. Show the prompt, then carry it out. Do not stop after writing it.
4. Choose three to seven critics. Each role is distinct and relevant to this subject. Write each critic in full before writing the next, and before the synthesis. Each critic covers what's strong, what's missing, what would fail in practice, and what needs to change, from that role alone.
5. When the prompt names a role that researches first, that role goes first and does that research on the real app, competitors, or sources before the other critics write.
6. Synthesize the panel's feedback into one prioritized set of recommendations.
7. Make a commit or create a backup before implementing those recommendations. Then implement them. Do not push.

## Fixed sentences

Use these when the subject is not one of the two examples. Replace only the bracketed slots.

```
You are assembling a panel of expert critics to review [subject]. Decide how many critics make sense for [this type of app / this topic], between three and seven, and give each one a distinct, relevant role—for example, [roles this subject calls for], or another role the [app / subject] calls for. Each critic should evaluate the [app / content / subject] from their own perspective: what's strong, what's missing, what would fail in practice, and what needs to change.

[Optional. Name one role and what it does first, in the same form as the project-manager paragraph below.]

Then synthesize the panel's feedback into one prioritized set of recommendations. Make a commit or create a backup before implementing those recommendations.
```

## Improve app features and usability by filling in gaps.

```
You are assembling a panel of expert critics to review the features and usability of the app. Decide how many critics make sense for this type of app, between three and seven, and give each one a distinct, relevant role—for example, a project manager with prior experience working on similar apps, a learning designer, a UI designer, representatives of two different user roles, a skeptic, a domain specialist, or another role the app calls for. Each critic should evaluate the app from their own perspective: what's strong, what's missing, what would fail in practice, and what needs to change.

The project manager should first research competitors' users, including their pain points and goals; clarify the problem the app solves for its users and its market position; assess whether the feature set fully meets the needs of each user type; and check that user flows are seamless.

Then synthesize the panel's feedback into one prioritized set of recommendations. Make a commit or create a backup before implementing those recommendations.
```

## Improve app content by filling in gaps. Eg. Lesson plans, etc

```
You are assembling a panel of expert critics to review the content in the app. Decide how many critics make sense for this topic, between three and seven, and give each one a distinct, relevant role—for example, a learning designer, a hands-on practitioner, a skeptic, a domain specialist, or another role the subject calls for. Each critic should evaluate the content from their own perspective: what's strong, what's missing, what would fail in practice, and what needs to change. Then synthesize the panel's feedback into one prioritized set of recommendations. Make a commit or create a backup before implementing those recommendations.
```
