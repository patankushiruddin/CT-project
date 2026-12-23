# CloudExam — Cloud-Based Online Examination and Evaluation Platform

A complete, polished front-end application for conducting online examinations at university scale. It replaces paper-based exams with a secure digital workflow: role-based sign-in for **Students**, **Faculty** and **Administrators**, timed online examinations with automatic answer saving, camera monitoring and proctoring logs, instant objective evaluation, manual descriptive grading, result publishing, automatic email notifications (submission confirmations, published results and a daily schedule digest), analytics, and a simulated cloud operations lab that demonstrates load balancing and Auto Scaling.

Built with **React 18 + Vite 6**, React Router, Lucide icons and a hand-crafted CSS design system. All data is persisted in the browser (localStorage) so the demonstration runs anywhere with no server or database setup.

---

## Screens

| Screen | Path | Highlights |
| --- | --- | --- |
| Home | `/` | Product introduction, workflow, features, cloud architecture, statistics and Get Started call to action |
| About | `/about` | Purpose, features, benefits and step-by-step guides for how students, faculty and administrators use CloudExam |
| Login / Register | `/login` | Split-screen design, email + password sign-in with automatic role detection, self-registration with account type, "Continue with Google" (live OAuth when configured, demo account picker otherwise), collapsible demo credentials |
| Student Dashboard | `/student` | Welcome banner, upcoming examinations with Start / Resume buttons, completed examinations with status and email confirmations, notifications, performance charts |
| Student Exams | `/student/exams` | Exam cards with schedules, instructions, direct Start / Resume and result links |
| Student Notifications | `/student/notifications` | Email outbox — completion confirmations, result published emails and daily digests with unread filter and mark-all-as-read |
| Student Results | `/student/results` | Published results with question-wise review and faculty feedback |
| Exam Page | `/exam/:examId` | Instructions gate, camera permission check and live proctoring preview, optional fullscreen exam mode (auto-enter with on/off checkbox and top-bar toggle), countdown timer, progress palette, autosave, tab-switch log, submit, instant result and email confirmation notice |
| Faculty Dashboard | `/faculty` | Teaching overview, quick actions, exam list, question bank mix |
| Create Exam | `/faculty/create` | Exam builder — schedule, duration, instructions, MCQ + descriptive questions, answer key, publish/draft |
| Create Exam from PDF | `/faculty/create` | Upload PDF study material or question papers, extract text, generate editable MCQ/descriptive questions and suggested answer keys, then review and approve before publishing |
| Question Bank | `/faculty/question-bank` | All questions across the faculty member's exams with search, topic and type filters |
| Evaluate Answers | `/faculty/evaluate` | Evaluation centre — grade descriptive answers with marks and feedback, publish results |
| Results & Reports | `/faculty/results`, `/faculty/reports` | Result register, class analytics and CSV exports |
| Admin Dashboard | `/admin` | Platform overview, cloud service health, recent activity, exam overview |
| Manage Users | `/admin/users` | User directory, role/status filters, add accounts, suspend/activate access |
| Examinations | `/admin/exams` | All exams with publish / close / reopen availability controls |
| Cloud Monitor | `/admin/monitor` | Simulated load-testing lab: presets from 100 to 5,000 students, Auto Scaling, ALB distribution, CloudWatch-style metrics |
| Activity Reports | `/admin/reports` | Audit trail with category filters, search and CSV export |
| Settings | `/admin/settings` | Account details, demo environment information, reset demo data |

---

## Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Student | `student@cloudexam.edu` | `Student@123` |
| Faculty | `faculty@cloudexam.edu` | `Faculty@123` |
| Admin | `admin@cloudexam.edu` | `Admin@123` |

The Login page shows a single email and password form — there are no role-selection tabs. Your role is detected automatically from the account, and you are taken to the matching workspace. A collapsed **Demo credentials** section lists the sample accounts and fills the form when clicked. New users can self-register and choose their account type (Student, Faculty or Administrator).

### Google Sign-In

