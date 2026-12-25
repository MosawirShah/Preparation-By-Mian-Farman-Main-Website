<p align="center">
  <img src="screenshots/01-home.png" alt="Preparation By Mian Farman website, home page" width="100%">
</p>

<h1 align="center">Preparation By Mian Farman: Website</h1>

<p align="center">
  The web companion to a learning app for police course and recruitment exam candidates.<br>
  Courses, free timed MCQs in Urdu and English, and course payments reviewed by staff.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Tailwind_CSS-0F172A?logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white" alt="Firebase">
  <img src="https://img.shields.io/badge/Cloudflare_R2-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare R2">
</p>

> [!NOTE]
> **This is a portfolio showcase.** The website is a private client project, so its source code is not published here. The accounts and receipts in the screenshots are made-up samples, and payment details are masked.

**Status:** in development, not yet launched. The [Android app](https://play.google.com/store/apps/details?id=com.mianfarman.preparationByMianFarman) is on Google Play and has [its own showcase](https://github.com/MosawirShah/preparation-by-Mian-Farman).

## At a glance

| | |
|---|---|
| **What it is** | A website for finding courses, practising MCQs and paying for a course |
| **Who it is for** | Serving police personnel taking A1, B1, C1 and Recruit courses, and candidates for Constable and ASI posts |
| **What visitors do** | Browse courses and prices, and take free MCQ sets without an account |
| **What students do** | Sign in with Google, send a payment request and follow its status |
| **What staff do** | Review payments, open courses for students and update prices |
| **Built with** | Next.js, React, TypeScript, Tailwind CSS, Firebase and Cloudflare R2 |

## Screenshots

### Courses and MCQ practice

| Courses | Timed MCQ practice |
|---|---|
| <img src="screenshots/02-courses.png" alt="Course cards with Urdu titles and prices"> | <img src="screenshots/03-exam.png" alt="MCQ exam showing the right answer, a timer and question numbers"> |

### Students

| My account | Paying for a course |
|---|---|
| <img src="screenshots/04-dashboard.png" alt="Student account with enrolled courses and payment counts"> | <img src="screenshots/05-pay.png" alt="Payment page with three steps and masked account details"> |

### Staff

| Payment review | Course prices |
|---|---|
| <img src="screenshots/06-admin.png" alt="Staff list of payment requests with approve and reject buttons"> | <img src="screenshots/07-prices.png" alt="Admin page for changing course prices"> |

### On a phone

<table>
  <tr>
    <td align="center"><img src="screenshots/08-home-mobile.png" width="240" alt="Home page on a phone"><br><b>Home</b></td>
    <td align="center"><img src="screenshots/09-exam-mobile.png" width="240" alt="MCQ question on a phone"><br><b>MCQ practice</b></td>
    <td align="center"><img src="screenshots/10-dashboard-mobile.png" width="240" alt="Student account on a phone"><br><b>My account</b></td>
  </tr>
</table>

## Features

### For visitors

- **Course pages** for A1, B1, C1, Recruit, Constable, ASI Open Merit and ASI Fast Track, with current prices.
- **41 free MCQ sets** with a timer, instant right and wrong answers, skipping, and a results review.
- **Urdu and English together,** with Urdu set right to left in a Nastaliq typeface.
- **Free resources** listing the books and videos that open in the Android app.

### For students

- **Google sign-in** with the same account as the Android app.
- **Payment requests** with a choice of Easypaisa, JazzCash or RAAST, and a payment screenshot.
- **Live status:** waiting, approved or rejected, updated without refreshing the page.
- **Courses open in the Android app** as soon as a payment is approved.

### For staff

| Role | What they can do on the website |
|---|---|
| **Admin** | Review payments and change course prices |
| **Access manager** | Review payments |

Browser alerts for new payment requests are built and will be switched on at launch.

## How it works

### From payment to open course

```mermaid
flowchart LR
    A[Student pays outside<br/>the website] --> B[Uploads a screenshot]
    B --> C[Request waits<br/>for review]
    C --> D{Staff decision}
    D -- Approve --> E[Course opens in<br/>the Android app]
    D -- Reject --> F[Student sees the result<br/>and can send again]
```

The website does not take card details or money. Staff check each payment by hand.

### Overview

```mermaid
flowchart TB
    V[Visitors] --> P[Public pages<br/>rendered on the server and cached]
    S[Students and staff] --> A[Account and staff pages]
    P --> DB[Cloud Firestore]
    A --> AU[Firebase Authentication]
    A --> DB
    A --> CF[Cloud Functions]
    CF --> R2[Cloudflare R2<br/>payment screenshots]
    APP[Android app] --> DB
```

The website and the Android app share the same accounts and course data.

### Technology stack

| Area | Tools |
|---|---|
| **Website** | Next.js (App Router), React, TypeScript |
| **Design** | Tailwind CSS |
| **Sign-in** | Firebase Authentication with Google |
| **Data and server logic** | Cloud Firestore, Cloud Functions |
| **File storage** | Cloudflare R2 |
| **Testing** | Vitest, Firebase emulators, automated journeys in Chrome |

## Project highlights

- **Light public pages.** They are rendered on the server and carry no Firebase code, so candidates on slow connections download less.
- **Clear feedback on slow networks.** Pages show loading states, a failed upload can be retried, and a double click sends one request.
- **One source of truth.** Course access and prices are shared with the Android app, so the two cannot disagree.
- **Tested without real data.** Sign-in, payment and review journeys run against local emulators with made-up accounts.

## Roadmap

- [x] Public pages and free MCQ practice
- [x] Google sign-in and student account
- [x] Payment requests and staff review
- [ ] Course lessons on the website
- [ ] Paid MCQ sets and saved results
- [ ] Content and user management for staff

## Confidentiality

This repository contains only documentation and screenshots. Source code, configuration, credentials, course files and user data are excluded. The name, branding and content belong to their respective owners.

---

<p align="center">
  Developed by <a href="https://github.com/MosawirShah"><b>Mosawir Shah</b></a>
</p>
