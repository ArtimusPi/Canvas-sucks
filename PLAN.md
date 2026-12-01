# Canvas Sucks: Pain Points & Solution Plan

*Planning only. No code yet.*

## 0. Context & scope

- **District and school level:** CCSD (assumed Clark County School District, NV), high school.
- **Who uses it:** a parent and their high-school student.
  - The parent uses a Canvas **observer** account, reached through the district portal. CCSD's parent guide says parents always log in at `ccsd.instructure.com`, and the district page also points to `canvas.ccsd.net`. Confirm which one the portal lands on.
  - The student uses their own Canvas account. The same tool must work for both.
- **Platform:** desktop browser only. Phone access is out of scope.
- **Not doing:** evaluating or depending on any other extension. Instructor tools, New Quizzes, and LTI/admin installs are also out.

## 1. Ranked pain points (re-ranked for parent + HS student)

How the ranking was made: I took the most common Canvas complaints from reviews, Canvas Community threads and district help pages. Then I kept only the ones that a parent or a student actually hits, and ranked those by how often they would come up in a normal school week.

| # | Pain point | Parent view | Student view |
|---|---|---|---|
| 1 | **"What's due, what's missing, what's late?" needs clicking through every course.** The To-Do list misses items that have no due date, some discussions, and quizzes in copied courses. | Worst here. You have to dig per course, and the observer dashboard is thin. | Daily |
| 2 | **Grades are confusing.** "Current" and "total" grades get mixed up, and hidden or ungraded work skews the total. Weighted categories behave unexpectedly. What-If isn't available everywhere. | "Why is this a D?" | "What do I need on the final?" |
| 3 | **Every teacher organizes their course differently.** Instructions, readings and rubrics are split across Modules, Pages and Files. | Hard to help with homework | Hard to find things |
| 4 | **Notifications are noisy or missing.** Course settings override account settings, and the email digest isn't useful. | You don't learn about missing work until the grade drops. | Too much noise |
| 5 | **Navigation is unintuitive and takes too many clicks.** | Yes | Yes |

## 2. Approach: one browser extension, two modes

Build a Chrome extension (Edge works with the same build). It is read-only and only activates on the CCSD Canvas domain(s).

- **Portal-agnostic.** However you get there (district portal, SSO, bookmark), once the tab is on `ccsd.instructure.com` the extension activates.
- **No token, no admin approval, no server.** It calls Canvas's own `/api/v1/...` endpoints on the same domain using the session you're already logged in with. Data stays in the browser.
- **Auto-detects the role.** On load it calls `GET /api/v1/users/self/observees`.
  - **Has observees → Parent mode.** Shows a student picker, so it also works for more than one child.
  - **No observees → Student mode.** The target is `self`.

  Every feature below works by "target student ID", so both modes share one code path.

### Data each feature needs

Phase 0 checks each endpoint below with both the parent login and the student login.

| Need | Endpoint | Observer support |
|---|---|---|
| Linked students | `GET /api/v1/users/self/observees` | Documented |
| Courses | `GET /api/v1/courses?enrollment_state=active&include[]=observed_users&include[]=total_scores` | Verify |
| Due/missing/late items | `GET /api/v1/planner/items?observed_user_id=<id>&context_codes[]=course_<n>...` (student mode drops `observed_user_id`). Each item carries `submissions.missing/late/graded` flags. | Documented; requires `context_codes[]` for courses you observe |
| Undated assignments (To-Do gap) | `GET /api/v1/courses/:id/assignments` filtered to items with no `due_at` | Verify |
| Grades per course | `GET /api/v1/users/<id>/enrollments` (scores) | Verify |
| Per-assignment scores + groups/weights | `GET /api/v1/courses/:id/assignment_groups?include[]=assignments` + `GET /api/v1/courses/:id/students/submissions?student_ids[]=<id>` | Verify |
| Course content index | `GET /api/v1/courses/:id/modules?include[]=items`, `/pages`, `/files` | Verify (teachers may hide Files) |

