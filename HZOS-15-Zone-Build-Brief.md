# HZOS 15-Zone Upgrade: Build Brief

You are upgrading an existing, working web app: the **Hidden Zones of Stagnation (HZOS) Assessment** by Phoszade. It is currently a 13-zone, 65-statement diagnostic. Upgrade it to the **15-zone, 75-statement, 5-dimension** version defined in this brief.

**The single most important rule: the app must look, feel and behave exactly as it does today.** This is a content and structure upgrade, not a redesign.

Work in this order: (1) read the code, (2) show me an implementation plan, (3) implement, (4) verify with the checklist at the end.

---

## 1. Project facts

- Static single-page app, no build step, no framework. All logic, data and CSS live inside one HTML file.
- `index.html` and `hzos-assessment.html` are **byte-identical copies**. Edit one, then copy it over the other so they stay identical (`vercel.json` serves `index.html`).
- `make_modern_hzos.py` is an old generator script that rebuilds the page from `hzos-assessment.html`. **Do not run it.** Leave it untouched.
- `html2pdf.bundle.min.js`, `vercel.json`, `.gitignore`: do not change.
- Language is UK English (prioritisation, mobilise, organisation). Keep it that way.

## 2. Design and behaviour: DO NOT CHANGE

Keep all of the following exactly as they are:

- All CSS: colours, fonts (Inter), spacing, radii, shadows, animations, dark mode, responsive behaviour.
- The flow: intro screen, then for each zone a splash/overview screen, 5 question steps and an evidence check, then Part Two interview, then results.
- Components: sub-step progress, the custom rating buttons, custom evidence-level selector (E0 to E4), evidence pill/badge feedback, radar chart, result tiles, reset modal, Word/PDF export buttons, auto-save to localStorage.
- Keyboard shortcuts for ratings (keys 1 to 5).
- The 10 constraint-discovery interview questions (`const Q`) and the evidence levels (`const EV`, `EV_DESCS`). **Do not edit these.**

Do not add libraries, frameworks, build tools or new files. Reuse existing CSS classes. If you truly must add CSS (for example a dimension label), add the minimum, using the existing colour variables, and mention it in your summary.

## 2A. The assessment flow (unchanged in shape, now 15 zones)

The user journey stays exactly as it is today. Only the number of zones changes.

1. **Intro screen:** title, stats (75 statements, 15 zones), assessment guidance, name entry, Start.
2. **For each of the 15 zones, in order (Zone 1 to Zone 15), 7 screens:**
   - Zone overview/splash (sub-step 0): zone name, description, dimension label, the 5 steps shown as cards.
   - Statements 1 to 5 (sub-steps 1 to 5): one statement per screen, rating 1 to 5, auto-advance as today.
   - Evidence check (sub-step 6): the zone's evidence prompt, evidence level E0 to E4, notes field.
   - After Zone 15's evidence check the button reads "Continue to Part Two →".
3. **Part Two: Constraint Discovery Interview:** the 10 existing questions, unchanged.
4. **Results and report:** dimension scores and bands, 15-zone radar, zone tiles, top three constraints, actions (`ACT`), links (`LK`), and Word/PDF export.

Zones run in this order and in these dimensions (the order is fixed by your framework, so do not shuffle):

| Dimension | Zones |
|---|---|
| 1. Personal Architecture | 1 Identity, 2 Mindset, 3 Self-Leadership and Personal Discipline |
| 2. Visionary Intelligence | 4 Vision, 5 Foresight and Opportunity Intelligence, 6 Knowledge and Learning |
| 3. Strategic Capability | 7 Strategic Formulation, 8 Prioritisation and Decision, 9 Capacity and Competence |
| 4. Execution Infrastructure | 10 Execution, 11 Systems and Process, 12 Performance Measurement and Accountability |
| 5. Growth Ecosystem | 13 Relational and Network, 14 Resource Mobilisation and Stewardship, 15 Environmental and Adaptive Growth |

Progress maths: each zone is 6 progress units (5 statements plus the evidence check), plus 2 for the surrounding screens, so total = `Z.length * 6 + 2`. Confirm this against the existing formula `(13 * 6 + 2)` before changing it.

There are no separate dimension intro screens. The dimension appears only as a label on each zone's overview screen. Do not add new screens.

## 3. What changes

