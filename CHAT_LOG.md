# Chat Log

## Interview: Jobs and Problems

The interview was conducted one question at a time. The answers below summarize the user's responses; no employer or client names, private numbers, documents, or identifying data are included.

1. **What work have you done repeatedly, and what are you unusually good at?**  
   The user has repeatedly managed daily small-business retail operations and built an engaged social media audience around education and lifestyle advice. A particular strength is recognizing recurring questions and turning answers into structured content and checklists.

2. **Which recurring question wastes time or causes confusion?**  
   People often ask how to choose a program or module track and prepare an application timeline. They struggle to match their background to options, understand prerequisites, and track submission deadlines and small requirements.

3. **What causes the most confusion, and what is missing from existing advice or tools?**  
   Comparing many options and unclear prerequisites are the biggest problems, followed by deadline overload. Current information is scattered across brochures, generic posts, and spreadsheets. The missing tool would filter options based on a person's background and turn a chosen path into a personalized timeline.

4. **What single decision should an ideal tool make?**  
   Which track to choose.

5. **What is the minimum useful input and action-ready result?**  
   Inputs: career stage, broad industry background, main goal (such as a career switch, leadership growth, or entrepreneurship), weekly time availability, and target start window. The result should be one top track, a brief fit explanation, missing prerequisites, and the exact next three steps to take this month.

6. **What would make the recommendation trustworthy?**  
   Citations to source requirements.

7. **Would users use it once or return as circumstances change?**  
   Primarily as a one-time decision aid.

8. **How should users provide their background?**  
   Through guided questions.

9. **What should happen when the match is uncertain?**  
   Show a small set of plausible tracks and make the uncertainty clear.

10. **How should access and payment work?**  
    Offer a free anonymous assessment with a paid detailed report.

## Product Ideas Considered

### 1. TrackMatch

- **User:** Prospective program applicants comparing several tracks.
- **Job:** Turn career stage, background, goals, time, and start timing into one recommendation with missing prerequisites.
- **First ugly version:** A short guided questionnaire, a static JSON/CSV track catalog, simple rule-based scoring, a top recommendation with a brief explanation, a prerequisite checklist, and the next three steps. Link requirements to their sources. Offer the anonymous assessment for free, with an optional paid detailed PDF report.

### 2. DeadlineProof

- **User:** Applicants who have selected a track and worry about missing requirements.
- **Job:** Turn a chosen track into a step-by-step submission plan.
- **First ugly version:** Select or enter a track, provide a target start window, generate a dated checklist by working backward from deadlines, and provide browser reminders and a printable timeline. Begin with a manually curated catalog and verify its links.

### 3. RequirementCompare

- **User:** People deciding among a small set of similar programs or modules.
- **Job:** Make important differences clear without having to reconcile scattered brochures.
- **First ugly version:** Enter up to three tracks manually and compare prerequisites, workload, eligibility, and goals in a table. Highlight strengths and weak matches, put a source link beside each requirement, and allow PDF export. Use curated sample data rather than automated scraping.

## Final Decision

The user chose **TrackMatch**.

**One-sentence pitch:** For prospective program applicants comparing several tracks, my product turns career stage, background, goals, time, and start timing into one recommendation plus missing prerequisites.

### First 15-Hour MVP

- Use a guided questionnaire for career stage, broad background, goal, time availability, and start window.
- Use a static, locally curated track catalog and straightforward matching rules.
- Recommend one top track, explain why it fits, list missing prerequisites, and give the next three steps.
- Cite requirements and recommendation claims with visible source links.
- Show uncertainty rather than overstating a weak match.
- Offer a free anonymous assessment and an optional paid detailed report.
- Keep the implementation focused: no accounts, complex dashboards, comparisons, or automated scraping.

### Goal for Tonight

Set up the project with clear agent guidance and a written product scope so implementation can begin from a shared understanding.
