# MTH 101 Study Partner — Verbatim Source Specification & Locked Decisions

> **Selective Reference Archive — Do NOT Load on Every Routine Turn**
>
> This file preserves the user's exact original specification, confirmed discovery choices, and subsequent refinements verbatim so fine-grained details (exact copy, pricing, form fields, acceptance tables, and edge cases) are never lost to summarization.
> - **When to read:** Consult the relevant section(s) selectively when `/architect` drafts a new phase or feature blueprint in `context/blueprints/`, when `/review` audits milestone requirement completeness, or when resolving an ambiguity not spelled out in `context/project-overview.md`.
> - **Authority rule:** Where later user instructions, approved blueprints, `context/*` architecture rules, or the **Locked Discovery Decisions / Refinements** below conflict with the raw original specification text, the newer locked decision wins.

---

## 1. Locked Discovery Decisions (Override Conflicting Original Spec Text)
1. **Local Data Storage** — Which offline storage technology should the app use to keep notes, test data, and stats?
   - **Chosen:** IndexedDB (Dexie.js)
   - **Explicitly Rejected (Do Not Use):** SQLite via sql.js | Expo SQLite | JSON files (FileSystem API)
2. **App Platform** — What kind of application should we build for the offline study partner?
   - **Chosen:** Web Progressive‑Web‑App
   - **Explicitly Rejected (Do Not Use):** Mobile (Expo React Native) | Desktop (Tauri + React)
3. **User Interface Kit** — Which UI component library should we use for a clean, math‑friendly interface?
   - **Chosen:** shadcn/ui + Tailwind
   - **Explicitly Rejected (Do Not Use):** Material‑UI (MUI) | React‑Native‑Paper
4. **Graphing / Chart Library** — Which offline charting library should render performance graphs and streak charts?
   - **Chosen:** Expo SQlite **[Custom Override]**
   - **Explicitly Rejected (Do Not Use):** Chart.js | Recharts | ApexCharts

## 2. Original Verbatim Specification

PROJECT SPECIFICATION: MTH 101 STUDY PARTNER

1. PROJECT OVERVIEW

Build a complete, functional, mobile-friendly personal study application named MTH 101 Study Partner.

This is a prototype of a larger academic study application. For this prototype:

- MTH 101 is the only course.
- The different topics within MTH 101 are treated as separate subjects.
- Students can read notes, take examinations, track academic performance, earn energy points and monitor their study consistency.

This is NOT a school management system, an online learning platform, a social network or a subscription-based product.

The priority is functionality, reliability, simplicity and a genuinely offline experience.

2. ABSOLUTE OFFLINE REQUIREMENT

The finished application must operate entirely offline after installation and initial setup.

Do not make the application's normal operation dependent on:

- Internet connectivity.
- AI APIs or API keys.
- External databases or cloud storage.
- Online authentication.
- Remote fonts, images, scripts or other external resources.
- Third-party services.

All application resources, notes, questions, answers, test marking, calculations, reports, graphs, streaks and user records must be stored and processed locally.

Use an appropriate local database, preferably IndexedDB or SQLite, depending on the platform.

Persist data across application closures and device restarts.

If developing a PWA, implement a service worker and cache all essential application resources for offline operation. If native packaging is supported, prioritize a self-contained installable application.

Do not create fake offline functionality where only some screens work without internet.

3. APPLICATION STRUCTURE

Create the following main navigation sections:

1. Home
2. Subjects
3. Tests
4. Performance
5. Profile/Settings

HOME

The home screen should display:

- Application name and a clean welcome message.
- A motivational quote selected from the supplied collection of 50 original quotes.
- Current energy level.
- Current study streak and longest streak.
- Today's study duration.
- Quick access to subjects and tests.
- Recent test result.
- A compact academic performance summary.

The motivational quote should change on subsequent app openings. Avoid repeating the immediately preceding quote where possible.

SUBJECTS

Create three subjects:

1. Set Theory.
2. Real Number System, Inequalities and Mathematical Induction.
3. Sequences, Series and Tests for Convergence.

Each subject must have:

- Its own dedicated page.
- Organized notes.
- Clearly separated subtopics.
- A readable mathematics-friendly interface.
- A button to start a subject examination.
- Subject study statistics.
- Subject performance history.

