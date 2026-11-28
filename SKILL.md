---
name: penpot-design
description: Create, refine, or critique UI boards and prototype flows in Penpot. Use for theme exploration, comparing and combining design alternatives, and carrying a chosen direction through related screens.
---

# Penpot design

Own the design decisions the user has delegated. For an assessment, inspect the design and give a recommendation. For an edit, take it through rendering, critique, correction, and verification. If the user asks to choose between alternatives, preserve that decision for them.

## Establish the task

Identify the Penpot file, page, affected boards, and the job someone is trying to finish. For existing designs, inspect the current board and its adjacent states. Use the project's workflow, implemented behavior, and accepted design references to resolve questions. During a redesign, the existing app tells you which actions and outcomes people rely on. The brief determines how freely you can change their presentation. Keep exploratory proposals visibly separate from the accepted flow.

## Start from a blank canvas

When the user wants to discover their preferences through examples, start with the task, the content people will see, and the decision they need to make. Get these from the brief or product where available. Choose an informative screen and make realistic boards the user can react to. Choose the initial visual directions yourself. If the user sets aside an existing visual guide, treat its styling as open for this exploration and preserve the product behaviors the brief still calls for.

Give each direction a reason someone might want it. For a class finder, one board might start with the evenings a learner is free, while another starts with the subjects they want to study. If the question is purely visual, keep the interaction comparable and explore type, surfaces, spacing, and controls. Accept reactions in everyday language, including a preference for parts of different boards. Translate a reaction into a design hypothesis and test it in the next render. Once a direction emerges, try it on a second screen with different demands before extending it through the flow. Reopen exploration on another screen when its task exposes a fresh decision.

## Explore when there is a decision to make

For a focused fix, edit the affected design directly. For exploration, frame a specific question that a board can answer. Use representative content and the same task across candidates. Vary layout and visual treatment enough to expose a meaningful tradeoff. Introduce a new interaction when that interaction is part of the question.

If the user asks to see three alternatives, deliver three credible, individually reviewed boards with names they can use to select pieces. Explain what each buys, what it costs, and which you recommend. If the user delegates the choice, explore as far as needed, select or combine the strongest ideas, and carry the result forward. A round of exploration does not require a vote.

Isolate what makes a candidate work. If someone likes a timetable because lesson duration is easy to read, try that duration treatment in their preferred weekly layout. Render two short lessons back to back to see whether it still works. When borrowing a component, preserve its purpose and adapt its shape, spacing, and states to the receiving board. Render the combination before settling on it.

## Make and test a design judgment

For each concern, identify what a person would miss, misread, or struggle to do. Choose the principles that help resolve the concern.

- **Hierarchy and proximity.** Read the screen in task order. Place a choice near its consequence. On a reservation form, place the return date where someone chooses how long to borrow an item.
- **Affordance and feedback.** Make an action distinguishable from a filter, a status, and a selected value. Show which object an action affects and what changed afterward. Where color conveys a decision, check whether a second cue still communicates it against realistic content.
- **Language and recovery.** Read the copy with the surrounding controls visible. Remove repeated information when the remaining cue is sufficient. At a failure, say what happened, what was preserved, and which recovery action is available, as supported by the product.
- **Craft and consistency.** Evaluate type, palette, spacing, borders, and iconography as a composition at viewing size. Carry established roles through shared styles, tokens, or components where appropriate. Allow state-specific layouts when content appears or disappears. Treat prior aesthetic feedback as evidence for its context.

When the user questions a choice, inspect the board and test the objection. Keep a defensible choice or revise it and explain the concrete reason. Decide routine, reversible issues independently. Ask one focused question when plausible answers would materially change the product behavior or the direction of subsequent work, available evidence cannot settle it, and the user has retained that decision. Show the smallest comparison that exposes the tradeoff and give a recommendation.

## Verify and finish

Inspect the rendered board at its intended size. Use the content or state most likely to expose the issue, such as a long venue name, a fully booked day, or two consecutive appointments. Fix concrete defects and inspect the result again. Scale the checks to the edit.

When promoting an exploration, compare the rendered destination directly with the approved board. Trace affected variants and component instances for lost hierarchy, stale copy, or outdated styling. Where interaction changed, exercise the prototype from its entry point through the intended result, including keyboard or return paths when relevant and supported. A configured link establishes wiring. A successful walkthrough establishes observed behavior.

Finish when the requested deliverable is present, affected states preserve the chosen behavior, and inspection reveals no concrete issue another pass would address. Hand back the board or flow by name, the consequential decision, what you verified, and any specific gap. If access prevents a check, identify the exact board or interaction still unverified.
