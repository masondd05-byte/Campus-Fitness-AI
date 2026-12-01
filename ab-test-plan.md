# CampusFit AI homepage A/B test
Plan prepared December 1, 2026. The November planning and launch dates were missed. Target completion is December 2 before 11 a.m. Central.

**Change and prediction.** The current homepage button says “Start Dorm Workout →”. Version B says “Start No-Equipment Dorm Workout →”. Both open dorm-workout.html. D2 identified “dorm room workout no equipment” as a target search. I predict more simulated students will choose the dorm guide first when the button makes the equipment requirement explicit.

**Method.** Before collecting data, randomly shuffle 50 A and 50 B assignments and save their order. Show the visible homepage text in document order, including link labels, in a fresh chat with memory off for each trial. Model and version label: OpenAI GPT-6.2, Instant, in ChatGPT Chat. Use the same selected model and default chat settings throughout, with no tools or prior messages. Pause if the model changes. Use exactly this user prompt followed by two newlines and the assigned page text:

You’re a college student living in a dorm and looking for a workout you can do between classes. Read this homepage. Which link, if any, would you open first? Give the link text and one sentence explaining your choice.

**Outcome and analysis.** Score 1 if the first choice identifies a link to dorm-workout.html (including the navigation, button, or dorm card), otherwise 0. Score ambiguous or missing choices 0 and retain them. Complete all 100 trials without interim comparisons. Compare the fraction scoring 1 in B versus A, report B minus A in percentage points and a two-sided Fisher exact test. A positive difference with p < .05 supports the prediction. Simulated first choices measure stated intent, not actual clicks. Save all answers and dated errors. Log interruptions with their date and resume with the same assignment if no answer was received.