### 3.1 Replace the zone data
In `const Z`, replace all 13 zones with the 15 in **Appendix A**. Keep the same array shape: `[name, description, [5 statements], evidencePrompt]`. **Use the wording exactly as supplied. Do not paraphrase or invent questions.**

### 3.2 Replace the supporting arrays
Replace or add, using **Appendix B**:
- `ACT` (one corrective action per zone, 15 items)
- `SH` (short zone labels for the radar, 15 items)
- `DIM` (new: the 5 dimensions and which zones belong to each)
- `LK` (cause-and-effect links between zones; the old indices are meaningless after the change)
- `CL` (band labels; see 3.5)

### 3.3 Remove every hardcoded 13 / 65
The code assumes 13 zones in many places. Derive everything from `Z.length` instead of typing 15. Known locations (search for them; line numbers may drift):
- progress calculation `(13 * 6 + 2)` and the `p >= 1 && p <= 13` conditions
- the "Zone ${p} of 13" labels (header text and the splash `.zn` label)
- intro stats ("65 Diagnostic Statements", "13 Developmental Dimensions"): change to **75 Diagnostic Statements** and **15 Stagnation Zones**
- `p === 13` ("Continue to Part Two"), `transitionTo(13, 6, 'prev')` ("Back to Zone 13"), `completeZone` (`p === 13`)
- keyboard handler `S.p <= 13`
- report/PDF/Word text: "all 13 capacity dimensions", "HZOS Capacity Model (13 Zones)" (change to "Hidden Zones of Stagnation: 15-Zone Strategic Growth Diagnostic"), "13-Zone Performance Summary", "13 developmental dimensions"
- `README.md` (13 zones, 65 items, and the zone list)

**Page-index risk:** the pages after the zones (Part Two interview, results) currently use page numbers 14 and above. With 15 zones they must shift by +2. Search for every `S.p`, `transitionTo(` and numeric page comparison (`=== 14`, `>= 14`, `> 13` and similar), and update each one. Test by clicking through the full flow.

### 3.4 Rating scale: switch to the agree scale
- Rating button labels become: 1 **Strongly disagree** (hint: Not established), 2 **Disagree** (Weakly established), 3 **Neither agree nor disagree** (Partially established), 4 **Agree** (Well established), 5 **Strongly agree** (Consistently established). Keep the existing `.opt-text` / `.opt-hint` structure.
- Update the guide-box line to: "Rating Scale: 1 Strongly disagree · 2 Disagree · 3 Neither agree nor disagree · 4 Agree · 5 Strongly agree."
- Remove the N/A button and its keyboard shortcut. All 75 statements apply to everyone, and dimension totals need all answers. Change the validation message to "Please select a rating to proceed." Keep the scoring code tolerant of non-numeric values so old data cannot crash it.
- All statements are positively framed: **a low score means a stagnation area.** Keep the existing inversion (`idx = 6 - avg`, higher idx means more restriction).

### 3.5 Scoring bands
Zone score is the sum of 5 answers (max 25). Re-label `CL` and classify by these bands:

| Zone score | Average | Label (column 2 of CL) | Guidance (column 3) |
|---|---|---|---|
| 21 to 25 | 4.2 to 5.0 | Strong growth foundation | Maintain and build on this |
| 17 to 20 | 3.4 to 4.0 | Functional but vulnerable | Monitor and strengthen |
| 13 to 16 | 2.6 to 3.2 | Emerging stagnation | Development required |
| 9 to 12 | 1.8 to 2.4 | Significant stagnation | Priority intervention |
| 5 to 8 | 1.0 to 1.6 | Critical growth constraint | Urgent investigation |

**Boundary bug to avoid:** the current `cl()` uses `i < c[0]`, so an exact boundary (for example a zone score of 21, which is idx 1.8) falls into the wrong band. Compare on rounded values with `<=` (round idx to 2 decimals), or classify directly on the integer zone sum. Keep the existing colours. Required test cases (zone sum to band): 21 Strong, 20 Functional, 17 Functional, 16 Emerging, 13 Emerging, 12 Significant, 9 Significant, 8 Critical.

**Dimension score** is the sum of its 15 answers (max 75):

| Score | Label |
|---|---|
| 63 to 75 | Strong |
| 51 to 62 | Functional |
| 39 to 50 | Developing |
| 27 to 38 | Constrained |
| 15 to 26 | Critical |