Use the supplied lecture notes as the authoritative study content. Do not replace, unnecessarily shorten or silently change their mathematical explanations, notation, examples or conclusions.

Preserve mathematical symbols, equations, fractions, superscripts and subscripts accurately.

TESTS

Provide two examination categories:

A. Subject Examination

Each subject examination contains exactly 50 objective questions from that subject's question bank.

B. General Examination

Contains exactly 100 objective questions randomly selected from the combined question banks of all three subjects.

For balanced coverage, select approximately equal numbers from each subject, then shuffle the complete examination. Use 34 questions from one subject and 33 from each of the other two, rotating which subject receives 34.

Questions must be shuffled, and answer-option positions should also be randomized without changing their correctness.

The general examination must not simply repeat one subject's questions.

EXAMINATION CONFIGURATION

Before starting an examination, allow the student to:

- Choose the examination category.
- Choose a subject where applicable.
- Set the examination duration.
- See the number of questions.
- Start the examination.

Allow reasonable custom time settings.

During an examination:

- Display one question at a time.
- Display all available answer options.
- Allow the student to select and change an answer before submission.
- Show the countdown timer.
- Show examination progress.
- Provide previous and next navigation.
- Provide a question navigation panel showing answered and unanswered questions.
- Include a manual submission option.

When the timer reaches zero, automatically end and submit the examination. Do not allow additional answers after expiration.

Unanswered questions receive zero marks.

AUTOMATIC MARKING

All examinations must be automatically marked using locally stored answer keys.

Calculate:

- Total questions.
- Correct answers.
- Incorrect answers.
- Unanswered questions.
- Total score.
- Percentage score.
- Time used.

After submission, display a detailed result page containing:

- Final percentage.
- Correct, incorrect and unanswered counts.
- Energy earned.
- Correct answers.
- The student's selected answers.
- Brief explanations where available.

WEAK AND STRONG AREAS

After every examination, analyse the student's answers using question tags.

Identify:

- Weak subjects.
- Weak topics.
- Strong subjects.
- Strong topics.

In this prototype, the three major topics are treated as subjects, while their individual subtopics are used for more detailed analysis.

Use actual examination results rather than arbitrary classifications.

A sensible starting classification is:

- Below 50%: Weak.
- 50–69%: Developing.
- 70–84%: Strong.
- 85–100%: Very strong.

Do not classify a topic when there is insufficient examination data. Explain when the available evidence is limited.

4. ENERGY LEVEL SYSTEM

Implement the following exact energy system.

TIME-BASED ENERGY

Every 10 minutes of active application usage earns 1 energy point.

Examples:

- 10 minutes = 1 energy.
- 20 minutes = 2 energy.
- 30 minutes = 3 energy.
- 45 minutes = 4.5 energy.
- 60 minutes = 6 energy.

Allow decimal energy values.

Count active foreground usage. Do not reward background time or an abandoned, inactive application.

Accumulate time accurately, including partial 10-minute periods. Do not discard legitimate remaining minutes when the application is closed.

EXAMINATION-BASED ENERGY

Every completed examination earns a base reward of 5 energy points.

Add a performance bonus according to the following table:

Examination score| Bonus
0–9%| 0
10–19%| 1
20–29%| 2
30–39%| 3
40–49%| 4
50–59%| 5
60–69%| 6
70–79%| 7
80–89%| 10
90–99%| 13
Exactly 100%| 20

The base reward and performance bonus are CUMULATIVE.

RETAKE REDUCTION

Apply an attempt multiplier to the entire cumulative examination reward.

Formula:

Energy earned = (5 + performance bonus) / attempt number.

Examples for an 85% score:

- First attempt: (5 + 10) / 1 = 15.
- Second attempt: (5 + 10) / 2 = 7.5.
- Third attempt: (5 + 10) / 3 = 5.
- Fourth attempt: (5 + 10) / 4 = 3.75.

Continue this pattern for subsequent attempts.

Maintain persistent attempt records separately for each subject examination and for general examinations. Randomized question order must not reset an examination category's attempt history.

Never award examination energy twice for the same submission.

Display an energy transaction history showing the source of each reward.

5. STREAK SYSTEM

Maintain consecutive-day application usage streaks.

A day counts when the student actively uses the application.

Display:

- Current streak.
- Longest streak.
- Total active days.
- Calendar showing days visited.