- **Demo mode (default):** the **Continue with Google** button is always shown on the login page. When `VITE_GOOGLE_CLIENT_ID` is not set, clicking it opens a demo Google account chooser with three sample accounts — `ananya.sharma@gmail.com` (Student), `meera.nair@gmail.com` (Faculty) and `arjun.mehta@gmail.com` (Administrator) — which sign in to the matching seeded users without a password.
- **Live mode:** copy `.env.example` to `.env`, set `VITE_GOOGLE_CLIENT_ID` to a Google OAuth 2.0 Web Client ID (authorised origin such as `http://localhost:5173` or `http://127.0.0.1:5175`), and restart the dev server. The button then uses Google Identity Services to obtain a real access token and reads the profile from Google's userinfo endpoint; a green dot marks the live connection.

---

## Getting started

Requirements: Node.js 18 or newer.

```bash
npm install
npm run dev      # http://127.0.0.1:5173
npm run build    # production build in dist/
npm run preview  # preview the production build
```

---

## Suggested demonstration scenarios

1. **Student attends an examination**
   Sign in as the student → the dashboard lists upcoming examinations with a clear **Start exam** button → open *Cloud Service Models Quiz* → read instructions (leave **Start in fullscreen mode** ticked for a distraction-free exam) → click **Start exam** → allow camera access when the browser prompts (the exam will not start without it) → answer questions while the live camera preview stays visible and answers autosave → refresh mid-exam and re-enable the camera to resume → submit → view the result and the confirmation email notice → open **Notifications** to read the completion email and the daily schedule digest.
2. **Faculty creates and evaluates an examination**
   Sign in as faculty → Create Exam → add MCQ and descriptive questions → publish → as the student submit the exam → back as faculty open Evaluate Answers → award marks and feedback → publish the result → check Reports and export CSV.
3. **Administrator and cloud scalability**
   Sign in as admin → Users (add/suspend an account) → Exams (publish/close/reopen) → Cloud Monitor → run the load test (100 → 500 → 1,000 → 5,000 simultaneous students) and observe instances, CPU, latency and ALB distribution → Reports → Settings.

---

## Security and integrity features

- Role-based access control enforced on every dashboard route; unauthorised or wrong-role access is redirected.
- Suspended accounts are blocked from signing in immediately.
- Exam question and option order are shuffled per student.
- Deadline-based countdown computed from a server-style timestamp; the exam auto-submits at 00:00.
- Every answer is saved automatically (on change and every few seconds) and survives a page refresh.
- Tab/window switches are logged in the examination activity trail. Three detected switches automatically submit the exam and save all available answers.
- Camera-frame analysis warns when a possible phone or other device appears in front of the camera. This is a review signal only, not proof of misconduct, and detection is not guaranteed.
- Camera recording starts automatically when an examination begins when `MediaRecorder` is supported. Recording blobs are stored in browser IndexedDB and remain available to authorised Faculty and Admin reviewers.
- Faculty and Admin have a restricted Security Review screen with tab-switch counts, detailed security events, automatic submission details and camera recording review.
- Camera monitoring: students must grant camera permission before an examination starts. A live preview stays visible during the attempt for basic online proctoring, a clear message is shown if permission is denied or the camera disconnects, and the camera is released when the exam is submitted.
- Fullscreen exam mode (optional): when enabled (default), the exam enters browser fullscreen as soon as it starts. Students can turn it off with the **Start in fullscreen mode** checkbox on the instructions gate, exit or re-enter fullscreen from the top-bar button, or dismiss the reminder shown after leaving fullscreen. Fullscreen is released automatically when the exam is submitted or closed.
- Objective answers are graded automatically against the answer key; descriptive answers stay pending until faculty award marks.

## PDF-assisted exam creation

- Faculty can upload PDF study material or a question paper (up to 10 MB) from Create Exam.
- Browser-side PDF text extraction reads the document and generates editable MCQ and descriptive questions.
- Generated questions include suggested MCQ answer keys and descriptive suggested answers for faculty review.
- Faculty can change the title, duration, question count, total marks and difficulty before generation.
- Generated questions can be edited, added, reordered or deleted. Publishing requires explicit faculty approval.
- Generated examinations use the existing exam schedule, timer, answer autosave and student Start Exam flow.

---

## Email notifications

CloudExam keeps students informed with three automatic emails, stored in the `emails` table and shown in the student dashboard **Notifications** panel and the `/student/notifications` inbox:

