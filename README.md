# GreenSpec AI

**Material Design Studio · Group 1 university project**

GreenSpec AI helps product designers and small manufacturers compare materials before they commit to a design. It brings four environmental indicators together so a team can see where a material performs well and where it has drawbacks.

## How a designer uses it

1. Describe the product, its primary material, manufacturing process and target market.
2. Review embodied carbon, recyclability, energy demand and water demand.
3. Compare materials from a 25-material library, explore alternative production methods and review regulatory guidance for the target market.

## How the scoring works

The Python scoring engine converts measurements in different units into comparable scores using piecewise-linear normalisation. Each indicator has reference points. When a measurement falls between two points, the engine calculates its score along the straight line connecting them.

**Gemini does not calculate the scores.** It suggests design alternatives. If the AI service is unavailable, the app uses curated recommendations and the same scoring engine continues to run.

| Component | Role |
| --- | --- |
| Python and Streamlit | Product inputs, assessment results and comparison views |
| Material reference database | Environmental data for 25 materials |
| Scoring engine | Repeatable indicator scores for the same inputs |
| Google Gemini and offline rules | Suggestions for material and manufacturing changes |

## Scope

GreenSpec AI supports early design decisions. A complete life-cycle assessment and a determination of regulatory compliance require further evidence.

## Project credits

GreenSpec AI was developed by Group 1 for the BBA23OE1 Project Management course. This repository documents the team project based on our final report. It contains no source code.