The overall score (max 375) may be shown, but **must not be the headline.** Lead with the constraint profile. If any zone is Significant or Critical, show a one-line note that a strong overall score can hide a critical zone.

### 3.6 Dimensions in the UI
Replace the old Internal/External/Capability groupings (`INT`, `EXT`, `CAP` and the "Internal: mindset, capacity, discipline, energy, spiritual" panel) with the 5 dimensions from `DIM`. First inspect how `INT`, `EXT` and `CAP` are used inside `sections(R)`. Then:
- Show a score and band for each dimension, reusing the existing panel/tile styling.
- On each zone splash screen, add the dimension name to the existing small label (for example "ZONE 4 OF 15 · VISIONARY INTELLIGENCE"). No new layout.
- The radar now has 15 axes. Use the `SH` short labels and confirm that labels do not overlap or clip at a 375px-wide viewport. Adjust label radius or font size only if needed.
- Results tiles should still tile cleanly with 15 items. Group them under dimension headings only if it can be done with existing styles.
- In the report, "top constraints" are the three lowest-scoring zones (keep the existing tie-break logic if one exists). Keep the existing report sections, and apply the new zone names and `LK` links. Do not restructure the report.

### 3.7 Saved-data compatibility (important)
Saved progress is stored in localStorage under the key `"hzos"` with arrays sized for 13 zones. Loading that into the new 15-zone app would misalign answers. **Change the storage key to `"hzos15"`** (and update any reset code that removes the key) so old saves are ignored cleanly. Do not attempt to migrate old answers.

### 3.8 Removed zones
The old zones Conviction and Belief, Energy and Wellbeing, and Spiritual Alignment and Stewardship are **intentionally removed.** After the change there must be no remaining references to them (for example "Spirituality" in `SH`, "spiritual" in panel labels, or ACT/LK entries).

## 4. Verification checklist (do all of it)

1. Run a data-integrity check in the browser console or Node: `Z.length === 15`; every zone has exactly 5 statements; `SH.length === 15`; `ACT.length === 15`; the zones in `DIM` cover 0 to 14 exactly once; every `LK` index is under 15.
2. Search the whole project (case-insensitive) for `13`, `65`, `spiritual`, `conviction`, `energy`: no stale references to zone counts or removed zones remain (CSS pixel values excluded).
3. Serve locally (`python3 -m http.server 8000`) and click through **all 15 zones** to the end. Confirm progress reaches 100%, "Zone N of 15" is correct on every screen, and "Back" works from the first screen after the last zone.
4. Test keyboard rating (1 to 5) and confirm there is no N/A.
5. Fill in extreme data (all 5s, all 1s, and a mix with one zone at 5 and the rest at 5) and confirm the bands and the "strong total can hide a critical zone" note behave correctly.
6. Check the radar and results tiles at 375px and at desktop width, in light and dark mode.
7. Download the Word and PDF reports and confirm they list 15 zones with the new names and no "13".
8. Reload mid-assessment to confirm auto-save works under the new key, and test Reset.
9. Confirm `index.html` and `hzos-assessment.html` are identical (`cmp`).
10. Summarise what you changed, any CSS you added, and anything you were unsure about.

---

# Appendix A: Zone data (paste into `const Z`)

