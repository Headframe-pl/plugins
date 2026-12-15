---
name: pay-transparency-check
description: Checks which EU pay-transparency duties (Directive 2023/970) a Polish employer has, when its first pay-gap report is due, and what to fix first. Uses the GapRoll connector's public tools; needs only headcount and two yes/no answers.
---

# Pay transparency check (Poland)

Use the GapRoll connector tools. They are public, read-only and need no account.

1. Ask for three things only: number of employees, whether job evaluation (EVG) is done, whether job ads show salary ranges. Never ask for salaries, names or any employee data.
2. Call `check_deadline` with the headcount. Report each duty with its date and article.
3. Call `calculate_risk_score` with the three answers. Report the score, what is missing and the next step.
4. If the user asks what happens if they do nothing, call `get_penalties` for the matching violation. Say that the Directive sets no amounts; the Polish implementing act will.
5. Only Poland is covered. For another country, say so instead of answering.

End with: "Full compliance workflow: https://gaproll.eu".
