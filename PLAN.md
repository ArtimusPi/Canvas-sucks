# Canvas Sucks: Pain Points & Solution Plan

*Planning only. No code yet.*

## 1. Ranked pain points

How the ranking was made: I counted how often each problem came up across G2/Capterra reviews, Canvas Community threads, university help-desk "known issues" pages, and one usability study. I weighted problems that hit students daily above ones that hit instructors occasionally. This is a judgment call, not a survey.

| # | Pain point | Who it hits | Evidence |
|---|---|---|---|
| 1 | **Deadlines are scattered and the To-Do list is unreliable.** Items without due dates, discussions, and quizzes in copied courses don't show up. There is no single view of what's due and what's missing across all courses. | Students, daily | Canvas Community threads; USU, UMN help pages |
| 2 | **Every course is organized differently.** Content is split across Modules, Files, Pages and Assignments. Students "can't find key readings, assignments or quizzes." | Students | CU Boulder, Yale, Penn, UNL teaching guides |
| 3 | **Notifications are a mess.** Email floods, missed alerts, course settings silently override account settings, push and email are configured separately, and mobile push sends duplicates. | Students | U Idaho, JHU help pages; App Store reviews |
| 4 | **Navigation is unintuitive and needs too many clicks.** | Everyone | G2: "lack of intuitiveness" (31 reviews), "navigation issues" (26) |
| 5 | **Grades are confusing.** "Current" and "total" grades get mixed up, hidden or ungraded work skews the total, weighted groups behave unexpectedly, and What-If disappears when totals are hidden. | Students | UW-Madison, Brown, Canvas Community |
| 6 | **Grading workflow friction.** SpeedGrader entry points are inconsistent, navigation between submissions and replies is clumsy, and annotation is weak. | Instructors | Boise State known issues; Canvas Community |
| 7 | **Too much depends on add-ons.** Core features are spread across LTI tools, each with its own interface. | Everyone | G2's #1 con (52 reviews) |
| 8 | **The New Quizzes migration has gaps.** Surveys and practice quizzes are missing, bulk migration has bugs, and settings are split between two places. | Instructors | Stanford "Missing or Changed Functionality", Emory, UF |
| 9 | **The mobile app lags the web.** To-Do doesn't populate, the inbox lags, and features are missing. | Students | Canvas Mobile Forum; App Store |
| 10 | **Steep learning curve and uneven support.** | Everyone | G2: poor support (29), learning curve (13) |

## 2. How invasive is each approach?

From least to most invasive:

1. **Read-only iCal subscription.** Every user already has a personal calendar feed URL. It's zero-install, but it only contains dated items.
2. **Browser extension (recommended core).** It runs in the user's existing logged-in tab and calls Canvas's own `/api/v1/...` endpoints on the same domain using the session the user already has. That means:
   - no API token,
   - no admin approval,
   - no LTI install,
   - no server,
   - data never leaves the browser.

   This matters because many schools now block or gate student API tokens (UF, UMSystem, Brown; UW-Madison since Nov 2025). One school even reports that token access will be deprecated in 2027. I couldn't confirm that, but it's another reason not to depend on tokens.
3. **Userscript or bookmarklet.** Same model as the extension, but harder for normal users to install. Use it for prototyping only.
4. **Companion web/mobile app.** It would need OAuth via a developer key, which requires admin approval at each school. That's invasive, so defer it.
5. **LTI app or admin theme JS/CSS.** These need an institution-level install. Only worth considering for instructor features later.

**Decision: build a browser extension (Chrome first, then Firefox and Edge), API-first and read-only by default.** Use the iCal feed as a fallback for getting deadlines onto phones.

## 3. Pain point → solution map