```js
const Z = [
["Identity","This zone examines the alignment between self-perception, personal identity, aspirations and the responsibilities associated with the next level of growth.",["I have a clear understanding of who I am, what I stand for and the value I bring.","My current self-perception reflects the level of responsibility and impact I aspire to achieve.","I consistently operate from my strengths, abilities and distinctive contributions.","I have the confidence to pursue opportunities that stretch beyond my current achievements.","I have deliberately identified and addressed outdated beliefs about myself that may be limiting my advancement."],"Identify the evidence you can show: a personal vision statement, strengths assessment, career trajectory, leadership responsibilities or personal development goals."],
["Mindset","This zone examines the mental models, beliefs and attitudes shaping how you interpret challenges, opportunities, risks and possibilities.",["I am open to challenging assumptions and beliefs that have shaped my current decisions.","I approach unfamiliar opportunities with curiosity and a willingness to learn.","I can recognise and overcome thinking patterns that repeatedly produce unproductive outcomes.","I respond constructively to failure, criticism, uncertainty and changing circumstances.","I consistently think beyond immediate limitations to explore possibilities for growth and innovation."],"Describe a recent decision, a setback you responded to, or an experiment you tried that shows how you think under uncertainty."],
["Self-Leadership and Personal Discipline","This zone examines personal responsibility, emotional regulation, discipline, energy management and the ability to direct one's behaviour towards important goals.",["I consistently translate my personal commitments into deliberate action.","I can regulate my emotions and responses when faced with pressure, disappointment or conflict.","I manage my time, attention and energy according to my most important priorities.","I demonstrate the discipline to sustain productive habits even when motivation is low.","I take responsibility for my progress rather than repeatedly attributing my lack of progress to external circumstances."],"Show your calendar, habit records, goal completion history or personal commitments that demonstrate how you govern your time, energy and responses."],
["Vision","This zone examines the clarity, quality, relevance and articulation of one's desired future.",["I have a clearly articulated vision of what I want to achieve in the short, medium and long term.","I can identify the specific outcomes that will demonstrate that I am making progress towards my vision.","My current direction is aligned with my purpose, values, strengths and long-term aspirations.","I can distinguish between what I genuinely want to achieve and what I am pursuing because of external expectations.","I regularly review and refine my vision in response to new understanding and changing realities."],"What documented personal vision, written goals, life plan or measurable milestones can you show?"],
["Foresight and Opportunity Intelligence","This zone examines the ability to understand trends, anticipate future developments, identify emerging opportunities and prepare for changing realities.",["I deliberately study trends and developments that could affect my industry, career or area of influence.","I can identify emerging opportunities before they become obvious or widely recognised.","I regularly examine how technological, economic, social and political changes could affect my future.","I can distinguish between temporary trends and developments with long-term significance.","I translate insights about emerging opportunities into deliberate preparation or strategic action."],"Show the industry research, trend analysis, competitor intelligence, opportunity pipeline or innovation initiatives that demonstrate how you anticipate change."],
["Knowledge and Learning","This zone examines whether an individual is acquiring, processing and applying the knowledge necessary for continued advancement.",["I have a deliberate learning agenda that addresses the knowledge required for my next level.","I actively seek knowledge beyond my immediate professional or personal environment.","I can translate what I learn into practical improvements in my decisions and performance.","I regularly update my knowledge to remain relevant in a changing world.","I have access to credible sources, mentors, experts and learning environments that challenge my current understanding."],"Show your learning plan, certifications, reading records, applied projects or mentorship relationships."],
["Strategic Formulation","This zone examines the ability to analyse realities, identify constraints, determine strategic choices and formulate practical pathways towards desired outcomes.",["I can clearly identify the major constraints preventing me from achieving my most important goals.","I have a defined strategy that connects my current reality to my desired future.","I can identify the critical success factors that must be addressed to achieve my objectives.","I understand the trade-offs, risks and consequences associated with my strategic choices.","I can translate my strategy into specific initiatives, milestones and measurable outcomes."],"What strategic plans, business models, growth plans, constraint analyses or project portfolios can you show?"],
["Prioritisation and Decision","This zone examines the ability to make timely decisions, distinguish critical priorities from distractions and allocate attention to high-impact activities.",["I can consistently identify the few priorities that will produce the greatest impact on my progress.","I have clear criteria for deciding which opportunities, projects and commitments deserve my attention.","I make important decisions within reasonable timeframes without becoming trapped in analysis paralysis.","I deliberately discontinue activities that consume resources without contributing meaningfully to my objectives.","My daily and weekly activities reflect the priorities I have identified as most important."],"Show your weekly schedules, project lists, decision logs, abandoned initiatives or resource allocation that demonstrate how you prioritise."],
["Capacity and Competence","This zone examines whether an individual possesses the technical, professional, leadership and relational capabilities necessary to deliver at the next level.",["I have identified the specific competencies required to achieve my next major objectives.","My current skills and capabilities meet the demands of my present responsibilities.","I am deliberately developing the leadership, technical and interpersonal abilities needed for greater responsibility.","I consistently deliver work at the level of quality and excellence required in my field.","I have a deliberate plan for closing the capability gaps that could limit my future growth."],"Show competency assessments, performance reviews, project outcomes, feedback or professional development records."],
["Execution","This zone examines the ability to translate decisions and strategies into consistent, coordinated and measurable action.",["I consistently translate my goals and strategies into specific actions with defined deadlines.","I have a practical execution plan for tracking progress towards my most important outcomes.","I consistently complete the critical activities required to achieve my objectives.","I can identify and address obstacles that interrupt or delay the implementation of my plans.","I regularly review execution performance and make necessary adjustments when results fall short."],"Show execution dashboards, milestone records, project completion rates, weekly reviews or deliverables from the last 90 days."],
["Systems and Process","This zone examines the quality of the systems, processes, routines and operational structures supporting performance.",["I have established repeatable processes for managing my important responsibilities and activities.","I can consistently achieve desired outcomes without personally controlling every aspect of the process.","I have systems for organising information, managing tasks and coordinating responsibilities.","I regularly identify and eliminate inefficiencies, bottlenecks and unnecessary duplication.","My current systems can accommodate increased workload, complexity or growth without a corresponding breakdown in performance."],"Identify the SOPs, workflow maps, operating manuals, task management systems or process indicators currently supporting your goals."],
["Performance Measurement and Accountability","This zone examines the ability to establish performance standards, measure results, evaluate progress and take responsibility for outcomes.",["I have established clear performance indicators for measuring progress towards my objectives.","I consistently collect reliable information about my actual performance.","I can distinguish between activities completed, outputs produced and outcomes achieved.","I regularly review performance gaps and take corrective action when necessary.","I have effective accountability structures that challenge me to deliver on my commitments."],"Show the dashboards, scorecards, performance reviews, reports or target achievement records you use to track results."],
["Relational and Network","This zone examines the strength, diversity and strategic value of the relationships supporting personal and professional growth.",["I have deliberately built relationships with people who provide relevant knowledge, experience, collaboration and access.","I maintain mutually beneficial relationships rather than approaching networking solely as an opportunity to receive.","I have access to mentors, peers and collaborators who challenge my thinking and strengthen my capabilities.","I am actively expanding my network beyond familiar circles to include people and institutions relevant to my aspirations.","My current relationships support my values, growth priorities and long-term aspirations."],"Show relationship maps, mentorship records, partnership pipeline or collaborative projects, and explain how each contributes."],
["Resource Mobilisation and Stewardship","This zone examines the ability to recognise, acquire, manage and leverage the resources required for growth.",["I can clearly identify the financial, human, technological, intellectual and material resources required to achieve my objectives.","I know how to access and mobilise resources beyond what I currently possess.","I allocate available resources according to their strategic importance and expected impact.","I have effective mechanisms for managing, protecting and maximising the resources entrusted to me.","I consistently identify ways to create additional value from existing assets, capabilities and opportunities."],"Show budgets, cash flows, resource inventories, funding plans, asset registers or return-on-investment records."],
["Environmental and Adaptive Growth","This zone examines the extent to which one's physical, cultural, institutional and professional environment supports growth, as well as the ability to adapt to changing realities.",["My current environment provides the exposure, infrastructure and opportunities required for my desired growth.","I can recognise when my environment, operating model or existing approach is limiting my advancement.","I am willing and able to adapt my strategies and methods when circumstances change.","I actively seek environments and experiences that expand my perspective, capabilities and opportunities.","I regularly evaluate whether my current personal, professional or organisational environment remains relevant to my future objectives."],"Show environmental assessments, industry benchmarks, culture reviews, change initiatives or records of how you have adapted."]
];
```

