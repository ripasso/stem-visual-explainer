# STEM Visual Explainer

![IB DP](https://img.shields.io/badge/IB%20DP-SL%20%26%20HL-0b5394)
![Subjects](https://img.shields.io/badge/subjects-6-2ea44f)
![License](https://img.shields.io/badge/license-see%20LICENSE-lightgrey)

A Claude skill for IB STEM subjects (Physics, Chemistry, Biology, Computer Science, Math, ESS) that generates visual explanations for exam questions. The skill tells Claude to always build a diagram, graph, or animation before giving any written explanation.

## What the skill makes Claude do

- Loads the bundled IB syllabus reference to find the exact topic and HL/SL terminology for your question
- Searches revision sites (Save My Exams, Revision Village, Revision Dojo) for common mistakes and exam tips related to the topic
- Cites the syllabus reference at the top of every response, e.g. "IB Physics HL, A.2 Forces"
- Pulls out the concept being tested without solving it for you, so you work through the problem yourself
- Builds an inline visual first (diagram, graph, animation, interactive widget) using the actual values from the question
- Follows the visual with a worked analogy or real-world example, plus a step-by-step conceptual walkthrough
- Ends with an "IB Language" box: exact terms to use, terms to avoid, and what the command term expects
- Renders equations in LaTeX

## How to use

1. Download the skill file from this repo
2. In Claude, go to the Customise tab and click "Upload a skill"
3. Select the file

You can edit the skill after uploading to tailor it to your specific subjects or exam board. If you have ideas for improvements, open a Discussion on this repo.

## Why

In IB science, a diagram usually explains a question faster than a paragraph, and the marks depend on using the mark scheme's exact terms. This skill makes the visual come first and the IB language explicit, while leaving the actual working to the student.

## How a response is structured

```mermaid
flowchart LR
    Q["Exam question"] --> S["Syllabus lookup<br/>(e.g. IB Physics HL, A.2 Forces)"]
    S --> V["Visual first:<br/>diagram, graph or animation<br/>using the question's values"]
    V --> A["Analogy +<br/>step-by-step concept walkthrough"]
    A --> L["IB Language box:<br/>terms to use, terms to avoid,<br/>what the command term expects"]
```

## Subjects covered

Physics, Chemistry, Biology, Computer Science, Mathematics, Environmental Systems and Societies (ESS). Covers both SL and HL.