| # | Fix | Mechanism | Fully fixable client-side? |
|---|---|---|---|
| 1 | **Unified "Due & Missing" panel** across all courses. Flag items that have no date and anything missing or late. Let users add their own "do" dates. | `planner/items`, `users/self/missing_submissions`, `courses/:id/assignments` | Yes |
| 2 | **Course "Everything" index and search.** A flat, searchable list of every module item, file, page and assignment in a course, whatever structure the instructor chose. | `modules?include[]=items`, `files`, `pages` | Yes |
| 3 | **Local notification digest.** Polls the activity stream, groups updates by course, and sends one daily or hourly browser notification. Includes a checker that shows which course settings override the account settings. | `users/self/activity_stream`, `notification_preferences` (read-only) | Mostly. It can't fix native mobile push. |
| 4 | **Command palette (Ctrl+K).** Jump to any course, page or assignment, plus keyboard shortcuts. | Same index as #2 | Yes |
| 5 | **Grade explainer.** Shows current vs total side by side, per-group weighted contributions, a what-if calculator that works even when totals are hidden (using the same data), and a "what do I need on the final" calculator. | `courses/:id/assignment_groups?include[]=assignments,submission` | Yes. Show a caveat: it's an estimate when instructors hide or mute work. |
| 6 | **Instructor quick-actions.** A SpeedGrader link on every assignment and quiz page, plus keyboard navigation between submissions. | DOM injection + API | Partly. Annotation stays out of scope. |
| 7 | (Partly addressed by #4 and #2 providing one front door.) | | No |
| 8 | Out of scope. This is a server-side product gap. At most: a "New Quizzes missing features" checklist for instructors. | | No |
| 9 | iCal feed plus an optional exported `.ics` that includes undated items. | Extension export | Partly |
| 10 | In-context tooltips on confusing screens (grades, notifications). | DOM injection | Partly |

## 4. Phased plan

**Phase 0: Validate (1–2 weeks)**
- Install and audit the existing extensions (BetterCampus/Better Canvas, Tasks for Canvas). Write down what they already do well so we don't rebuild it. Better Canvas already covers dark mode, a GPA calculator and dashboard grades.
- Run a 10–15 question survey of students to confirm or reorder the top 5 pain points.
- Check that every planned endpoint works with a plain student session on 2–3 real Canvas instances.

**Phase 1: MVP (pain points 1 and 2)**
- MV3 extension with host permissions for `*.instructure.com`, plus optional permissions for custom school domains.
- Unified Due & Missing panel and the course Everything index, cached locally in `chrome.storage`.
- Read-only. No analytics and no remote server.

**Phase 2 (pain points 4 and 5):** Command palette and grade explainer.

**Phase 3 (pain point 3):** Notification digest via the service worker's periodic fetch, plus the settings-override checker.

**Phase 4 (pain point 6, optional):** Instructor quick-actions. Evaluate whether an institution-installed version is worth it.

## 5. Risks & guardrails

- **Canvas UI changes break the extension.** Prefer API JSON over scraping the page, and keep page injection to a few isolated mount points.
- **Rate limits.** Respect `X-Rate-Limit-Remaining`, cache aggressively, and fetch only when the user actually opens a view.
- **Privacy and FERPA.** No data leaves the browser. Ask for the fewest permissions possible and publish a clear privacy policy.
- **School policy.** Only make same-origin requests as the logged-in user, which is what Canvas's own front end does. Never store passwords or tokens. Stay read-only unless the user explicitly takes an action.
- **Crowded field.** Differentiate on reliability (fixing To-Do gaps), findability, and grade clarity, not on looks.
- **No mobile coverage.** Extensions don't run on mobile apps, so the iCal/`.ics` route is the stopgap.

## Sources

- [G2 Canvas LMS reviews](https://www.g2.com/products/canvas-lms/reviews), [Capterra Canvas reviews](https://capterra.com/p/127214/CANVAS/reviews/)
- [Canvas Community: discussion due dates missing from To-Do](https://community.canvaslms.com/t5/Canvas-Question-Forum/Discussion-Board-Due-Dates-Not-Showing-Up-in-Student-To-Do-Lists/td-p/658252), [To-Do not working in app](https://community.canvaslms.com/t5/Canvas-Mobile-Forum/To-Do-List-for-Assignments-Not-Working-For-Students/td-p/544617)
- [USU: Fix missing To-Do items](https://www.usu.edu/teach/help-topics/canvas/canvas-missing-to-do-items), [UMN: Canvas due dates](https://it.umn.edu/services-technologies/resources/maximizing-student-access-success-using)
- [CU Boulder: Designing for student comprehension](https://oit.colorado.edu/services/teaching-learning-applications/canvas/help/instructor-support/designing-courses-for-students), [Yale: Organizing your course](https://help.canvas.yale.edu/a/1172537-organizing-your-canvas-course), [Penn: Organizing your course](https://infocanvas.upenn.edu/instructors/organizing-your-course/)
- [U Idaho: Student notifications](https://webpages.uidaho.edu/cetl/canvas-student-notifications.asp), [JHU: Push notification fixes](https://canvas.jhu.edu/student-resources/student-mobile/fixing-push-notification-issues-on-the-canvas-mobile-apps/)
- [UW-Madison gradebook](https://kb.wisc.edu/luwmad/page.php?id=132777), [Brown: Final grades tips](https://help.canvas.brown.edu/a/2020267-useful-grading-tools-tips-for-final-grades), [Hidden assignments skew total](https://community.canvaslms.com:443/t5/Canvas-Question-Forum/how-remove-ungraded-assignments-from-current-total-shown/m-p/644498)
- [Boise State: SpeedGrader known issues](https://talk.confluence.boisestate.edu/wiki/spaces/LTS/pages/3015180290/Known+Issues+about+Canvas+Speedgrader), [SpeedGrader access is haphazard](https://community.canvaslms.com/t5/Canvas-Question-Forum/Where-Canvas-shows-a-SpeedGrader-option-is-haphazard-and/m-p/543712)
- [Stanford: Missing functionality in New Quizzes](https://canvashelp.stanford.edu/hc/en-us/articles/4405462061843-Missing-or-Changed-Functionality-in-New-Quizzes), [UF New Quizzes FAQ](https://elearning.ufl.edu/instructor-help/new-quizzes/new-quizzes-faqs)
- Token policies: [UF](https://elearning.ufl.edu/instructor-help/api-tokens/), [UMSystem](https://tdx.umsystem.edu/TDClient/66/MOOnline/KB/ArticleDet?ID=2193), [UW-Madison](https://kb.wisc.edu/156712), [CSU Chico](https://support.csuchico.edu/TDClient/1984/Portal/KB/ArticleDet?ID=115241)
- [Better Canvas / BetterCampus](https://chromewebstore.google.com/detail/bettercampus-prev-betterc/cndibmoanboadcifjkjbdpjgfedanolh)
