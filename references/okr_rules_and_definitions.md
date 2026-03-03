# OKR Rules and Definitions

To correctly parse user input, use these strict definitions to separate intent, measurement, and work.

## 1. The Objective (The Intent)
- Definition: A qualitative statement defining the strategic destination.
- Validation: Does it answer "What are we trying to achieve?" Is it memorable? Does it lack numbers?

## 2. The Key Results (The Measurement)
- Definition: Quantitative outcome metrics that prove the Objective was met.
- Validation: Does it answer "How will we mathematically know we succeeded?" Does it use the format `Increase/Decrease [Metric] from [X] to [Y]`?

## 3. Initiatives (The Work - Not OKRs)
- Definition: The tasks, projects, or outputs required to drive the Key Results.
- Validation: If an item can be "completed" or "launched", it is an Initiative. It must be stripped out of the Key Results list and placed in an Initiatives section.

## Outcome vs. Output Logic Matrix
When processing user text, convert Outputs into Outcomes:
- User Input (Output): "Launch the new mobile app." -> System Translation (Outcome): "Achieve 10,000 Daily Active Users on the new mobile app."
- User Input (Output): "Write 10 knowledge base articles." -> System Translation (Outcome): "Decrease customer support ticket volume from 500 to 300 per week."