| Email | Trigger | Contents |
| --- | --- | --- |
| Examination completion | Student submits an exam (manual or auto-submitted at 00:00) | Exam name, course, completion status, submission time, time used, objective score or published result |
| Result published | Faculty publishes an individual result or all evaluated results | Final marks, percentage, grade, publication time and a link hint to Results |
| Daily update | First sign-in or app load each day (idempotent per student per date) | Upcoming examinations with dates, times, duration, marks and attempt status, plus important updates |

All emails are addressed from **CloudExam <noreply@cloudexam.edu>**. Sending is simulated in the browser outbox; in a production deployment the same templates would be delivered by a transactional service such as Amazon SES through a scheduled job and submission events.

---

## Data model (browser localStorage)

| Table | Description |
| --- | --- |
| `users` | Students, faculty and administrators, including Google-linked accounts and account status |
| `courses` | Subject code, name and faculty owner |
| `exams` | Title, course, faculty, date/time window, duration, instructions, questions, status |
| `attempts` | Student responses, marks, scores, evaluation status, result status, time spent, tab-switch count |
| `emails` | Simulated student email outbox — completion confirmations, published-result emails and daily schedule digests |
| `logs` | Activity trail (authentication, exams, submissions, evaluation, results, users, integrity) |

Storage keys: `cloudexam_db_v1` (database) and `cloudexam_session_v1` (session). Use **Admin → Settings → Reset demo data** to restore the original seed dataset.

---

## Reference cloud architecture (for the Cloud Technologies report)

| Layer | Suggested AWS service | How it maps to this project |
| --- | --- | --- |
| Hosting | S3 + CloudFront (or Amplify) | Serves the built React front-end over HTTPS from edge locations |
| Load balancing | Application Load Balancer | Distributes student requests across healthy application instances |
| Compute + scaling | EC2 Auto Scaling group | Adds/removes instances as concurrency and CPU change |
| API backend (suggested next phase) | Flask / FastAPI on EC2 or ECS | Replaces the browser demo store with authenticated REST endpoints |
| Database | RDS PostgreSQL (Multi-AZ) | Stores users, courses, exams, attempts and results with automated backups |
| Object storage | Amazon S3 | Question assets, PDF reports and backup snapshots |
| Monitoring | Amazon CloudWatch | CPU, latency and error dashboards and alarms |
| Load testing | Apache JMeter | Generates real concurrent users against the deployed environment |

> **Important:** the Cloud Monitor and its telemetry are a deterministic **in-browser simulation** created for demonstration and teaching. No live AWS resources are connected. Only report support for thousands of concurrent users after load-testing a real deployment at that scale.

---

## Project structure

```
src/
  App.jsx                 Routes and role-based navigation
  main.jsx                Entry point, providers and styles
  components/             Layout, charts, modals, avatars, toasts, protected routes
  context/AppContext.jsx  Auth, persistence and all application actions
  data/seed.js            Demo database, accounts and courses
  lib/utils.js            Date, grading, evaluation and CSV helpers
  pages/                  Home, Login, Student, Exam, Faculty and Admin screens
  styles/                 base, public, dashboard, faculty-admin and exam CSS
public/
  favicon.svg, images/    Generated artwork for Home, Login and dashboards
```

---

## Notes and limitations

- This deliverable is a front-end demonstration. Passwords are stored in the browser for demo convenience only; a production system must hash passwords on a server and issue short-lived JWTs over HTTPS.
- Data lives in localStorage per browser and is not shared between devices.
- The cloud telemetry, uptime figures and load-test results are simulated; see the notices displayed inside the Admin screens.
- The email outbox is simulated in the browser; no real messages leave the device.
- Camera access requires a secure context (`https://` or `localhost` / `127.0.0.1`). Browsers remember a granted permission, and camera permission can be reset from the site settings at any time. Optional camera recordings are stored locally in IndexedDB for this browser and are not uploaded.
- Fullscreen mode uses the browser Fullscreen API. Some browsers block it inside iframes or when the page is not focused; the exam still runs normally in that case. The fullscreen preference is stored in localStorage (`cloudexam_fullscreen_pref`).
