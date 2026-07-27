# STEM Visual Explainer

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

## Examples

The screenshots below show what Claude generates: syllabus-linked visuals, IB mark scheme language, and callouts for common mistakes and misconceptions.

## Subjects covered

Physics, Chemistry, Biology, Computer Science, Mathematics, Environmental Systems and Societies (ESS). Covers both SL and HL.