A missed calendar day breaks the current streak.

Use the device's local date and handle application closures correctly.

6. DAILY REPORTS

Generate a daily study report using locally stored activity.

The report should contain:

1. Total time spent actively using the application.
2. Time spent reading notes.
3. Subjects visited.
4. Number of tests completed.
5. Daily average examination score.
6. Energy earned.
7. Current streak.
8. Best-performing subject.
9. Most-visited subject.
10. Performance progress.

Give these two special rankings memorable names:

Study Champion: The subject visited most frequently during the reporting period. Determine this by subject visit count.

Performance Leader: The subject with the highest average examination score, based on completed tests.

Resolve ties transparently.

Generate the report at the end of each local calendar day and make it available when the student next opens the application. Also provide access to previous daily reports.

Do not invent activity that was not recorded.

7. PERFORMANCE DASHBOARD

Create a dedicated performance page containing:

- Overall examination average.
- Total examinations completed.
- Highest score.
- Lowest score.
- Performance by subject.
- Weakest subject.
- Strongest subject.
- Recent examination history.
- Current energy level.
- Study streak statistics.

Include a clear line graph showing examination percentages over time.

The graph should:

- Use actual examination records.
- Display chronological results.
- Show percentage scores.
- Distinguish different subjects where practical.
- Update automatically after each completed examination.

Include a separate subject-comparison chart.

All graph data must be generated locally.

8. MOTIVATIONAL QUOTES

Use these 50 original quotes throughout the application.

1. Every difficult concept understood today makes tomorrow's mathematics easier.
2. Consistency turns small study sessions into remarkable academic progress.
3. You do not need to understand everything immediately; you need to keep learning.
4. Discipline carries you forward when motivation becomes quiet.
5. Every question you attempt is an opportunity to discover something new.
6. Your academic journey is built one deliberate effort at a time.
7. Understanding is more valuable than memorising an answer.
8. Difficult topics are not impossible topics; they are invitations to think deeper.
9. Progress is sometimes invisible until you look back.
10. A little genuine understanding is better than a page of memorised formulas.
11. Your future results are influenced by the effort you make today.
12. Never confuse a difficult beginning with an impossible journey.
13. Mistakes are useful when you take the time to understand them.
14. Learn to appreciate the process, not just the final score.
15. Every concept mastered expands what you can achieve.
16. Great academic results are built through ordinary daily decisions.
17. The purpose of studying is not merely to finish a chapter but to understand it.
18. Keep asking why; curiosity is the beginning of deeper understanding.
19. Your consistency matters more than occasional bursts of enthusiasm.
20. A challenging question is an opportunity to strengthen your reasoning.
21. Do not measure your intelligence by one examination.
22. Today is another opportunity to improve on yesterday.
23. The best students are not those who never struggle but those who keep learning.
24. Knowledge becomes powerful when understanding replaces memorisation.
25. Every minute of focused learning contributes to your growth.
26. Patience and practice can make unfamiliar ideas familiar.
27. You are building more than grades; you are building the ability to think.
28. Let your curiosity be greater than your fear of difficult questions.
29. A wrong answer can become a valuable lesson.
30. Academic excellence is a journey of repeated improvement.
31. Study with purpose, practise with patience and evaluate your progress.
32. Never underestimate the power of returning to a difficult topic.
33. The concepts you understand deeply are the ones you carry confidently.
34. Excellence is developed through deliberate and consistent practice.
35. Each completed examination gives you another opportunity to learn.
36. Be proud of your progress while remaining curious about what is next.
37. Focus on understanding the steps, and the answers will become clearer.
38. Small improvements repeated over time create meaningful results.
39. Your ability to reason grows every time you challenge yourself.
40. Do not rush understanding; build it properly.
41. A focused mind can accomplish more than a hurried one.
42. Every subject becomes more approachable when you break it into smaller ideas.
43. Let yesterday's mistakes inform today's decisions.
44. You are allowed to find something difficult while still being capable of mastering it.
45. The strongest foundation is built from concepts understood correctly.
46. Keep your standards high and your approach patient.
47. Every study session is an investment in your intellectual development.
48. Your progress deserves attention, not just your final examination score.
49. Learn deliberately, practise honestly and improve continuously.
50. The next concept you master could be the one that changes how you see mathematics.