# Appendix B: Supporting data

```js
// Short labels for the radar (15)
const SH = ["Identity","Mindset","Self-Leadership","Vision","Foresight","Learning","Strategy","Prioritisation","Competence","Execution","Systems","Measurement","Network","Resources","Environment"];

// Five dimensions: [name, description, zone indices]
const DIM = [
  ["Personal Architecture","The constraints within the individual.",[0,1,2]],
  ["Visionary Intelligence","The constraints in seeing and understanding possibilities.",[3,4,5]],
  ["Strategic Capability","The constraints in converting aspirations into a winning pathway.",[6,7,8]],
  ["Execution Infrastructure","The constraints in translating plans into measurable results.",[9,10,11]],
  ["Growth Ecosystem","The constraints in accessing, mobilising and sustaining growth.",[12,13,14]]
];

// Dimension bands by sum of 15 answers (max 75): [minScore, label]
const DIM_BANDS = [[63,"Strong"],[51,"Functional"],[39,"Developing"],[27,"Constrained"],[15,"Critical"]];

// Corrective action per zone (15), same order as Z
const ACT = [
"Write a short statement of your strengths and the value you bring, and take on one responsibility that stretches your current self-image.",
"Name the three assumptions most shaping your decisions and test each with a small, low-risk experiment.",
"Build a personal operating routine for your time, energy and habits, and appoint one person to hold you accountable.",
"Write a one-page vision with measurable short, medium and long-term outcomes and quarterly milestones.",
"Set up a monthly horizon scan of your industry, then map two emerging opportunities with one preparation step for each.",
"Write a learning agenda for your next level, find one mentor or expert, and apply one new insight to a live decision this month.",
"Define your biggest constraint and critical success factors, then build a one-page strategy with initiatives, milestones and measures.",
"Choose your top three priorities using clear decision criteria, and stop or defer one activity that does not serve them.",
"Map the competencies your next objectives require, pick the largest gap and close it through deliberate practice with a coach.",
"Build a 90-day execution plan with dated milestones and hold a weekly review of completed versus committed work.",
"Document one repeatable process for your top priority and set up a task system so it no longer depends on you alone.",
"Define two or three outcome indicators, review them monthly and set up an accountability partner.",
"Map your current relationships, then secure one mentor and one collaborator relevant to your vision, with a fixed meeting rhythm.",
"Map the resources your objectives need, set up a simple budget and tracking routine, and identify one way to mobilise additional resources.",
"Audit the environments you operate in, then reposition yourself or change one method in the place that most limits you."
];

// Cause-and-effect links between zones (0-indexed): [zoneA, zoneB, reason]
// NOTE: these are proposed; keep the same array format the old LK used.
const LK = [
[3,6,"a vision without a strategy remains an aspiration"],
[3,7,"unclear direction makes it hard to tell priorities from distractions"],
[6,9,"a strategy that is not executed stays on paper"],
[7,9,"competing priorities dilute execution"],
[0,1,"self-perception and thinking patterns reinforce each other and shape what you attempt"],
[1,7,"fear-driven thinking delays and distorts decisions"],
[2,9,"weak self-governance undermines follow-through"],
[2,10,"without personal systems, discipline depends on motivation"],
[10,9,"execution without systems breaks down under pressure"],
[9,11,"without measurement you cannot tell whether execution is producing results"],
[5,8,"gaps in learning limit the competence you can build"],
[8,9,"weak capability slows the conversion of plans into results"],
[4,6,"limited foresight produces strategies built for yesterday's conditions"],
[5,4,"weak learning habits narrow what you can see coming"],
[12,5,"isolation from mentors and peers keeps knowledge gaps unchallenged"],
[12,13,"relationships are often the route to resources"],
[13,10,"limited resources and weak systems compound each other"],
[14,13,"a restrictive environment limits access to resources and opportunity"],
[14,12,"your environment shapes who you can reach"],
[0,12,"how you see yourself affects whom you approach and what you ask for"],
[11,8,"without feedback, competence improves slowly"]
];

// Band labels. Classify on rounded idx with <= (see section 3.5)
const CL = [
  [1.8, "Strong growth foundation", "Maintain and build on this", "#1f8a4c"],
  [2.6, "Functional but vulnerable", "Monitor and strengthen", "#8a9a1f"],
  [3.4, "Emerging stagnation", "Development required", "#c78a00"],
  [4.2, "Significant stagnation", "Priority intervention", "#d0661a"],
  [9.0, "Critical growth constraint", "Urgent investigation", "#b3401a"]
];
```

# Appendix C: Intro and copy changes

- Intro stats: **75** Diagnostic Statements · **15** Stagnation Zones
- Title / report instrument line: *The Hidden Zones of Stagnation: 15-Zone Strategic Growth Diagnostic, a Phoszade Strategic Growth and Execution Intelligence Framework*
- README description: a 15-zone, 75-statement diagnostic across 5 dimensions (Personal Architecture, Visionary Intelligence, Strategic Capability, Execution Infrastructure, Growth Ecosystem), with evidence verification, a stagnation radar, a constraint discovery interview and exportable reports.
- Zone names in the app deliberately drop the word "Stagnation" (for example "Vision", not "Vision Stagnation"), matching the existing naming style where a high score is positive.
