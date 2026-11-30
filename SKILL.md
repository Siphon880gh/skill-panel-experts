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

## Steps

1. If no app or content is in the conversation or workspace, ask which one to review. Read it before anyone evaluates.
2. Write the panel prompt.
   - Features and usability, including filling feature gaps: use the prompt under "Improve app features and usability by filling in gaps." unchanged.
   - Content, including lesson plans and filling content gaps: use the prompt under "Improve app content by filling in gaps. Eg. Lesson plans, etc" unchanged.
3. Show the prompt, then carry it out. Do not stop after writing it.
4. Synthesize the panel's feedback into one prioritized set of recommendations.
5. Make a commit or create a backup before implementing those recommendations. Then implement them. Do not push.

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