## 3. Features → pain points

| # | Feature | What it does |
|---|---|---|
| 1 | **Week View** (the MVP) | One page across all courses for the selected student: overdue/missing, due this week, upcoming, and assignments with no due date that the To-Do list skips. Each row links straight to the item. Can export as a printable sheet. |
| 2 | **Grade Explainer** | Per course: current vs total side by side, and how much each category contributes after weighting. Lists the specific missing or zero items dragging the grade down. Includes a what-if calculator ("if the missing essay gets an 80…") and "score needed on the final for a B." The math runs locally from the same data Canvas uses. It's labeled an estimate when a teacher hides or hasn't posted grades. |
| 3 | **Course Index** | A flat, searchable list of every module item, page and file in a course, whatever structure the teacher used. |
| 4 | **Change Digest** | Since your last visit: new grades, newly missing items, new announcements. Shown as a badge on the extension icon and a summary panel. No email. It's computed by comparing snapshots stored locally. |
| 5 | **Quick Jump (Ctrl+K)** | Jump to any course, assignment or page. |

## 4. Phased plan

**Phase 0: Verify (a few evenings)**
- Confirm the exact Canvas domain the CCSD portal lands on, and whether Canvas opens as a full page or inside a portal frame.
- Log in as the parent and as the student. Call each endpoint in §2 from the browser devtools console with `fetch('/api/v1/...')` and record what works and what is empty or forbidden. That determines what Parent mode can show.

**Phase 1: MVP.** Extension skeleton, role detection with the student picker, and Week View.

**Phase 2.** Grade Explainer.

**Phase 3.** Change Digest and Course Index.

**Phase 4.** Quick Jump and polish (printable weekly report for parent/student check-ins).

## 5. Risks & guardrails

- **Observer permissions are narrower than a student's,** and some data may be blocked or hidden by the teacher. Phase 0 maps the gaps. The UI must say "not visible to parent accounts" rather than show a wrong number.
- **Grades a teacher hasn't posted stay invisible.** The extension never tries to infer them.
- **CCSD could change its domain or SSO.** Host permissions cover both known domains, and an optional permission prompt handles anything new.
- **Canvas UI changes.** Build on the API data, not by reading the page HTML, and render in a separate panel. Then Canvas redesigns don't break it.
- **Privacy.** This is student data. Nothing leaves the browser, there's no analytics, and the local cache is cleared on logout.
- **Rate limits.** Fetch only when a view opens, cache per session, and respect `X-Rate-Limit-Remaining`.

## Sources

- CCSD: [Canvas LMS info](https://www.ccsd.net/employees/canvas/canvas-students), [Canvas for Parents and Guardians guide](https://sites.google.com/nv.ccsd.net/nvlaparentsusingcanvas/home)
- Canvas API: [Planner (observed_user_id)](https://developerdocs.instructure.com/services/canvas/resources/planner), [User Observees](https://canvas.wisc.edu/doc/api/user_observees.html)
- Pain-point evidence: [G2 reviews](https://www.g2.com/products/canvas-lms/reviews), [To-Do missing discussions](https://community.canvaslms.com/t5/Canvas-Question-Forum/Discussion-Board-Due-Dates-Not-Showing-Up-in-Student-To-Do-Lists/td-p/658252), [USU: missing To-Do items](https://www.usu.edu/teach/help-topics/canvas/canvas-missing-to-do-items), [CU Boulder: course organization](https://oit.colorado.edu/services/teaching-learning-applications/canvas/help/instructor-support/designing-courses-for-students), [U Idaho: notifications](https://webpages.uidaho.edu/cetl/canvas-student-notifications.asp), [UW-Madison: weighted grades](https://kb.wisc.edu/luwmad/page.php?id=132777), [Hidden work skews totals](https://community.canvaslms.com:443/t5/Canvas-Question-Forum/how-remove-ungraded-assignments-from-current-total-shown/m-p/644498)
