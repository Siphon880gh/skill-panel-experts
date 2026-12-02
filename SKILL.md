---
name: panel-experts
description: >-
  Meta-prompts a panel of expert critics for the subject the user is
  evaluating, then has those critics evaluate and turns their feedback into
  one prioritized set of recommendations to implement after a commit or
  backup. Use when the user wants a panel of experts or a critical review of
  features, usability, content, lesson plans, whether a business is sound, a
  technical design, an offer, a plan, or another subject that is already
  obvious.
---

# Panel of Experts

Perform meta-prompting to create a prompt that creates a panel of experts, then the experts evaluate.

The subject is whatever the user is trying to evaluate. Features and content are two cases. A business, a technical design, an offer, a plan, a process, or anything else in front of you is a case too.

This is one session, three to seven critics, and one prioritized set of recommendations. It is not a council: do not deploy a large agent panel, peer-grade, or produce three options.

## Steps

1. Name the subject from the request and the work in front of you. When one subject is obvious, review that subject. Do not offer choices. Ask only when two subjects are equally plausible and the wrong one would send the panel at the wrong thing.
2. Read the materials that subject lives in before anyone evaluates. That may be an app, content, a business model, a design, a plan, or something else.
3. Write the panel prompt.
   - When an example below is the same subject, use that prompt unchanged.
   - A nearby example is not a match. Write a new prompt in the same form. Keep the fixed sentences word for word. Change the subject, the example roles, and, when one role must look something up before judging, the first-research paragraph. Model that paragraph on the project-manager paragraph in the features prompt: the role researches, clarifies, assesses, and checks.
4. Show the prompt, then carry it out. Do not stop after writing it.
5. Choose three to seven critics. Each role is distinct and called for by this subject. Write each critic in full before writing the next, and before the synthesis. Each critic covers what's strong, what's missing, what would fail in practice, and what needs to change, from that role alone.
6. When the prompt names a role that researches first, that role goes first and does that research on the real subject and on comparable cases before the other critics write.
7. Synthesize the panel's feedback into one prioritized set of recommendations.
8. Make a commit or create a backup before implementing those recommendations. Apply them to the thing that was reviewed. When there is nothing to change, the prioritized recommendations are the result. Do not push.

## Fixed sentences

Use these when no example below is the same subject. Replace only the bracketed slots.

```
You are assembling a panel of expert critics to review [subject]. Decide how many critics make sense for [this subject], between three and seven, and give each one a distinct, relevant role—for example, [roles this subject calls for], or another role the subject calls for. Each critic should evaluate [the subject] from their own perspective: what's strong, what's missing, what would fail in practice, and what needs to change.

[Include this paragraph when one role must research before judging.]
The [role] should first research [comparable cases and what matters in them]; clarify [the outcome this subject is supposed to produce]; assess [whether it actually produces that outcome]; and check [the failure that would show up in practice].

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

## Judge whether the business is sound.

```
You are assembling a panel of expert critics to review whether the business is sound. Decide how many critics make sense for this business, between three and seven, and give each one a distinct, relevant role—for example, an operator who has run a similar business, a buyer who would pay for it, a skeptic, a financial analyst, a domain specialist, or another role the business calls for. Each critic should evaluate the business from their own perspective: what's strong, what's missing, what would fail in practice, and what needs to change.

The financial analyst should first research comparable businesses, including how they make money and where they fail; clarify who pays, for what, and why they would keep paying; assess whether the revenue, costs, and margins hold up; and check that the business still works if a key assumption is wrong.

Then synthesize the panel's feedback into one prioritized set of recommendations. Make a commit or create a backup before implementing those recommendations.
```

## Review a technical design.

```
You are assembling a panel of expert critics to review the technical design. Decide how many critics make sense for this system, between three and seven, and give each one a distinct, relevant role—for example, an engineer who has shipped a similar system, an operator who will run it, a skeptic, a security specialist, a domain specialist, or another role the system calls for. Each critic should evaluate the design from their own perspective: what's strong, what's missing, what would fail in practice, and what needs to change.

The engineer should first research how comparable systems are built, including the failures that show up in production; clarify the job the system has to do and the constraints it has to live with; assess whether the design meets those constraints; and check that the risky parts can be built, operated, and changed.

Then synthesize the panel's feedback into one prioritized set of recommendations. Make a commit or create a backup before implementing those recommendations.
```

## Review an offer or its pricing.

```
You are assembling a panel of expert critics to review the offer and pricing. Decide how many critics make sense for this offer, between three and seven, and give each one a distinct, relevant role—for example, a buyer of this kind of offer, a marketer who has sold something similar, a skeptic, a pricing specialist, a domain specialist, or another role the offer calls for. Each critic should evaluate the offer from their own perspective: what's strong, what's missing, what would fail in practice, and what needs to change.

The pricing specialist should first research how comparable offers are packaged and priced, including what buyers compare them with; clarify the job the buyer is hiring the offer to do; assess whether the package, the price, and the proof match that job; and check that a real buyer can understand the offer and decide.

Then synthesize the panel's feedback into one prioritized set of recommendations. Make a commit or create a backup before implementing those recommendations.
```

## Review a plan.

```
You are assembling a panel of expert critics to review the plan. Decide how many critics make sense for this plan, between three and seven, and give each one a distinct, relevant role—for example, the person who has to carry the plan out, a person who has executed a similar plan, a skeptic, a domain specialist, or another role the plan calls for. Each critic should evaluate the plan from their own perspective: what's strong, what's missing, what would fail in practice, and what needs to change.

The person who has executed a similar plan should first research how comparable plans played out, including where they slipped; clarify the outcome the plan is supposed to produce and by when; assess whether the steps, owners, and resources can produce that outcome; and check that the plan still works when a step takes longer or a dependency fails.

Then synthesize the panel's feedback into one prioritized set of recommendations. Make a commit or create a backup before implementing those recommendations.
```
