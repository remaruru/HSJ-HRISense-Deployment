<div align="center">

# HSJ HRISense

**An AI-Assisted Workforce Administration System with Compliance Decision Support for Hospicio de San Jose**

![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-end%20to%20end-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22-5FA04E?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-5-2D3748?logo=prisma&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-database-4479A1?logo=mysql&logoColor=white)

</div>

<p align="center"><img src="docs/readme/public-landing.webp" alt="The public landing page" width="100%"><br><sub>The public landing page</sub></p>

**HSJ HRISense** is the workforce administration system we built for the Human Resource Department of
**Hospicio de San Jose (HSJ)**, a charitable care institution in the Philippines. It replaces paper forms and
spreadsheets with one system for employee records, attendance, schedules, leave, evaluations, training,
compliance, health records, recruitment, announcements and reports, and it adds **AI Assistance**: a
read-only, role-aware assistant that answers questions about the records each person is allowed to see.

Every rule is enforced by the server, every important action is written to an audit log, and the AI
only advises. Decisions always stay with people.

> All screenshots in this README were taken from a local copy running HRISense's demo data. The demo
> accounts use the reserved `example.com` domain, so no real employee data appears.

---

## Contents

- [Who uses HRISense](#who-uses-hrisense)
- [How it is built](#how-it-is-built)
- [Public website and Careers](#public-website-and-careers)
- [Signing in and account security](#signing-in-and-account-security)
- [Dashboard](#dashboard)
- [Employee Management](#employee-management)
- [Recruitment and Hiring](#recruitment-and-hiring)
- [Time and Attendance](#time-and-attendance)
- [Leave Management](#leave-management)
- [Performance Evaluations](#performance-evaluations)
- [Training and Seminars](#training-and-seminars)
- [Awards and Yearly Achievements](#awards-and-yearly-achievements)
- [Health and Compliance](#health-and-compliance)
- [Announcements and Notifications](#announcements-and-notifications)
- [Reports and Analytics](#reports-and-analytics)
- [AI Assistance](#ai-assistance)
- [Audit Logs](#audit-logs)
- [Settings and Help Center](#settings-and-help-center)
- [Security and privacy](#security-and-privacy)
- [Running HRISense](#running-hrisense)
- [Documentation](#documentation)
- [The team](#the-team)

Each module below has screenshots, a short explanation, and **step-by-step instructions** for every task.
The steps are the same 94 guides (298 steps) that HRISense shows in its own Help Center, so
they match the screens exactly. Select a guide to open it.

---

## Who uses HRISense

| Who | Access level | What they do |
|---|---|---|
| **HR Officer, HR Assistant/Staff, Sister** | **Full (HR)** | Run everything: employee records, onboarding, attendance imports, approvals, compliance, recruitment, reports, settings and the audit log |
| **Supervisors** (section heads and coordinators) | **Supervisor** | Their own records, plus the work view of their direct reports: attendance, schedules, leave endorsement, evaluations |
| **Employees** (all other staff) | **Employee** | Their own profile, attendance, schedule, leave, evaluations, training, compliance and announcements |
| **Job applicants** | **Public, no account** | Browse open positions, apply with documents, and check their status through a private link |

The access level comes from the person's **job role**. Changing someone's job role changes what they can
see the next time they sign in. A supervisor's **team** is exactly the people whose immediate supervisor
they are. Reporting lines are worked out automatically from the job-role hierarchy, and HR can override them.

<details>
<summary><b>What each access level sees in the menu</b></summary>

| Menu item | HR | Supervisor | Employee |
|---|:-:|:-:|:-:|
| Dashboard, My Profile | ✅ | ✅ | ✅ |
| My Team (direct reports) | — | ✅ | — |
| Employees (Directory, Add, Drafts, Archived, Org Chart) | ✅ | — | — |
| Recruitment (Overview, Job Openings, Applicants) | ✅ | — | — |
| Attendance (Daily Monitoring, Tally, Holiday Calendar, Work Schedule) | ✅ | ✅ | ✅ |
| Leave Management (Requests, Calendar, New Request) | ✅ | ✅ | ✅ |
| Evaluations, Training & Seminars | ✅ | ✅ | ✅ |
| Awards & Recognition, Yearly Achievements | ✅ | ✅ | ✅ |
| Compliance, Medical Records | ✅ | — | — |
| Psychological | ✅ | ✅ | ✅ |
| AI Assistance | ✅ | ✅ | ✅ |
| Reports & Analytics, Audit Logs | ✅ | — | — |
| Announcements, Notifications, Settings, Help Center | ✅ | ✅ | ✅ |

What a visible item shows still depends on the level: a supervisor opening Daily Monitoring sees *My
Attendance* and *Team Attendance*, while an employee sees only their own.

</details>

---

## How it is built

HRISense is written in **TypeScript end to end**: a React single-page web app, an Express REST API and a
MySQL/MariaDB database reached through Prisma, kept together in one npm-workspaces monorepo.

```mermaid
flowchart LR
  U["Staff and applicants"] -->|browser| W["Web app<br/>React + Vite"]
  W -->|"REST /api/v1 + live updates"| A["API<br/>Node.js + Express"]
  A -->|Prisma| D[("MySQL / MariaDB")]
  A --> B["Brevo<br/>email"]
  A --> O["OpenAI or Anthropic<br/>AI Assistance"]
  A --> N["Nager.Date<br/>Philippine holidays"]
  A --> G["Google<br/>sign-in and reCAPTCHA"]
```

| Layer | Technology |
|---|---|
| **Web app** | React 19, TypeScript, Vite, Tailwind CSS 4, TanStack Router, axios, Radix UI, Recharts, framer-motion, Sonner, lucide-react |
| **API** | Node.js 22, TypeScript, Express 4, Zod, Prisma 5 |
| **Database** | MySQL 8 or MariaDB 10.4+ |
| **Security** | JWT access and refresh tokens, bcrypt, Helmet, CORS, rate limits, per-browser wrong-password lock, Google Sign-In, Google reCAPTCHA v2 |
| **Files, imports and exports** | Multer, file-type, adm-zip, SheetJS, ExcelJS, PDFKit, jsPDF |
| **AI Assistance** | OpenAI (`gpt-4o-mini` by default) or Anthropic Claude, behind one provider layer |
| **Email** | Brevo transactional email |
| **Live updates** | Server-Sent Events |
| **Testing** | Node's built-in test runner through `tsx` (440 API tests) |

```text
apps/
  web/        React single-page app: pages, components, the Help Center and its guides
  api/        Express REST API: routes, services, Prisma schema and migrations, AI Assistance
packages/
  shared/     types and constants used by both the web app and the API
docs/         system reference, AI design, setup guide, screenshots
scripts/      development helpers (for example the port check before `npm run dev`)
```

---

## Public website and Careers

The landing page presents HRISense and links to the **Careers** site, where anyone can apply for an open
position at Hospicio without creating an account.

- Careers lists **only the positions accepting applications right now**, with search and filters.
- Each opening shows its unit, employment type, vacancies, closing date, overview, responsibilities and qualifications.
- The application form takes personal details, related experience and the required documents.
- After applying, the applicant receives a **private status link** to check their application without signing in.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/public-careers.webp" alt="Careers: the positions open right now"><br><sub>Careers: the positions open right now</sub></td>
<td width="50%" valign="top"><img src="docs/readme/public-opening.webp" alt="One job opening"><br><sub>One job opening</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/readme/public-apply.webp" alt="The application form"><br><sub>The application form</sub></td>
<td width="50%" valign="top"><img src="docs/readme/public-login.webp" alt="The sign-in page"><br><sub>The sign-in page</sub></td>
</tr>
</table>

#### Step by step (3 guides)

<details>
<summary><b>How the Public Careers Page Works</b> &nbsp;<sub>Public · HR</sub></summary>


Understand what a member of the public sees, so you can guide an applicant over the phone.


**Before you start**

- None. When nothing is open the page says so.


**Steps**

1. **Open the Careers page.** Go to the HRISense address followed by **/careers**. No sign-in is needed.

   *Where:* Browser → /careers<br>
   *You should see:* The page lists only the openings accepting applications now, with an **Open now** count. Search and the unit / employment-type filters narrow that list. With nothing open it says *There are no open positions right now*.

2. **Open a vacancy.** On an opening, select **View Opening** to read the full description, responsibilities, qualifications and the documents required.

   *Where:* Careers → vacancy<br>
   *You should see:* The vacancy page opens with everything HR entered when creating the opening.

3. **Start an application.** Select **Apply Now** — on the opening card or on the vacancy page.

   *Where:* Vacancy page → Apply<br>
   *You should see:* The application form opens.


**What happens next:** Applications submitted here appear on the Applicants page inside HRISense.

**If something goes wrong**

- *An applicant cannot find a position on the Careers page.* — Only an opening that is published (OPEN) and inside its opening and closing dates is listed. Check whether it is still a draft, has been closed or filled, or has passed its closing date.

**Tips**

- Applicants never get an HRISense account. Everything they need is on the public pages.

</details>

<details>
<summary><b>How an Applicant Submits an Application</b> &nbsp;<sub>Public · HR</sub></summary>


Apply for a published vacancy without needing an account.


**Before you start**

- The vacancy is published and still open.
- You have your resume and any documents the vacancy asks for saved on your device.


**Steps**

1. **Open the application form.** On the vacancy page, select the apply action.

   *Where:* /careers → vacancy → Apply<br>
   *You should see:* The application form opens.

2. **Fill in your details.** Enter your name, email address, mobile number (digits only, like 09171234567) and present address. **Sex**, **Religion** and **Years of related work experience** are optional — you may choose not to say. Tick **Privacy Consent** before submitting.

   *Important:* Use an email address you check regularly. It is the only way the hospital can contact you about your application.

   *Where:* Application form<br>
   *You should see:* The form is complete.

3. **Attach your documents.** Attach your resume and any documents listed on the vacancy.

   *Where:* Application form → attachments<br>
   *You should see:* Each attached file is listed on the form.

4. **Submit and keep your reference number.** Tick **I'm not a robot** if it is shown, submit the application, then write down the reference number shown on the confirmation page.

   *Important:* Keep the reference number and the status link. They are how you check your application later.

   *Where:* Application form → submit<br>
   *You should see:* A confirmation page shows your reference number, and an acknowledgement is emailed to you.


**What happens next:** HR reviews the application. You will be contacted by email as it progresses, and you can check the status yourself using the link on your confirmation.

**If something goes wrong**

- *The file will not attach.* — The résumé and cover letter must be PDF, DOC or DOCX, at most 5 MB each. The message under the file says which rule it broke.
- *The form says "Application already submitted".* — An application for this same opening already uses your email address or mobile number. Use the status link in your confirmation email instead of applying again. You may still apply for a different opening.
- *The form says the request took too long, or that it could not connect.* — Everything you entered is still on the form. Check your email first — if a confirmation arrived, the application was received. Otherwise select Submit Application again.
- *No acknowledgement email arrived.* — Check your junk folder. Your application is still recorded — keep the reference number from the confirmation page.

**Tips**

- Applying does not create an account. You do not need a password at any point.

</details>

<details>
<summary><b>How to Check an Application Status Without Signing In</b> &nbsp;<sub>Public · HR</sub></summary>


Let an applicant see where their application stands without giving them an account.


**Before you start**

- You have the status link from your application confirmation or acknowledgement email.


**Steps**

1. **Open the status link.** Open the status link from your confirmation page or acknowledgement email.

   The link is unique to one application and cannot be guessed. It is read-only — nothing can be changed through it.

   *Where:* Browser → application status link<br>
   *You should see:* The status page opens showing the position applied for and the current stage.

2. **Read the status.** Check the stage shown and any dates listed.

   *Note:* Only the information the hospital chooses to share is shown here. Internal notes and interview scores are never displayed.

   *Where:* Application status page<br>
   *You should see:* You can see the current stage of your application.


**What happens next:** The page reflects the stage recorded in HRISense, so it updates as HR moves the application along.

**If something goes wrong**

- *The page says "This status link is not valid".* — Copy the whole address, including everything after the last slash. If it still fails, contact HR with your reference number.
- *The page says "We couldn’t check your application".* — The link is fine — the page could not reach HRISense. Select Try Again, or come back in a few minutes.
- *I lost the link.* — Contact HR with your reference number and the email address you applied with.

**Tips**

- Do not share the link — it is specific to one application.

</details>


---

## Signing in and account security

Staff sign in with the **personal email** HR registered for them and their password.

- **Keep me signed in** keeps the session after the browser closes; otherwise it ends with the browser.
- **Continue with Google** signs in an *existing* account whose personal email matches the Google account. It never creates an account.
- A **reCAPTCHA** checkbox protects sign-in, Forgot password and job applications.
- After 3 wrong passwords, **that browser** waits 15 seconds, then 30 seconds, 1 minute and 15 minutes. The account itself is never locked by guessing, so nobody can lock someone else out.
- New accounts and HR-issued temporary passwords must be changed at the first sign-in. **Forgot password** emails a link to set a new password.

#### Step by step (8 guides)

<details>
<summary><b>How to Sign In to HRISense</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Open your HRISense account using the email address and password HR gave you.


**Before you start**

- HR has created your HRISense account and given you a temporary password.
- Your computer or phone can reach the HRISense address used by the hospital.


**Steps**

1. **Open the sign-in page.** Open your web browser and go to the HRISense address. If you try to open any other HRISense page while signed out, you are taken to the sign-in page automatically.

   *Where:* Web browser → HRISense address<br>
   *You should see:* The Sign in to HRISense screen appears, with an Email box and a Password box.

2. **Type your email and password.** Type your personal email — the one HR recorded as your login — in **Personal email**, then type your password in **Password**.

   *Tip:* Check that Caps Lock is off before typing your password.

   *Where:* Sign-in card → Email and Password<br>
   *You should see:* Both boxes are filled in.

3. **Decide whether to stay signed in.** Tick **Keep me signed in** only if this is your own device. Leave it unticked on a shared hospital computer.

   *Important:* On a shared computer, leave this unticked. Otherwise the next person to open the browser could reach your account.

   *Where:* Sign-in card → Keep me signed in<br>
   *You should see:* The tick box shows your choice.

4. **Select Sign In.** Tick **I'm not a robot** if it is shown, then select **Sign In to HRISense**. Until the box is ticked, the button reads **Please finish the CAPTCHA** and cannot be selected.

   *Tip:* If **Continue with Google** is shown, you can use it instead of steps 2 and 4 — but only with the Google account whose email is the same personal email HR registered. It never creates an account, and a temporary password must still be changed first.

   *Where:* Sign-in card → Sign In to HRISense<br>
   *You should see:* Your dashboard opens. If this is your first sign-in, you are asked to set your own password first.


**What happens next:** You land on the dashboard for your role, and the menu on the left shows the parts of HRISense you may use.

**If something goes wrong**

- *It says "Invalid email or password".* — Check the spelling of your email and make sure Caps Lock is off. If you still cannot get in, select "Forgot password?" on the sign-in page.
- *It takes me to a Change Password screen instead of the dashboard.* — That is normal for a new or reset account. Set your own password and you will continue straight to the dashboard.
- *The button says "Please finish the CAPTCHA".* — Tick **I'm not a robot** above the button (and complete the picture check if Google shows one). The box is needed for every sign-in, and again after each failed attempt.
- *The button says "Try again in …" after a wrong password.* — You get 3 tries. After the third wrong password in a row, each further one makes this browser wait before the next try: 15 seconds, then 30 seconds, then 1 minute, then 15 minutes for every further wrong password. Your account itself is never locked by wrong passwords, so you can still sign in from another device. A successful sign-in gives you your 3 tries back; otherwise wrong passwords are forgotten after an hour without failures.
- *It says my account is locked.* — HR Personnel locked the account on purpose (for example for a security concern). Ask them to unlock it.
- *It says my account is inactive.* — Ask HR Personnel to check your account. Deactivated accounts cannot sign in until HR reactivates them.
- *Continue with Google says no HRISense account is registered with this Google email.* — Google sign-in only works when your Google email is exactly the personal email HR recorded for you. Sign in with your email and password, or ask HR to check which email is on your account. Do not keep trying other Google accounts: repeated attempts with unregistered emails block Google sign-in on your network for a while.
- *It says Google sign-in is blocked on this network.* — Someone on your network tried Google sign-in with unregistered emails several times. Sign in with your email and password — that still works — and Google sign-in comes back on its own after about 30 minutes.
- *Nothing happens when I select Continue with Google.* — Your browser may be blocking pop-ups. Allow pop-ups for the HRISense address and try again, or sign in with your email and password.

**Tips**

- Always sign out when you leave a shared hospital computer.
- Save the HRISense address as a browser bookmark so it is quick to open.

</details>

<details>
<summary><b>Using "Keep Me Signed In"</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Decide whether HRISense should keep you signed in after you close the browser.


**Before you start**

- You are on the HRISense sign-in page.


**Steps**

1. **Find the tick box.** Underneath the Password box you will see **Keep me signed in**.

   When ticked, your session stays open after you close the browser. When unticked, closing the browser ends your session.

   *Where:* Sign-in card → Keep me signed in<br>
   *You should see:* You can see the tick box before you select Sign In.

2. **Choose based on the device.** Tick it on a device only you use. Leave it unticked on any shared computer, including nurse stations and office workstations used by several staff.

   *Important:* Never tick this on a shared computer. Anyone who opens the browser afterwards would be inside your account, including your own records.

   *Where:* Sign-in card → Keep me signed in<br>
   *You should see:* HRISense remembers your choice for the next time you sign in on this device.


**What happens next:** If you ticked it, you will usually go straight to your dashboard the next time you open HRISense on that device. If you left it unticked, you will be asked to sign in again.

**If something goes wrong**

- *I ticked it but I still have to sign in again.* — Sessions do expire after a period of inactivity, and clearing browser data ends them too. Simply sign in again.
- *I ticked it by mistake on a shared computer.* — Sign out from the profile menu at the top right. Signing out clears the saved session on that computer.

**Tips**

- If you are not sure whether a computer is shared, leave the box unticked.

</details>

<details>
<summary><b>Setting Your Password on First Sign-In</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Replace the temporary password issued by HR with a password that only you know.


**Before you start**

- You have the temporary password from your welcome email, or HR gave it to you directly.
- You have signed in with that temporary password.


**Steps**

1. **Sign in with the temporary password.** Sign in as normal with your personal email (the one HR registered) and the temporary password.

   HRISense knows the password is temporary and takes you straight to **Change Your Temporary Password**, which shows your registered email (partly hidden). Nothing else in HRISense opens until you set your own password — not even by typing another address.

   *Where:* Sign-in page → Sign In to HRISense<br>
   *You should see:* The Change Your Temporary Password screen appears instead of your dashboard.

2. **Enter your temporary password and your new one.** Type the temporary password in **Current Temporary Password**. Type your new password in **New Password**, then type the same password again in **Confirm New Password**.

   A checklist under the New Password box shows the rules. Every rule must be ticked before you can continue.

   *Important:* Your new password must be different from the temporary one.

   *Where:* Change Password screen<br>
   *You should see:* All the rules in the checklist turn green and the button becomes available.

3. **Save the new password.** Select **Set New Password & Continue**.

   *Where:* Change Password screen → Set New Password & Continue<br>
   *You should see:* Your dashboard opens. From now on you sign in with the new password.


**What happens next:** The temporary password stops working immediately. Use your new password from now on. If you were also signed in on another computer or phone, that one is signed out and needs the new password. Not ready yet? Select **Sign out** on the same screen.

**If something goes wrong**

- *The save button stays greyed out.* — Look at the checklist under the New Password box. Every rule must be met, and the two new password boxes must match exactly.
- *It says the current password is wrong.* — Type the temporary password carefully — it is easy to confuse letter O with the number 0. If it still fails, ask HR Personnel to issue a new one.
- *I never received the welcome email.* — Check your junk or spam folder first. The welcome email goes to your personal email address. If it is not there, ask HR Personnel to send new credentials.

**Tips**

- Choose something you can remember but others cannot guess. Do not use your birthday or your employee number.
- Never write your password on a note left at your workstation.

</details>

<details>
<summary><b>How to Change Your Password</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Set a new password while you are signed in, for regular security housekeeping.


**Before you start**

- You are signed in and you know your current password.
- Your new password must be at least 8 characters and include an uppercase letter, a lowercase letter, a number, and a special character.


**Steps**

1. **Open Settings.** Select **Settings** in the menu on the left, or open the profile menu at the top right and choose **Settings**. In the **Security** card, select **Change password**.

   *Where:* Settings → Security → Change password<br>
   *You should see:* The Security card shows Current password, New password and Confirm new password boxes.

2. **Fill in the three boxes.** Type your existing password in **Current password**, then your new password in **New password** and again in **Confirm new password**.

   The checklist shows which password rules you have met so far.

   *Where:* Settings → Security<br>
   *You should see:* The checklist is fully ticked and the update button becomes available.

3. **Save.** Select **Update password**.

   HRISense checks your current password before saving, so nobody can change your password from a computer you left open without knowing it.

   *Where:* Settings → Security → Update password<br>
   *You should see:* A confirmation message appears. The new password works immediately.


**What happens next:** Use the new password the next time you sign in.

**If something goes wrong**

- *It says my current password is incorrect.* — Type it again carefully. If you cannot remember it, sign out and use "Forgot password?" on the sign-in page.
- *It says the new password must be different from the current one.* — Choose a password you are not already using. Reusing the same password is not allowed.

**Tips**

- Changing your password does not affect any of your records — only how you sign in.

</details>

<details>
<summary><b>What to Do If You Forgot Your Password</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Get back into your account when you cannot remember your password, without waiting for HR.


**Before you start**

- You know the email address your HRISense account uses.
- You can open that mailbox.


**Steps**

1. **Select "Forgot password?".** On the sign-in page, select **Forgot password?** underneath the Password box.

   *Where:* Sign-in page → Forgot password?<br>
   *You should see:* The Forgot Password page opens with a single email box.

2. **Type your email address and send.** Type the email address your account uses, tick **I'm not a robot** if it is shown, and select **Send reset link**.

   For safety, HRISense always shows the same confirmation message, whether or not the address belongs to an account. That way nobody can use this page to discover who has an account.

   *Where:* Forgot Password page → Send reset link<br>
   *You should see:* A message confirms that if the address belongs to an account, a reset link has been sent to it.

3. **Open the link in your email.** Open the message from HRISense and select **Choose a new password**. Follow the Reset Your Password guide from there.

   *Important:* The link expires after a short time, and it can only be used once. If it has expired, simply request a new one.

   *Where:* Email → Choose a new password<br>
   *You should see:* The Reset Password page opens in your browser.


**What happens next:** Once you set a new password you can sign in with it straight away. Your old password stops working.

**If something goes wrong**

- *No email arrived.* — Wait a few minutes and check your junk or spam folder. Make sure you typed the address your account actually uses. If nothing arrives, ask HR Personnel to reset your password for you.
- *The link says it is invalid or has expired.* — Request a new reset link from the sign-in page. Each link can only be used once.

**Tips**

- If you are in a hurry, HR Personnel can issue new credentials immediately from your employee record.

</details>

<details>
<summary><b>Setting a New Password from the Emailed Link</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Set a brand-new password using the one-time link sent to your email.


**Before you start**

- You have the reset email in front of you.
- The link has not expired and has not already been used.


**Steps**

1. **Open the link.** Select **Choose a new password** in the email, or copy the address shown underneath the button into your browser.

   *Where:* Email → Choose a new password<br>
   *You should see:* The Reset Password page opens.

2. **Type your new password twice.** Type the new password in **New Password**, then again in **Confirm New Password**.

   The checklist shows the rules your password must meet.

   *Where:* Reset Password page<br>
   *You should see:* The checklist is fully ticked.

3. **Save and sign in.** Select **Set new password**, then sign in with the password you just chose.

   *Where:* Reset Password page → Set new password<br>
   *You should see:* A confirmation appears and you are returned to the sign-in page.


**What happens next:** The reset link is used up and cannot be opened again. Your new password works immediately.

**If something goes wrong**

- *The page says the link is no longer valid.* — Request a new one with "Forgot password?" on the sign-in page. Links expire and can only be used once.
- *The save button will not turn on.* — Check the rules checklist and make sure both password boxes match exactly.

**Tips**

- If you did not ask for a reset, you can ignore the email — your password is unchanged. Tell HR Personnel if it keeps happening.

</details>

<details>
<summary><b>How to Sign Out Safely</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Close your HRISense session so nobody else can use your account.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open your profile menu.** Select your name or photo at the top right of the screen.

   *Where:* Top bar → your name<br>
   *You should see:* A short menu appears with My Profile, Settings and Sign Out.

2. **Select Sign Out.** Select **Sign Out**.

   HRISense closes your session on this device. Simply closing the browser tab is not the same thing.

   *Where:* Profile menu → Sign Out<br>
   *You should see:* You are returned to the sign-in page.


**What happens next:** Anyone who opens HRISense on that computer afterwards has to sign in with their own account.

**If something goes wrong**

- *I closed the browser without signing out on a shared computer.* — Sign in again on that computer and sign out properly. If you had ticked "Keep me signed in", this is the only way to clear the saved session.

**Tips**

- Signing out on one computer does not sign you out on your other devices.

</details>

<details>
<summary><b>How to Sign In with Google</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Sign in to your own HRISense account through Google, without typing your HRISense password.


**Before you start**

- HR has already created your HRISense account. Google sign-in never creates an account.
- Your Google account email is exactly the personal email HR recorded as your login.
- Your browser allows pop-ups for the HRISense address.


**Steps**

1. **Choose whether to stay signed in.** On the sign-in page, tick **Keep me signed in** only if this is your own device.

   *Where:* Sign-in page → Keep me signed in<br>
   *You should see:* The tick box shows your choice. It works the same way as for a password sign-in.

2. **Select Continue with Google.** Under the **Sign In to HRISense** button, select **Continue with Google**, then pick your Google account in the Google window.

   If you close the Google window, nothing happens — you can simply try again or sign in with your password.

   *Where:* Sign-in page → Continue with Google<br>
   *You should see:* The Google window closes and HRISense signs you in.

3. **Continue as usual.** You land on your dashboard. If your account still has a temporary password, HRISense first asks you to set your own password, exactly as with a normal sign-in.

   *Where:* Dashboard<br>
   *You should see:* You are signed in with the same access you always have.


**What happens next:** You use HRISense exactly as after a password sign-in. Your access comes from your HRISense account, never from Google.

**If something goes wrong**

- *It says no HRISense account is registered with this Google email.* — Your Google email is not the personal email on your HRISense account. Sign in with your email and password, or ask HR which email is registered. Do not keep trying other Google accounts — repeated attempts with unregistered emails block Google sign-in on your network for a while.
- *It says Google sign-in is blocked on this network.* — Several unregistered Google accounts were tried from your network. Sign in with your email and password; Google sign-in comes back after about 30 minutes.
- *It says my account is locked or deactivated.* — Google sign-in follows the same account rules as a password. Ask HR Personnel to unlock a locked account or reactivate a deactivated one.
- *I do not see Continue with Google.* — Google sign-in is switched on by HRISense administrators. If it is not shown, sign in with your email and password.

**Tips**

- Signing out of HRISense does not sign you out of Google on that computer. On a shared computer, sign out of Google too.

</details>


---

## Dashboard

The first screen after signing in. There are three dashboards, one for each access level.

- **HR**: total employees, compliance needing action, compliance records waiting for review, leave awaiting HR's decision, recent activity and the attendance trend.
- **Supervisor**: team count, the team's compliance, who is late today and the team's presence.
- **Employee**: their own requirements, leave balances and weekly schedule.
- **Everyone**: announcements, a To Do list, recent activity, and a personal calendar with notes. HR can post calendar notes to employees.

<table>
<tr>
<td width="33%" valign="top"><img src="docs/readme/hr-dashboard.webp" alt="HR dashboard"><br><sub>HR dashboard</sub></td>
<td width="33%" valign="top"><img src="docs/readme/sup-dashboard.webp" alt="Supervisor dashboard"><br><sub>Supervisor dashboard</sub></td>
<td width="33%" valign="top"><img src="docs/readme/emp-dashboard.webp" alt="Employee dashboard"><br><sub>Employee dashboard</sub></td>
</tr>
</table>

#### Step by step (5 guides)

<details>
<summary><b>Navigating the HR Dashboard</b> &nbsp;<sub>HR</sub></summary>


See at a glance what needs HR attention today.


**Before you start**

- You are signed in as HR Personnel (HR Officer, HR staff or Sister).


**Steps**

1. **Open the dashboard.** Select **Dashboard** at the top of the menu. It is also the page you land on after signing in. Current announcements are shown first.

   *Where:* Left menu → Dashboard<br>
   *You should see:* The welcome panel shows your summary cards.

2. **Read the summary cards.** Check **Total Employees**, **Compliance: Action Required** (missing, expired or expiring records), **Compliance: Needs Review** (submitted records waiting for HR) and **Awaiting HR Decision** (leave requests waiting for you).

   *Where:* Dashboard → summary cards<br>
   *You should see:* You know which module needs you first.

3. **Check the attendance trend.** The **Attendance Trend** chart shows the monthly attendance rate from imported attendance records. Select **View breakdown** to see each month's counts.

   *Note:* A day with no imported record is never counted as an absence. Months with no imported attendance show no rate instead of zero.

   *Where:* Dashboard → Attendance Trend → View breakdown<br>
   *You should see:* You can see how each month's rate was worked out.

4. **Use your calendar and activity.** Below the chart is **My Calendar** (holidays, leave, trainings, interviews, deadlines, birthdays and notes). On the right, **Recent Activity** lists what you did in HRISense.

   *Where:* Dashboard → My Calendar / Recent Activity<br>
   *You should see:* You can plan the day and retrace your own recent actions.


**What happens next:** Open any module from the menu, or use **Quick actions** (the ⚡ button in the top bar) for common HR tasks.

**If something goes wrong**

- *The attendance chart says "No attendance data yet".* — No attendance has been imported. The chart appears once attendance records are imported from the biometric export.
- *There is no To Do list on my dashboard.* — That is intentional for HR: you work from the module pages, such as Leave Requests and Compliance.

**Tips**

- Selecting the HRISense logo at the top left brings you back to the dashboard from anywhere.

</details>

<details>
<summary><b>Navigating the Supervisor Dashboard</b> &nbsp;<sub>Supervisor</sub></summary>


Check on the staff who report to you and pick up what is waiting for your action.


**Before you start**

- You are signed in as a Head, Supervisor or Coordinator.
- HR has recorded you as the immediate supervisor of your staff.


**Steps**

1. **Open the dashboard.** Select **Dashboard** in the menu. Current announcements are shown first.

   *Where:* Left menu → Dashboard<br>
   *You should see:* The welcome panel shows your team cards.

2. **Read the team cards.** Check **Team Count** (your direct reports), **Team Compliance: Action Required**, **Team Compliance: Needs Review** and **Late Today**.

   Only staff whose immediate supervisor is you are counted — not everyone in your unit.

   *Where:* Dashboard → team cards<br>
   *You should see:* You see your team's standing for today.

3. **See who is in.** Read **Team Presence Today** and **Late & Tardiness Log Monitoring**. Select **View All Records** to open Daily Monitoring.

   *Note:* These show the attendance that has been imported. A team member with no imported record is not shown as absent.

   *Where:* Dashboard → Team Presence Today<br>
   *You should see:* You know who has an attendance record today.

4. **Work through your To Do list.** On the right, **To Do** lists what is waiting on you — for example leave to endorse or an evaluation to complete. Select an item to open it. **Hide** removes an item from the list; **Show hidden** brings hidden items back.

   *Where:* Dashboard → To Do<br>
   *You should see:* Each task opens the page where you complete it.


**What happens next:** Leave you endorse goes on to HR for the final decision.

**If something goes wrong**

- *My team looks empty or someone is missing.* — Your team is the staff whose immediate supervisor is you. Ask HR to check the supervisor recorded on that person's profile.

**Tips**

- Use **Quick actions** (⚡ in the top bar) to jump to My Team, Leave Requests or Team Attendance.

</details>

<details>
<summary><b>Navigating Your Dashboard</b> &nbsp;<sub>Employee</sub></summary>


See your own work information in one place.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open the dashboard.** Select **Dashboard** in the menu. It is where you land after signing in. Announcements for you are shown first.

   *Where:* Left menu → Dashboard<br>
   *You should see:* The welcome panel shows your requirement cards.

2. **Check your requirements.** Read **My Requirements: Action Required** (missing or expired), **Expiring Soon** and **Awaiting HR Review** (submitted, not yet reviewed).

   *Where:* Dashboard → requirement cards<br>
   *You should see:* You know whether any requirement needs your attention.

3. **Check your leave and your week.** **Your Leave Balances** shows the days available to file for each leave type; select **View breakdown** to see allotted, used, pending and forfeited days. **Weekly Work Schedule** shows this week's shifts.

   *Where:* Dashboard → Your Leave Balances / Weekly Work Schedule<br>
   *You should see:* You know how many days you can file and when you work.

4. **Use your To Do list and calendar.** **To Do** on the right lists what is waiting on you, such as an evaluation to complete. **My Calendar** shows holidays, your leave, trainings, deadlines and your notes.

   *Where:* Dashboard → To Do / My Calendar<br>
   *You should see:* Selecting a To Do item opens the page where you complete it.


**What happens next:** You can file leave, open **My Profile** or check your attendance from the menu or from **Quick actions** (⚡ in the top bar).

**If something goes wrong**

- *My schedule panel is empty.* — A weekly schedule has not been set for you yet. Ask your supervisor or HR.
- *My leave balance looks wrong.* — Vacation, Sick, Bereavement, Paternity and Solo Parent balances follow your completed years of service; other balances are entered by HR. Open **View breakdown**, or your profile's Leave tab, to see how each figure was reached, and contact HR if it still looks wrong.

**Tips**

- The bell at the top right shows notifications addressed to you.

</details>

<details>
<summary><b>How to Use My Calendar and Notes</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Plan your days from one calendar and keep short notes for yourself.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open My Calendar.** On your **Dashboard**, scroll to **My Calendar**. Switch between **Day**, **Week** and **Month**, and use **Show:** to choose which kinds of entries appear.

   It combines approved holidays, leave, trainings you are part of, deadlines, birthdays (HR: everyone's; supervisors: their team's), interviews (HR) and notes — only what you are allowed to see.

   *Where:* Dashboard → My Calendar<br>
   *You should see:* The calendar shows the entries you chose.

2. **Add a note.** Pick a date, type a title (and optional details), and select **Add Note**.

   A note you add is private: it is marked **Only you**.

   *Where:* My Calendar → Add Note<br>
   *You should see:* The note appears on that date.

3. **Mark it done, edit or delete it.** Tick a note to mark it done (untick to reopen). Use the edit button and **Save** to change it, or delete it.

   *Where:* My Calendar → note<br>
   *You should see:* Done notes are crossed out; overdue ones are flagged.


**What happens next:** **Recent Activity**, on the right of the dashboard, lists what you did in HRISense, newest first. Only you see it; use **Show activity as of a date** to look further back.

**If something goes wrong**

- *I cannot edit a note someone posted to me.* — Only the person who wrote a note can change or remove it.

**Tips**

- Your private notes are never shown to HR or anyone else.

</details>

<details>
<summary><b>How to Post a Calendar Note to Employees (HR)</b> &nbsp;<sub>HR</sub></summary>


Remind staff of a date — for example a fire drill — on their own calendars.


**Before you start**

- You are signed in as HR Personnel.


**Steps**

1. **Open Post to employees.** On your dashboard, in **My Calendar**, select **Post to employees**.

   *Where:* Dashboard → My Calendar → Post to employees<br>
   *You should see:* The "Post a note to employees" window opens.

2. **Choose who sees it and post.** Choose **All employees** or **Selected employees** (search and pick them), enter the date, title and optional details, and post it.

   *Where:* Post a note to employees → post<br>
   *You should see:* The note shows as posted to everyone or to the people you picked, and each recipient gets a notification.


**What happens next:** Only you can edit or remove the note. Removing it takes it off everyone's calendar.

**If something goes wrong**

- *It says to choose at least one employee.* — With **Selected employees**, pick at least one person.

**Tips**

- For a formal notice with read tracking, use Announcements instead.

</details>


---

## Employee Management

The master record of every staff member (the **201 file**) and everything built on it. HR, supervisors
and employees each have their own screen, never one screen with buttons hidden.

- **Employee Directory** (HR): search, filter by state, find records with a pending supervisor, choose columns and export.
- **Add Employee**: an eight-step onboarding wizard (personal information, contact and address, employment details, government numbers, emergency contacts, education and licenses, document uploads, review and confirm). It shows the supervisor HRISense will assign, and creates the login account. Unfinished onboardings are kept as **drafts**.
- **Employee profile** (HR): every section of the 201 file, profile completion, documents, schedule, attendance, leave, evaluations, training, compliance and health records. HR edits details, sets or overrides the supervisor, and manages the login account (activate, deactivate, lock, force a password change, issue new credentials).
- **Archive and restore**: archiving keeps the whole history but blocks the sign-in.
- **Org Chart**: the live reporting structure, with **Additional Oversight** for sub-supervisors.
- **My Profile** (everyone): your own record. You update your contact numbers, addresses, emergency contacts and photo; HR keeps the rest.
- **My Team** (supervisors): the work view of your direct reports. It shows no personal details, birth dates or employee numbers.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/hr-employees.webp" alt="Employee Directory"><br><sub>Employee Directory</sub></td>
<td width="50%" valign="top"><img src="docs/readme/hr-onboard.webp" alt="Add Employee: the onboarding wizard"><br><sub>Add Employee: the onboarding wizard</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/readme/hr-employee-profile.webp" alt="An employee's 201 profile (HR)"><br><sub>An employee's 201 profile (HR)</sub></td>
<td width="50%" valign="top"><img src="docs/readme/hr-org-chart.webp" alt="Org Chart"><br><sub>Org Chart</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/readme/emp-profile.webp" alt="My Profile (employee)"><br><sub>My Profile (employee)</sub></td>
<td width="50%" valign="top"><img src="docs/readme/sup-my-team.webp" alt="My Team (supervisor)"><br><sub>My Team (supervisor)</sub></td>
</tr>
</table>

#### Step by step (18 guides)

<details>
<summary><b>How to Search and Filter the Employee Directory</b> &nbsp;<sub>HR</sub></summary>


Locate an employee record quickly, or produce a list of staff.


**Before you start**

- You are signed in as HR Personnel. The Employee Directory is HR's screen; supervisors use **My Team** and everyone uses **My Profile**.


**Steps**

1. **Open the directory.** In the menu, open **Employees** and select **All Employees**.

   *Where:* Left menu → Employees → All Employees<br>
   *You should see:* The directory lists active employees with their state, job role, unit, supervisor and profile completion.

2. **Search.** Type part of a name, employee ID, job role, unit or department in the search box.

   *Where:* Employee Directory → search<br>
   *You should see:* The list narrows as you type.

3. **Filter the list.** Use the state buttons (for example Active or On Leave) and the **Pending Assignment** filter for staff without a confirmed supervisor. Open **Advanced Directory Filters** for **Unit**, **Department**, **Job Role**, **Account Status**, **Record Scope** (active, archived or both) and **Hired From / Hired To**.

   *Where:* Employee Directory → filters<br>
   *You should see:* Only matching employees remain.

4. **Export or adjust the columns (optional).** Use the export button to download the current page, the selected rows or every matching employee as Excel, PDF or CSV. **Toggle Columns** chooses which columns show.

   *Where:* Employee Directory → export / Toggle Columns<br>
   *You should see:* The file downloads with the employees you chose.


**What happens next:** Select a row to open that employee's profile in Employee Management.

**If something goes wrong**

- *I cannot find someone I know works here.* — Clear the search and filters. If the person has left, set **Record Scope** to include archived employees, or open **Archived Employees**.

**Tips**

- Select a profile completion figure to see what is missing from that 201 file.

</details>

<details>
<summary><b>How to Onboard a New Employee (201 Setup)</b> &nbsp;<sub>HR</sub></summary>


Register a newly hired staff member, create their 201 file, and issue their HRISense login.


**Before you start**

- You are signed in as HR Personnel.
- You have the employee's personal details, personal email (it becomes their login), mobile number, present address and at least one emergency contact.
- The Unit and Job Role already exist in HRISense.
- You do NOT need to prepare an employee number — HRISense generates it.


**Steps**

1. **Start the wizard.** On the **Employees** page select **+ Add Employee**, or select **Add Employee** in the menu on the left.

   *Where:* Employees page → + Add Employee<br>
   *You should see:* The wizard opens at Step 1, Personal Information, with all eight steps shown across the top.

2. **Step 1 — Personal Information.** Fill in **First Name**, **Middle Name** (if any), **Last Name**, **Sex**, **Date of Birth** and **Civil Status**. **Blood Type**, **Number of Children** and **Spouse Name** (shown when civil status is not Single) are optional. Then select **Next**.

   *Tip:* Spell names exactly as they appear on government IDs. Leave an optional field blank rather than typing "N/A" — blank means not provided, and 0 is a real answer for children.

   *Important:* If a required field is empty, HRISense tells you which one before letting you move on.

   *Where:* Onboarding wizard → Step 1 → Next<br>
   *You should see:* The wizard moves to Step 2, Contact & Address.

3. **Step 2 — Contact & Address.** Fill in **Personal Email (login)**, **Mobile Number** and **Present Address**. Add a telephone number, **Permanent / Provincial Address**, and — only for staff who live at Hospicio — **HSJ Residence** and **Unit / Dorm**, then select **Next**.

   The personal email is the employee's HRISense sign-in email, and the welcome message with the temporary password is sent to it. There is no separate work email.

   *Important:* Personal email, mobile number and present address are required. The personal email cannot already be another account's login.

   *Where:* Onboarding wizard → Step 2 → Next<br>
   *You should see:* The wizard moves to Step 3, Employment Details.

4. **Step 3 — Employment Details.** Choose the **Unit**, **Job Role**, **Work Schedule**, **Employment Status**, **Employment State** and **Date Hired**, then select **Next**.

   HRISense works out the immediate supervisor from the job role hierarchy and shows the result on this step (or why it is pending). To use someone else, select **Change Supervisor**, choose an active employee and give a reason — it is saved as a manual override. On this step you also tick **Leave eligibility** (Paternity, Solo Parent) if HR has confirmed it; HRISense never infers it.

   *Where:* Onboarding wizard → Step 3 → Next<br>
   *You should see:* The wizard moves to Step 4, and the supervisor preview shows either a name or a pending notice.

5. **Step 4 — Government Numbers.** Enter the **SSS**, **PhilHealth**, **Pag-IBIG** and **TIN** numbers. For any other ID (passport, UMID …) select **+ Add Government ID** and fill in the **ID Type** and **ID Number**. Then select **Next**.

   *Tip:* Leave a box blank if the number has not been issued yet — you can add it later from the 201 profile.

   *Where:* Onboarding wizard → Step 4 → Next<br>
   *You should see:* The wizard moves to Step 5, Emergency Contacts.

6. **Step 5 — Emergency Contacts.** Enter **Emergency Contact 1** — **Contact Person**, **Relationship** and **Mobile Number**. Select **+ Add Emergency Contact** for up to two more, then select **Next**.

   *Important:* The first contact is required. Every contact you add needs all three details. At most three contacts.

   *Where:* Onboarding wizard → Step 5 → Next<br>
   *You should see:* The wizard moves to Step 6, Education & Licenses.

7. **Step 6 — Education & Licenses.** Fill in what applies, then select **Next**: the **PRC License #** and **Profession** (then its **Issued** and **Valid Until** dates); a TESDA **national certificate** number, qualification and valid-until date; and **education** — schools, course, **Graduated**, diploma and vocational qualification.

   *Tip:* Everything on this step is optional. Leave PRC and NC blank for roles that do not need them — they never lower profile completion.

   *Where:* Onboarding wizard → Step 6 → Next<br>
   *You should see:* The wizard moves to Step 7, Document Uploads.

8. **Step 7 — Document Uploads.** Attach the **Profile Photo**, **Resume / CV**, **Employment Contract**, **Government IDs** and any other documents (license, certificate and diploma copies included), then select **Next**.

   *Tip:* This step is optional. You can add documents at any time from the Documents tab of the 201 profile.

   *Where:* Onboarding wizard → Step 7 → Next<br>
   *You should see:* The wizard moves to Step 8, Review & Confirm.

9. **Step 8 — Review & Confirm.** Check the summary, including the welcome-email preview showing the personal email address it will go to. Use **Back** to correct anything or **Save as Draft** to finish later. When everything is right, select **Confirm & Onboard Employee**.

   *Important:* The temporary password appears only once, on the screen that follows. Copy it or download the PDF before you leave the page.

   *Where:* Onboarding wizard → Step 8 → Confirm & Onboard Employee<br>
   *You should see:* A confirmation screen shows the generated employee number (HSJ-XXXX), the sign-in email, how many documents were saved, the one-time temporary password, and whether the welcome email actually reached the employee.


**What happens next:** The employee appears in the directory and the org chart, and can sign in with the sign-in email and temporary password. They must set their own password the first time. If the confirmation screen said the welcome email was not delivered, give the temporary password to the employee yourself.

**If something goes wrong**

- *It says a HRISense account already exists for this email.* — Each login email must be unique. Check whether the person already has a record, including an archived one, before creating a new account.
- *It lists fields I still need to complete.* — Go back to the step named in the message. Personal email, mobile number, present address and emergency contact 1 (person, relationship and mobile number) are required.
- *I closed the page before saving the temporary password.* — The password is never shown again. Open the 201 profile, go to Account Management, and use Reset & send new credentials.
- *The screen says the welcome email was not sent.* — Email delivery may be switched off for this installation, or the address may be unreachable. Give the credentials to the employee directly and ask your system administrator to check the email settings.
- *The summary says supervisor assignment is pending.* — The employee is still created. Open their 201 profile and use Override Supervisor, or ask for the job role hierarchy to be confirmed.

**Tips**

- HRISense generates the employee number itself, in the format HSJ-XXXX. You never type it in.
- Use Download PDF on the confirmation screen to save a credential sheet you can hand to the employee.

</details>

<details>
<summary><b>How to Save, Resume and Discard Onboarding Drafts</b> &nbsp;<sub>HR</sub></summary>


Continue an onboarding you started earlier, or clear away one that is no longer needed.


**Before you start**

- You are signed in as HR Personnel.
- At least one draft has been saved.


**Steps**

1. **Save your progress.** At any step of the onboarding wizard, select **Save as Draft**.

   Everything you have typed so far is kept, and the draft appears under Draft Employees.

   *Where:* Onboarding wizard → Save as Draft<br>
   *You should see:* A confirmation appears and the sidebar badge next to Draft Employees increases.

2. **Open the drafts list.** In the menu on the left, open **Employees** and select **Draft Employees**.

   *Where:* Left menu → Employees → Draft Employees<br>
   *You should see:* The drafts page lists each saved onboarding with the name entered so far and when it was last changed.

3. **Resume or discard.** Select **Resume** to reopen the wizard with everything filled in as you left it. To remove a draft for someone who will not be joining, select the delete action and confirm.

   *Important:* Deleting a draft permanently removes the information typed into it. It does not affect any real employee record.

   *Where:* Draft Employees → Resume / Delete<br>
   *You should see:* Resuming reopens the wizard; deleting removes the draft from the list.


**What happens next:** When you finalise a resumed draft, the draft is closed automatically and the employee joins the active directory.

**If something goes wrong**

- *The drafts page is empty.* — All previous drafts were either finalised or deleted. Select + Add Employee to start a new one.
- *A draft came from a hired applicant.* — Applicants converted from Recruitment arrive here with their details already filled in. Resume the draft and complete the remaining steps as usual.

**Tips**

- The number beside Draft Employees in the menu is how many drafts are waiting.

</details>

<details>
<summary><b>How to Read an Employee 201 Profile</b> &nbsp;<sub>HR</sub></summary>


Find any piece of information HRISense holds about one employee.


**Before you start**

- You are signed in as HR Personnel (HR Officer or Sister).
- Employee Management is HR's screen. Supervisors see their direct reports in **My Team**; everyone sees themselves in **My Profile**.


**Steps**

1. **Open the profile.** From the **Employees** directory, select the employee's row.

   *Where:* Employees directory → employee row<br>
   *You should see:* The profile opens, labelled Employee Management, with the employee's photo, name, employee number, job role and status tags at the top, and a profile completion figure on the right.

2. **Move between the sections.** Use the section list: **Profile** (Overview, Personal, Contact, Employment, Government, Education, Emergency), **Work** (Schedule, Attendance, Leave Balances, Evaluations, Training), **Records** (Documents, Compliance, Medical, Psychological, Timeline) and **Access** (Account Management).

   Employment shows the employment status, employee status, date hired and length of service, the immediate supervisor and any additional overseers.

   *Note:* Where a value has not been filled in, the profile says "Not provided" rather than leaving the space blank or showing a placeholder.

   *Where:* Employee profile → section list<br>
   *You should see:* The chosen section loads beside the list (below it on a phone).

3. **Use the profile completion figure.** On the right of the header, check the completion percentage, select **View breakdown**, and use **View all** to see the missing items.

   The breakdown names every part of the 201 file, its points, and whether it is complete, so you know exactly what to chase.

   *Where:* Employee profile → Profile completion<br>
   *You should see:* You can see at a glance what is still outstanding for this employee.


**What happens next:** From the profile you can edit details, manage documents, set the weekly schedule, override the supervisor, archive or restore, and manage the login account.

**If something goes wrong**

- *A section says there are no records.* — That is normal for a new employee. Training, evaluation and attendance history only build up over time.
- *I opened my own record here.* — That is your record as Employee Management shows it. For your self-service view, open **My Profile** in the menu on the left.

**Tips**

- Use **Back to Employee Directory** at the top left to return to the employee list.

</details>

<details>
<summary><b>How to Open Your Own Profile (My Profile)</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


See the information HRISense holds about you, in one place.


**Before you start**

- You are signed in to HRISense. Every account has My Profile — HR, Sister, supervisors, heads, coordinators and employees.


**Steps**

1. **Open My Profile.** Select **My Profile** in the menu on the left (just under Dashboard). You can also select your name at the top right and choose **My Profile**.

   *Where:* Left menu → My Profile<br>
   *You should see:* Your profile opens with your photo, name, job role, unit, employee ID, status and profile completion at the top.

2. **Look through your sections.** Use the section list: **My Profile** (Overview, Personal, Contact, Employment, Government, Education & Licenses, Emergency, Documents), **Work** (Schedule, Attendance, Leave, Evaluations, Training), **Health & Compliance** (Compliance, Medical, Psychological) and **Account** (Account & Security, Record History).

   You see only your own records, and each area follows its own privacy rules — for example, documents appear only when HR has marked them visible to you, and medical and psychological records show what those modules show an employee.

   *Where:* My Profile → section list<br>
   *You should see:* Each section shows your own information.

3. **Check your profile completion.** Select **View breakdown** under the percentage.

   It lists every item that counts, its points, and whether it is complete or missing. Sections with missing items show a red count in the section list.

   *Where:* My Profile → Profile completion → View breakdown<br>
   *You should see:* You know exactly what is still missing.


**What happens next:** To change your phone numbers, addresses, emergency contacts or religion, select **Edit My Profile**. Everything else is kept by HR.

**If something goes wrong**

- *My name, job role, unit or government numbers are wrong.* — These are kept by HR. Ask HR Personnel to correct them.
- *A document I expected is not listed.* — Only documents HR has marked as visible to the employee appear on your profile.

**Tips**

- HR and Sister also use My Profile for themselves; administering employee records stays in Employee Management.

</details>

<details>
<summary><b>How to Update Your Own Details (Edit My Profile)</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Keep your own contact information up to date without waiting for HR.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open Edit My Profile.** Open **My Profile** and select **Edit My Profile** in the header.

   *Where:* My Profile → Edit My Profile<br>
   *You should see:* A short form opens with only the details you can change: mobile number, home phone, present address, permanent address, religion and emergency contacts.

2. **Make your changes.** Change what you need. You can list up to three emergency contacts; the first one is required. Mobile number and present address cannot be left blank.

   *Note:* Your name, personal email (which is also how you sign in), employment details, job role, unit, supervisor and government IDs are kept by HR, so they are not in this form. Your profile photo and banner have their own camera buttons on your profile card.

   *Where:* Edit My Profile<br>
   *You should see:* The **Review changes** button becomes available once something has changed.

3. **Review and save.** Select **Review changes**, check the list of old and new values, then select **Save changes**.

   *Where:* Edit My Profile → Review changes → Save changes<br>
   *You should see:* "Your profile has been updated." Your profile shows the new details.


**What happens next:** The change is recorded in your record's history. HR sees the updated details straight away.

**If something goes wrong**

- *I need to change my email address.* — Your personal email is also your sign-in, so HR Personnel changes it for you.
- *I want to change my profile photo or banner.* — On My Profile, point at your photo (or the banner above it) and select the camera button — on a phone or tablet it is always shown. Choose a JPG, PNG or WEBP image of up to 5 MB. The new image replaces the old one, which is removed. **Remove banner** (the bin button) brings back the default banner. Your supervisor and HR see the same photo and banner.

**Tips**

- Select **Back to editing** on the review step to change something before you save.

</details>

<details>
<summary><b>How to Use My Team</b> &nbsp;<sub>Supervisor</sub></summary>


Look after the employees you are responsible for: their schedules, attendance, leave, training, compliance and documents.


**Before you start**

- You are signed in as a supervisor, head or coordinator.
- My Team lists the employees whose immediate supervisor is you. HR sets reporting lines.


**Steps**

1. **Open My Team.** Select **My Team** in the menu on the left.

   *Where:* Left menu → My Team<br>
   *You should see:* Your direct reports are listed with their job role, unit, status and profile completion. On a phone each person is a card.

2. **Find someone.** Search by name, employee ID or job role, or filter by job role or status. Select a completion percentage to see how it is calculated.

   *Where:* My Team → search and filters<br>
   *You should see:* The list narrows to the people you are looking for.

3. **Open a team member.** Select **View** (or **View profile** on a phone).

   The Team Member Profile shows their work profile and the sections a supervisor uses: Schedule (you can set their weekly schedule), Attendance, Leave Requests, Training, Compliance and Documents.

   *Where:* My Team → View<br>
   *You should see:* The profile opens under *My Team → their name*.


**What happens next:** To endorse a pending leave request, select **Open Leave Requests** from the Leave Requests section. Evaluations you are asked to give are under **Evaluations**.

**If something goes wrong**

- *Someone in my unit is not on My Team.* — My Team follows reporting lines, not units. If they should report to you, ask HR to check their immediate supervisor.
- *I cannot see a team member's address, phone numbers or government IDs.* — Personal details stay between HR and the employee. Supervisors see the work profile.
- *It says "This employee is not on your team".* — You can open only the people who report directly to you — not a coordinator's staff below you, and not archived records.

**Tips**

- Supervisors cannot edit, archive or restore employee records; those changes go through HR.

</details>

<details>
<summary><b>How to Edit Employee Details</b> &nbsp;<sub>HR</sub></summary>


Keep an employee's 201 file accurate when something changes.


**Before you start**

- You are signed in as HR Personnel.
- You have the correct new information, ideally with supporting documents.


**Steps**

1. **Open the edit form.** Open the employee's 201 profile and select **Edit Profile** at the top right.

   *Note:* Another HR person's or Sister's record is view-only: only Sister changes it, and only Sister gives an HR job role. Nobody changes their own date hired or leave eligibility.

   *Where:* Employee profile → Edit Profile<br>
   *You should see:* The edit form opens with the current values filled in.

2. **Change what needs changing.** Update the fields you need. Changing the **Unit** clears the Department and Job Role so you can pick ones that belong to the new unit. **Experience before Hospicio (years)** is optional: with the start date it gives the **Total Experience** shown on the profile and used by AI Assistance.

   *Important:* Changing the job role can change what the employee is allowed to see in HRISense, because permissions follow the job role.

   *Where:* Edit form<br>
   *You should see:* The form shows your new values.

3. **Save.** Select **Review Changes**, check the list of old and new values, then select **Confirm Save**.

   The change is recorded in the employee's Timeline, showing who made it and when.

   *Where:* Edit form → Review Changes → Confirm Save<br>
   *You should see:* A confirmation appears and the profile shows the updated values.


**What happens next:** The updated values are used everywhere in HRISense straight away, and the change is visible in the Timeline tab.

**If something goes wrong**

- *The job role list is empty after I changed the unit.* — Job roles belong to units. Choose the unit first, then the department, then the job role.
- *It says the email address is already in use.* — The personal email is also the login, so it must be unique. Check whether another record — possibly an archived one — already uses it.

**Tips**

- Use the Timeline tab to see the history of changes made to a record.

</details>

<details>
<summary><b>How to Set or Override an Employee's Supervisor</b> &nbsp;<sub>HR</sub></summary>


Make sure each employee reports to the right person, because the reporting line decides who can see their records and endorse their leave.


**Before you start**

- You are signed in as HR Personnel.
- You know who the employee actually reports to.


**Steps**

1. **Open the Employment tab.** Open the employee's 201 profile and select the **Employment** tab.

   The Immediate Supervisor section shows the current supervisor, how it was decided, and any pending notice.

   *Where:* Employee profile → Employment<br>
   *You should see:* You can see either a supervisor card or a note that no supervisor is assigned.

2. **Choose Override Supervisor.** Select **Override Supervisor**, choose the correct person from the list, and type the reason for the change.

   *Important:* A reason is required. It is stored with the record so anyone reviewing the file later can see why the reporting line was changed by hand.

   *Where:* Employment tab → Override Supervisor<br>
   *You should see:* The dialog accepts your choice and the reason.

3. **Save the assignment.** Confirm the change.

   *Where:* Override dialog → confirm<br>
   *You should see:* The Employment tab shows the new supervisor with a "Manual Override Active" note and your reason.


**What happens next:** The new supervisor can see this employee in their team, view their attendance, and endorse their leave requests. The change is recorded in the Timeline.

**If something goes wrong**

- *The profile says "Pending HR Review".* — HRISense could not work out a supervisor from the job role hierarchy. Set one by hand using Override Supervisor.
- *A supervisor says they cannot see one of their staff.* — Open that employee's Employment tab and check who is recorded as their immediate supervisor.

**Tips**

- The Org Chart is the quickest way to see whether reporting lines look right across a whole unit.

</details>

<details>
<summary><b>How to Manage an Employee's Login Account</b> &nbsp;<sub>HR</sub></summary>


Control whether and how an employee can sign in to HRISense.


**Before you start**

- You are signed in as HR Personnel.
- The employee has a login account.


**Steps**

1. **Open Account Management.** Open the employee's 201 profile and select the **Account Management** tab.

   *Note:* Another HR person's or Sister's account is view-only; only Sister manages it.

   *Where:* Employee profile → Account Management<br>
   *You should see:* The panel shows the sign-in email, when the account was created, when the employee last signed in, and whether the account is active or locked.

2. **Activate or deactivate.** Use **Deactivate** to stop the employee signing in without deleting anything, and **Activate** to restore access.

   A deactivated account keeps all its records. The employee simply cannot sign in.

   *Important:* You cannot deactivate or lock your own account; another HR administrator must.

   *Where:* Account Management → Activate / Deactivate<br>
   *You should see:* The status shown at the top of the panel changes.

3. **Lock or unlock.** Use **Lock** to block sign-in for one hour for a security concern, and **Unlock** to clear it. Wrong passwords never lock an account — they only make the browser that typed them wait.

   *Where:* Account Management → Lock / Unlock<br>
   *You should see:* The lock state changes, and an unlocked account can sign in again straight away.

4. **Force a password change.** Under **Force password change**, select **Require change** to make the employee set a new password the next time they sign in.

   Their current password keeps working until they sign in, at which point they must choose a new one. Use this when a password may have been seen by somebody else but the employee still knows it.

   *Where:* Account Management → Force password change<br>
   *You should see:* The panel shows that a password change is required at the next sign-in.


**What happens next:** Every one of these actions is recorded in the activity history with your name and the time.

**If something goes wrong**

- *The tab says the employee has no login account.* — Accounts are created during onboarding. If an older record has none, contact your system administrator.
- *An employee says they are locked out but the panel shows no lock.* — Wrong passwords make their browser wait (up to 15 minutes) without locking the account, so they can still sign in from another device, and Unlock does not shorten that wait. Also check whether the account is deactivated. Reset & send new credentials is the quickest fix for a forgotten password.

**Tips**

- Deactivate is the right choice for long absences; lock is for security concerns.

</details>

<details>
<summary><b>How to Issue New Credentials to an Employee</b> &nbsp;<sub>HR</sub></summary>


Get an employee back into HRISense when they cannot sign in and cannot use the self-service reset.


**Before you start**

- You are signed in as HR Personnel.
- The employee has a login account.


**Steps**

1. **Open Account Management.** Open the employee's 201 profile and select the **Account Management** tab.

   *Where:* Employee profile → Account Management<br>
   *You should see:* The account panel opens.

2. **Choose Reset & send new credentials.** Under **Reset & send new credentials**, select **Reset**, then **Reset & send** to confirm.

   HRISense never stores passwords in readable form, so an old password can never be looked up or re-sent. A reset always creates a brand-new temporary password.

   *Important:* The employee's current password stops working immediately and all their open sessions are signed out.

   *Where:* Account Management → Reset & send new credentials<br>
   *You should see:* A new temporary password is shown on screen once, together with a message saying whether the email reached the employee.

3. **Pass the password on if the email did not go.** If the message says the email was not delivered, copy the temporary password and give it to the employee directly.

   *Important:* Never send a password over an unsecured group chat, and never leave it written at a shared workstation.

   *Where:* Account Management → temporary password panel<br>
   *You should see:* The employee has a working temporary password.


**What happens next:** The employee signs in with the temporary password and is required to set their own password immediately.

**If something goes wrong**

- *The message says the email could not be delivered.* — Give the password to the employee directly. Ask your system administrator to check the email settings if this keeps happening.
- *The employee would rather reset it themselves.* — They can use "Forgot password?" on the sign-in page, as long as they can open the mailbox their account uses.

**Tips**

- The message is sent to the employee's personal email address, the same address they sign in with.

</details>

<details>
<summary><b>How to Upload a Document to a 201 File</b> &nbsp;<sub>HR</sub></summary>


Keep an employee's supporting documents in their 201 file rather than in a separate folder.


**Before you start**

- You are signed in as HR Personnel.
- The file is a PDF, JPG, PNG, WEBP, DOC or DOCX and is no larger than the size limit shown in the dialog.


**Steps**

1. **Open the Documents tab.** Open the employee's 201 profile and select the **Documents** tab, then select **Upload File**.

   *Where:* Employee profile → Documents → Upload File<br>
   *You should see:* The upload dialog opens.

2. **Choose the file and its category.** Select the file, then choose the **Category** that fits it — Resume, Employment Contract, Government ID, Medical Clearance, Certificate or Other. Add a note if it helps.

   The category is what the Documents tab groups by, so choosing it correctly makes the file easy to find later.

   *Where:* Upload dialog<br>
   *You should see:* The dialog shows the file name and size and your chosen category.

3. **Set who may see it, then upload.** Decide whether the document should be visible to the employee and to their supervisor, then select **Upload**.

   *Important:* Medical clearances and confidential documents should not be made visible to supervisors.

   *Where:* Upload dialog → Upload<br>
   *You should see:* The document appears in the Documents tab with its category, file type, size and upload date.


**What happens next:** The document counts towards the employee's profile completion, and the upload is recorded in the activity history.

**If something goes wrong**

- *It refuses the file type.* — Only PDF, JPG, PNG, WEBP, DOC and DOCX files are accepted. Programs and scripts are always rejected.
- *The file is too large.* — Scan at a lower resolution or save the PDF at a smaller size, then upload again.

**Tips**

- Give scanned files meaningful names before uploading — the original file name is what everyone sees in the list.

</details>

<details>
<summary><b>How to Preview and Download 201 Documents</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Read or save a document that is stored against an employee record.


**Before you start**

- You are signed in.
- The document is one you are allowed to see. Employees see documents marked visible to the employee; supervisors see documents marked visible to supervisors for their direct reports; HR Personnel see everything.


**Steps**

1. **Open the Documents tab.** Open the 201 profile and select the **Documents** tab.

   *Where:* Employee profile → Documents<br>
   *You should see:* Each document is shown as a card with its name, category, file type, size and upload date.

2. **Preview or download.** Select **Preview** to open a PDF or image in a new tab, or **Download** to save the file with its original name.

   Documents are never left open on the internet. HRISense checks who you are each time you open one, which is why they cannot be opened by copying a link.

   *Where:* Documents tab → Preview / Download<br>
   *You should see:* The document opens in a new tab, or your browser saves it.


**What happens next:** Nothing is changed on the record — previewing and downloading are read-only actions.

**If something goes wrong**

- *Nothing opens when I select Preview.* — Your browser may be blocking pop-ups. Allow pop-ups for HRISense, or use Download instead.
- *Preview is not offered for a document.* — Only PDFs and images can be previewed in the browser. Word documents must be downloaded.
- *A document I expected is not in the list.* — You only see documents you are allowed to see. Ask HR Personnel if you believe something is missing.

**Tips**

- Downloaded files keep their original name, so they are easy to recognise afterwards.

</details>

<details>
<summary><b>How to Edit, Replace or Remove a 201 Document</b> &nbsp;<sub>HR</sub></summary>


Keep the documents in a 201 file correct and current.


**Before you start**

- You are signed in as HR Personnel.


**Steps**

1. **Edit the details.** On the **Documents** tab, select **Edit** on the document card to change its category, note, or who may see it.

   *Where:* Documents tab → Edit<br>
   *You should see:* The card shows the new category and visibility tags.

2. **Replace the file.** Select **Replace** to upload a newer copy in place of the existing one, keeping the same category and notes.

   Use this for a renewed clearance or a re-signed contract, so the file history stays in one place.

   *Where:* Documents tab → Replace<br>
   *You should see:* The card shows the new file name, size and date.

3. **Remove a document.** Select **Delete** and confirm.

   *Important:* Only remove a document that should never have been filed here, for example one uploaded to the wrong employee. Superseded documents are better replaced than deleted, so the record keeps its history.

   *Where:* Documents tab → Delete<br>
   *You should see:* The document no longer appears in the Documents tab.


**What happens next:** Every change is recorded in the activity history with your name and the time.

**If something goes wrong**

- *I deleted the wrong document.* — Upload it again from your own copy. Contact your system administrator if you no longer have one.

**Tips**

- Replace keeps the document's place in the file; delete removes it entirely.

</details>

<details>
<summary><b>How to Archive and Restore an Employee Record</b> &nbsp;<sub>HR</sub></summary>


Take a separated employee out of day-to-day lists while keeping their complete history.


**Before you start**

- You are signed in as HR Personnel.


**Steps**

1. **Archive the record.** Open the employee's 201 profile and select **Archive**. Type the reason when asked, then confirm.

   *Important:* Archiving disables the login account and removes the employee from active directory lists. Nothing is deleted — all 201 records, documents and history are kept.

   *Where:* Employee profile → Archive<br>
   *You should see:* The profile shows an ARCHIVED banner and the employee no longer appears in the active directory.

2. **Find an archived employee.** In the menu on the left, open **Employees** and select **Archived Employees**.

   *Where:* Left menu → Employees → Archived Employees<br>
   *You should see:* The archived list opens.

3. **Restore on rehire.** Select **Restore** on the record. Choose whether to restore their login access at the same time.

   Restoring the record and restoring sign-in access are separate decisions, so you can bring a record back without re-enabling the account until you are ready.

   *Where:* Archived Employees → Restore<br>
   *You should see:* The employee is back in the active directory, with all previous documents and history intact.


**What happens next:** Archived records remain available for auditing. Restored employees appear in the directory and the org chart again.

**If something goes wrong**

- *A restored employee cannot sign in.* — Their account access was probably not restored at the same time. Open Account Management and activate the account, then issue new credentials if needed.
- *The Archive button is greyed out on my own record.* — You cannot archive your own record — it would switch off your own sign-in. Another HR administrator or Sister must do it.
- *I cannot find a former employee anywhere.* — Look under Archived Employees. Records are never deleted when somebody leaves.

**Tips**

- Always archive rather than delete — the record is needed for audits and for any future rehire.

</details>

<details>
<summary><b>How to Read the Organizational Chart</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


See how a unit is organised and who each person reports to.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open the org chart.** HR: in the menu, open **Employees** and select **Org Chart**. Everyone else: type **Org Chart** in the search box at the top of the screen and select it.

   What the chart shows depends on your access: HR sees everyone; a supervisor sees themselves and their direct reports; an employee sees themselves, the supervisors above them and anyone reporting to them.

   *Where:* Left menu → Employees → Org Chart<br>
   *You should see:* The chart opens showing the structure as a tree of cards.

2. **Choose a unit and move around.** Pick a unit to focus on, then expand or collapse a card to show or hide the staff who report to that person. Drag to move around and use the zoom controls to fit more on screen.

   *Where:* Org Chart → unit selector and node cards<br>
   *You should see:* The chart redraws showing the branch you opened.

3. **Read the status labels.** Each card shows the person's name, employee number and job role, plus a label such as **Assigned**, **Manual Override** or a note that no supervisor is confirmed yet.

   A card showing that no supervisor is confirmed usually means the job role hierarchy still needs to be set up, or the person is at the top of that branch.

   *Where:* Org Chart → node card labels<br>
   *You should see:* You can tell which reporting lines are confirmed and which still need attention.

4. **See additional oversight (optional).** Switch **Show Additional Oversight** to **ON**. Dashed teal lines then run from a person to the people they **also** oversee in other branches (solid grey lines are still the normal reporting lines), cards show **Additional Oversight: n** — open it to see the **Immediate supervisor**, **Also overseen by** and **Also oversees** — and a list groups every relationship by overseer. Switch it **OFF** to return to the normal chart.

   Additional oversight never moves anyone: each person stays in their own branch with their immediate supervisor unchanged, and it gives no extra access to leave, evaluations, attendance or anything else. HR Personnel manage it with **Manage Additional Oversight**, choosing the actual person and who they oversee — one employee, or everyone in a job role.

   *Tip:* On a phone the lines are hidden; read the cards and the Additional Oversight list instead.

   *Where:* Org Chart → Show Additional Oversight<br>
   *You should see:* You can see who also oversees whom, apart from the normal reporting lines.


**What happens next:** HR Personnel can correct any reporting line from the employee's Employment tab, and manage additional oversight with **Manage Additional Oversight** on the Org Chart or from the employee's profile.

**If something goes wrong**

- *Somebody is missing from the chart.* — They may be archived, or in a different unit from the one you are viewing. Check the unit selector first.
- *A branch shows a cycle warning.* — Two people have been set as each other's supervisor. Ask HR Personnel to correct one of the two records.

**Tips**

- Use the search box to jump straight to a person rather than hunting through branches.

</details>

<details>
<summary><b>How to Add an Additional Overseer (Sub-Supervisor)</b> &nbsp;<sub>HR</sub></summary>


Show that a person — for example a specific Sister — also oversees an employee who sits in another branch.


**Before you start**

- You are signed in as HR Personnel.
- You know the exact person who oversees, not just their job title.


**Steps**

1. **Open the Employment section.** Open the employee's profile in Employee Management and select **Employment**. Find **Additional Overseers (Sub-Supervisors)**.

   It shows the **Immediate supervisor (primary)**, any **Additional overseer**, and whom this employee also oversees.

   *Where:* Employee profile → Employment → Additional Overseers<br>
   *You should see:* You see the current relationships.

2. **Choose the overseer.** Select **Add additional overseer** and choose the actual person.

   *Where:* Additional Overseers → Add additional overseer<br>
   *You should see:* The person is selected.

3. **Decide about their team.** If this employee handles other staff, choose **No — only this employee**, or **Yes** and tick which of the employees they handle to include. Check the **Preview** tree.

   *Where:* Add additional overseer → include their team → Preview<br>
   *You should see:* The preview shows exactly who will be covered.

4. **Confirm.** Select **Confirm**. To remove a relationship later, use **Remove** beside it.

   *Where:* Add additional overseer → Confirm<br>
   *You should see:* The overseer appears on the profile and as a dashed line on the Org Chart when **Show Additional Oversight** is on.


**What happens next:** Nothing else changes: the employee keeps their immediate supervisor, branch, unit and job role.

**If something goes wrong**

- *Will the overseer now approve this employee's leave or evaluations?* — No. Additional oversight is shown on the profile and Org Chart only. Leave endorsement, evaluations, attendance and all other access still follow the immediate supervisor.
- *Someone is reported as already covered.* — They already have this relationship, or already report directly to the overseer, so nothing new is added for them.

**Tips**

- To cover everyone who holds a job role, now and later, use **Manage Additional Oversight** on the Org Chart instead.

</details>

<details>
<summary><b>What HR Personnel Can Change, and What Only Sister Can</b> &nbsp;<sub>HR</sub></summary>


Know which records you can change as HR Personnel, so a missing button is never a surprise.


**Before you start**

- You are signed in as HR Personnel.


**Steps**

1. **Know who you can change.** You can change your own records and the records of everyone below HR. Another HR person's or Sister's records are view-only for you; only Sister changes them. Sister can change anyone's.

   *You should see:* Another HR person's record shows a view-only note instead of edit buttons.

2. **Know what nobody does for themselves.** Nobody approves, reviews or deletes their own item: their own leave, attendance, leave balance, medical, psychological or compliance record, training result or award. Nobody changes their own date hired or leave eligibility either.

   *You should see:* Your own items show no approve or review buttons.

3. **Know what happens to your own items.** Your own leave is accepted as soon as you file it, if it starts today or later and you have enough credits. Your own medical or psychological record is accepted once its file is attached, and your own compliance record once it has its certificate or reference number.

   Sister is notified of each of these, so Sister oversees them without any step waiting for Sister.

   *You should see:* The item shows as accepted, and Sister receives a notification.


**What happens next:** HR Personnel and Sister are also left out of evaluation cycles, and the private notes on their psychological records are for Sister only.

**If something goes wrong**

- *I need to change another HR person's record.* — Ask Sister to make the change.
- *My own leave was refused when I filed it.* — Your own leave is accepted only if it starts today or later and enough credits of that type remain. Check your balance; Sister can adjust it.

</details>


---

## Recruitment and Hiring

From a job opening to a new employee, inside HRISense.

- **Job openings** move from *Draft* to *Open* (published on Careers), then *Closed*, *Filled* or *Archived*. Only the **HR Officer or Sister** publishes; HR staff save drafts.
- **Applicants** move through screening and interviews. HR reviews their documents, schedules interviews and records the results.
- **Applicant emails**: the "application received" email is automatic. HR sends status and interview emails on purpose, with a preview, and can retry a failed one.
- A **hired applicant** becomes an employee through onboarding, with their details carried over.

<table>
<tr>
<td width="33%" valign="top"><img src="docs/readme/hr-recruitment.webp" alt="Recruitment Overview"><br><sub>Recruitment Overview</sub></td>
<td width="33%" valign="top"><img src="docs/readme/hr-openings.webp" alt="Job Openings"><br><sub>Job Openings</sub></td>
<td width="33%" valign="top"><img src="docs/readme/hr-applicants.webp" alt="Applicants"><br><sub>Applicants</sub></td>
</tr>
</table>

#### Step by step (7 guides)

<details>
<summary><b>How to Create a Job Opening</b> &nbsp;<sub>HR</sub></summary>


Record a vacancy in HRISense so applications can be collected against it.


**Before you start**

- You are signed in as HR Personnel.
- The Unit and Job Role for the position already exist in HRISense.


**Steps**

1. **Start a new opening.** In the menu on the left, open **Recruitment** and select **Job Openings**, then select **New Opening**.

   *Where:* Left menu → Recruitment → Job Openings → New Opening<br>
   *You should see:* The Create Job Opening form opens.

2. **Choose the position.** Under **Position**, select the **Job Role / Position** from Hospicio's current job roles (grouped by unit). Its unit and department fill in, and the **Posting title** starts as the position's title — adjust it only if the posting needs more detail. If the position does not exist yet, select **New position**: give its title, unit, optional department, the position it reports to, and whether it is staff or supervisory. A title that matches an existing role is offered instead, so no duplicate is created. Then fill in **Vacancy** (employment type, vacancies, opening and closing dates).

   Using the real job role means a hired applicant can be converted straight into an onboarding draft with the right placement already filled in. The **Careers preview** on the right shows how the posting will look.

   *Where:* Create Job Opening → Position / Vacancy<br>
   *You should see:* The position, unit and vacancy details are complete.

3. **Add dates and the description.** Set the **Opening Date** and **Closing Date**, then write the **Description**, **Responsibilities** and **Qualifications**. List any documents applicants must attach.

   *Tip:* The closing date must be on or after the opening date. Clear qualifications reduce the number of unsuitable applications.

   *Where:* Create Job Opening → Description and qualifications<br>
   *You should see:* The posting content is complete.

4. **Save.** Select **Save as Draft** to keep it private for now, or **Save & Publish** to put it on the public Careers page straight away.

   *Where:* Create Job Opening → Save as Draft / Save & Publish<br>
   *You should see:* A confirmation appears and the job opening detail page opens with its status tag.


**What happens next:** A published opening appears on the public Careers page and can receive applications. A draft stays private until you publish it.

**If something goes wrong**

- *It says required fields are missing.* — The position, posting title, unit, description, responsibilities and qualifications must all be filled in.
- *The job role list is empty.* — Job roles belong to units. Choose the unit first.

**Tips**

- You can edit any of this later from the job opening detail page.

</details>

<details>
<summary><b>How to Publish, Close, Fill or Archive a Job Opening</b> &nbsp;<sub>HR</sub></summary>


Move a vacancy through its life: Draft → Open → Closed or Filled → Archived.


**Before you start**

- You are signed in as HR Personnel. Publishing is the HR Officer's or a Sister's decision; HRISense refuses it for other HR staff.
- The job opening exists.


**Steps**

1. **Open the job opening.** In the menu, open **Recruitment** → **Job Openings** and select the opening.

   *Where:* Recruitment → Job Openings → opening<br>
   *You should see:* The opening shows its status, details and timeline.

2. **Publish a draft.** On a **Draft**, select **Publish** and confirm.

   An open opening appears on the public Careers page only while today falls between its opening and closing dates.

   *Where:* Job opening → Publish<br>
   *You should see:* The status becomes Open.

3. **Close or mark it filled.** On an **Open** opening, select **Close** to stop new applications, or **Mark Filled** when the post has been filled.

   *Where:* Job opening → Close / Mark Filled<br>
   *You should see:* The opening leaves the Careers page. Applications already received are kept.

4. **Archive.** On a **Closed** or **Filled** opening, select **Archive** when it no longer needs to appear in active lists.

   *Where:* Job opening → Archive<br>
   *You should see:* The opening is hidden from normal lists; its history stays.


**What happens next:** Applicants already in progress are not affected — continue with them from **Applicants**.

**If something goes wrong**

- *The opening is Open but not on the Careers page.* — Check its opening and closing dates: it shows only while today is inside them.
- *Publishing is refused.* — Only the HR Officer or a Sister can publish. Ask one of them to publish the opening.

**Tips**

- Close rather than archive while you might still need the opening in your active lists.

</details>

<details>
<summary><b>How to Review Applicants and Change Their Status</b> &nbsp;<sub>HR</sub></summary>


Work through the applications for a vacancy and record where each candidate stands.


**Before you start**

- You are signed in as HR Personnel.
- The final hire or reject decision belongs to the HR Officer or a Sister.


**Steps**

1. **Find the application.** In the menu, open **Recruitment** → **Applicants**. Use the search and filters, then select **View** on the application.

   *Where:* Recruitment → Applicants → View<br>
   *You should see:* The application opens with Position Details, Personal Information, Internal Notes and Status History.

2. **Keep internal notes.** Add your observations under **Internal Notes**.

   Notes are private to HR. Applicants never see them.

   *Where:* Applicant → Internal Notes<br>
   *You should see:* The note is saved on the application.

3. **Change the status.** Select **Update Status**, choose the new status — **Under Review**, **For Interview**, **For Requirements**, **Hired**, **Rejected** or **Withdrawn** — add an internal reason if needed, and select **Confirm Status Change**.

   *Important:* Each status change sends the matching automatic email to the applicant (for example *Application under review* or *Application not selected*). **Hired** is final and cannot be undone.

   *Where:* Applicant → Update Status → Confirm Status Change<br>
   *You should see:* The status changes and appears in the Status History.

4. **Check the email.** Open **Email Communications** to see the email that went out and its result.

   *Where:* Applicant → Email Communications<br>
   *You should see:* The email is listed as Sent, Simulated (email sending is switched off) or Failed.


**What happens next:** A **Hired** applicant can be turned into an onboarding draft from **Hiring & Onboarding**.

**If something goes wrong**

- *I cannot find an applicant.* — Clear the search and filters, or search by the reference number the applicant quotes.
- *I marked someone Hired by mistake.* — Hired cannot be reverted. If an onboarding draft was created, delete that draft instead.

**Tips**

- The reference number is the quickest way to find an application an applicant asks about.

</details>

<details>
<summary><b>How to Review an Applicant's Documents</b> &nbsp;<sub>HR</sub></summary>


Read the documents an applicant attached to their application.


**Before you start**

- You are signed in as HR Personnel.
- The applicant attached at least one document.


**Steps**

1. **Open the Documents tab.** Open the application and select the **Documents** tab.

   *Where:* Applicant → Documents<br>
   *You should see:* The submitted files are listed.

2. **Preview or download.** Select **Preview** to read a file in HRISense, or **Download File Securely** to save a copy.

   *Important:* Applicant documents hold personal information. Opening one is recorded in the audit log — do not share them outside the hiring process.

   *Where:* Documents → Preview / Download File Securely<br>
   *You should see:* The document opens or downloads.


**What happens next:** If the applicant is hired, file the documents that belong in their 201 file during onboarding.

**If something goes wrong**

- *A required document is missing.* — Move the applicant to **For Requirements** (this sends the *Additional requirements* email), or write to them with **Compose Email**.

**Tips**

- Applicants never get an HRISense account, so anything else you need is requested by email.

</details>

<details>
<summary><b>How to Schedule and Update an Interview</b> &nbsp;<sub>HR</sub></summary>


Keep interview arrangements and results on the application itself.


**Before you start**

- You are signed in as HR Personnel.
- You know the date, time and interviewer.


**Steps**

1. **Schedule the interview.** On the application, select **Schedule Interview**. Enter the **Date**, **Time**, **Interview Type** (Initial, Technical, Panel, Final or Other), **Interviewer** and **Location or Meeting Link**, then save.

   HRISense sends the applicant an interview invitation email automatically.

   *Where:* Applicant → Interviews → Schedule Interview<br>
   *You should see:* The interview is listed as Scheduled.

2. **Reschedule or cancel.** Select **Edit** on the interview to change the date or time, or set its status to Cancelled.

   The applicant is emailed about the reschedule or cancellation automatically.

   *Where:* Interviews → Edit<br>
   *You should see:* The interview shows its new details or status.

3. **Record the outcome.** After the interview, select **Edit**, set the status to **Completed** or **No show**, and fill in the **Recommendation** and **Internal Notes**.

   *Where:* Interviews → Edit → Status / Recommendation<br>
   *You should see:* The result is kept on the application.


**What happens next:** When interviews are done, change the applicant's status — for example to For Requirements, Hired or Rejected.

**If something goes wrong**

- *The applicant did not come.* — Set the interview to **No show** and add a note. Keep the record — the history matters.

**Tips**

- Interviews also appear on HR's dashboard calendar.

</details>

<details>
<summary><b>Applicant Emails: Automatic Messages, Composing and Retrying</b> &nbsp;<sub>HR</sub></summary>


Keep applicants informed and keep a record of every email they were sent.


**Before you start**

- You are signed in as HR Personnel.
- The applicant gave a valid email address.


**Steps**

1. **Know what is sent automatically.** HRISense emails the applicant by itself when the application is received, when you change its status (Under Review, For Interview, For Requirements, Hired, Rejected, Withdrawn), and when an interview is scheduled, rescheduled or cancelled.

   *Note:* If email sending is switched off on this server, each email is recorded as **Simulated** and nothing is sent.

   *Where:* Applicant → Email Communications<br>
   *You should see:* You know which messages you do not need to write yourself.

2. **Write your own email.** Select **Compose Email**, write the message, select **Preview & Send**, check it, then **Confirm Send**.

   *Where:* Applicant → Compose Email → Preview & Send<br>
   *You should see:* The email is listed under **Email Communications** with its result.

3. **Retry a failed email.** In **Email Communications**, select **Retry** on an email marked **Failed** and confirm.

   *Where:* Email Communications → Retry<br>
   *You should see:* A new attempt is recorded with its result.


**What happens next:** Every email stays on the application as a record of what the applicant was told.

**If something goes wrong**

- *A notification says an applicant email could not be sent.* — Open that application's **Email Communications**, check the address, and select **Retry**.

**Tips**

- Only failed emails can be retried.

</details>

<details>
<summary><b>How to Turn a Hired Applicant into an Employee</b> &nbsp;<sub>HR</sub></summary>


Avoid retyping an applicant's details when they join the hospital.


**Before you start**

- You are signed in as HR Personnel.
- The applicant has been marked as hired.


**Steps**

1. **Mark the applicant as hired.** On the applicant page, set the stage to **Hired**.

   *Where:* Applicant page → status → Hired<br>
   *You should see:* The conversion action becomes available.

2. **Convert to an onboarding draft.** In **Hiring & Onboarding**, select **Convert to Onboarding**.

   The applicant's name, contact details and the position they applied for are copied into a new onboarding draft.

   *Where:* Applicant page → Convert to Onboarding<br>
   *You should see:* A confirmation appears with a link to open the new draft.

3. **Finish the onboarding.** Open the draft from **Employees** → **Draft Employees**, complete the remaining steps, and finalise.

   *Where:* Employees → Draft Employees → Resume<br>
   *You should see:* The employee is created, and the application is linked to the new employee record.


**What happens next:** The application and the employee record stay linked, so the hiring history remains traceable from the 201 file.

**If something goes wrong**

- *Convert to Onboarding is not offered.* — The applicant must be marked as hired first.
- *The draft is missing some details.* — Only what the applicant supplied can be carried across. Fill in the rest during onboarding.

**Tips**

- Check the personal email carried into the draft — that is where the welcome credentials will be sent.

</details>


---

## Time and Attendance

Attendance comes from Hospicio's **Mustard Seedtime** biometric timekeeping. Staff do not clock in inside
HRISense: HR uploads the device's **TIMESHEET REPORT** Excel export, and HRISense turns it into
attendance records.

- **Import** (HR, in Daily Monitoring): preview the file, review every flagged row, match codes to people, then apply. Nothing questionable is written silently.
- **Daily Monitoring**: a calendar of who was present, late, absent or on leave, filtered by unit, employee, schedule and status. A day with **no record is never treated as an absence**.
- **Attendance Tally**: a per-employee summary over any period, exported to Excel or PDF.
- **Work Schedule**: the shift catalog, each employee's weekly schedule, schedule coverage and history.
- **Holiday Calendar**: the organisation's non-working days, with Philippine holiday suggestions HR approves.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/hr-attendance-daily.webp" alt="Daily Monitoring with imported attendance"><br><sub>Daily Monitoring with imported attendance</sub></td>
<td width="50%" valign="top"><img src="docs/readme/hr-attendance-tally.webp" alt="Attendance Tally"><br><sub>Attendance Tally</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/readme/hr-schedule.webp" alt="Work Schedule Management"><br><sub>Work Schedule Management</sub></td>
<td width="50%" valign="top"><img src="docs/readme/hr-holiday-calendar.webp" alt="Holiday & Work Calendar"><br><sub>Holiday & Work Calendar</sub></td>
</tr>
</table>

#### Step by step (9 guides)

<details>
<summary><b>How to Monitor Daily Attendance</b> &nbsp;<sub>HR · Supervisor</sub></summary>


Check the attendance recorded for a chosen day.


**Before you start**

- You are signed in as HR Personnel or as a Head, Supervisor or Coordinator.
- Attendance for the period has been imported from the biometric export.


**Steps**

1. **Open Daily Monitoring.** In the menu, open **Attendance** and select **Daily Monitoring**.

   HR sees the **Calendar** and **Import** tabs for the whole hospital. Supervisors see **My Attendance** and **Team Attendance** (their direct reports only).

   *Where:* Left menu → Attendance → Daily Monitoring<br>
   *You should see:* A month calendar opens with summary cards for today.

2. **Narrow it down (HR).** Use the filters — unit, department, employee, work schedule, imported or not, and status. **Clear** resets them.

   *Where:* Daily Monitoring → filters<br>
   *You should see:* The calendar counts only the people you chose.

3. **Open a day.** Select a date. A side panel lists each person with their status, their schedule that day, time in and time out, every recorded punch pair, the device's worked / overtime / undertime hours, and any review flags.

   *Where:* Calendar → date<br>
   *You should see:* You see exactly what was recorded for that day.

4. **Read the statuses carefully.** Statuses are Present, Late, Absent, Half Day, On Leave, Holiday, Rest Day, Suspended, and **No imported record**.

   *Important:* **No imported record** means no attendance data was received for that person and day. It is never treated as an absence.

   *Where:* Day panel → status<br>
   *You should see:* You know what HRISense actually holds for that day.


**What happens next:** For totals over a period, use **Attendance Tally**.

**If something goes wrong**

- *Everyone shows "No imported record" for a date.* — No attendance has been imported for that date yet. It is a data question, not an attendance problem.
- *A punch pair says "not closed".* — The device recorded a clock-in without a matching clock-out. HR reviews it when importing.

**Tips**

- A rest day comes from the weekly schedule; leave is a filed request; a holiday comes from the Holiday Calendar. They are recorded separately.

</details>

<details>
<summary><b>How to Read the Attendance Tally</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Get attendance totals for a period instead of looking one day at a time.


**Before you start**

- You are signed in. HR sees everyone; a supervisor sees their team; an employee sees themselves.
- Attendance for the period has been imported.


**Steps**

1. **Open the tally and choose a period.** In the menu, open **Attendance** and select **Attendance Tally**. Choose **Today**, **This Week**, **This Month**, **Previous Month** or a custom range (up to 6 months).

   *Where:* Left menu → Attendance → Attendance Tally<br>
   *You should see:* The table shows totals for that period.

2. **Read the counts.** Each row counts the days recorded as Present, Late, Absent, Half Day and On Leave, the days with an imported record, and the days with no record.

   *Note:* Days with no record are days where nothing was received. They are not absences.

   *Where:* Attendance Tally → table<br>
   *You should see:* You can compare people over the same period.


**What happens next:** Use **Export** to save the tally as Excel, PDF or CSV.

**If something goes wrong**

- *The no-record count is high for everyone.* — Part of the period has not been imported yet. Check the period covered before using the figures.

**Tips**

- HRISense records attendance only. It does not calculate pay.

</details>

<details>
<summary><b>How to Export an Attendance Tally</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Take attendance totals out of HRISense for a meeting or a file copy.


**Before you start**

- You are signed in. The export holds what your tally shows: everyone for HR, your team for a supervisor, yourself for an employee.
- The tally already shows the period (and, for HR, the filters) you want.


**Steps**

1. **Set the period and filters first.** Choose the period — and, for HR, any unit or department filter — before exporting.

   The export contains exactly what the table shows, so getting the filters right first saves repeating the export.

   *Where:* Attendance Tally → period and filters<br>
   *You should see:* The table shows the rows you want to export.

2. **Export.** Select **Export** and choose Excel, PDF or CSV.

   *Important:* The exported file contains employee information. Store it securely and do not email it outside the hospital.

   *Where:* Attendance Tally → Export<br>
   *You should see:* Your browser saves the file.


**What happens next:** The file is a snapshot. Export again after any correction to attendance data.

**If something goes wrong**

- *Nothing downloads.* — Your browser may be blocking the download. Allow downloads for HRISense and try again.

**Tips**

- CSV is the easiest format to open in a spreadsheet for further sorting.

</details>

<details>
<summary><b>How to Check Your Own Attendance</b> &nbsp;<sub>Supervisor · Employee</sub></summary>


Check the attendance HRISense holds for you.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open your attendance.** In the menu, open **Attendance** and select **Daily Monitoring**. Employees see their own **My Attendance** page; supervisors use the **My Attendance** tab. You can also open **My Profile** → **Attendance**.

   *Where:* Attendance → Daily Monitoring / My Profile → Attendance<br>
   *You should see:* A calendar of your recorded days opens.

2. **Read a day.** Select a date to see your status, schedule, time in and time out, and recorded punches.

   *Note:* **No imported record** means nothing was received for that date. It is not a mark against you.

   *Where:* Calendar → date<br>
   *You should see:* You see what was recorded for that day.


**What happens next:** If something looks wrong, tell your supervisor or HR with the date. Attendance comes from the biometric device and is checked by HR.

**If something goes wrong**

- *A day I worked shows no record.* — Tell your supervisor or HR the date so they can check whether the device export for that day was imported.

**Tips**

- **My Profile** → **Schedule** shows which days you are expected to work.

</details>

<details>
<summary><b>How to Manage the Shift Catalog</b> &nbsp;<sub>HR</sub></summary>


Keep one shared list of shifts, so every weekly schedule uses the same definitions.


**Before you start**

- You are signed in as HR Personnel.


**Steps**

1. **Open the Shift Catalog.** In the menu on the left, open **Attendance** and select **Work Schedule**, then open the **Shift Catalog** tab.

   *Where:* Attendance → Work Schedule → Shift Catalog<br>
   *You should see:* Every shift is listed with its category and its hours in 12-hour format.

2. **Create a shift.** Select **Create Shift**. Enter the **Shift Name**, choose the **Category** (Office or Shift), and set the **Start Time** and **End Time**. Add a description if it helps.

   *Tip:* Name shifts the way staff describe them, for example "Morning Shift 8-5", so they are easy to pick correctly.

   *Where:* Shift Catalog → Create Shift<br>
   *You should see:* The dialog holds your new shift details.

3. **Save, edit or deactivate.** Save the shift. Use the edit action to change an existing one, or deactivate a shift that is no longer used.

   *Important:* Deactivating a shift stops it appearing in new schedules. Schedules already using it are not changed.

   *Where:* Shift Catalog → Save / Edit / Deactivate<br>
   *You should see:* The catalog shows your change, and the shift becomes available when setting weekly schedules.


**What happens next:** The shift can now be chosen when configuring an employee's weekly schedule.

**If something goes wrong**

- *I cannot see the Shift Catalog tab.* — It is available to HR Personnel only.
- *A shift crosses midnight.* — Set the end time earlier than the start time. HRISense shows it as ending the next day.

**Tips**

- Deactivate rather than delete, so historical schedules still make sense.

</details>

<details>
<summary><b>How to Set an Employee's Weekly Schedule</b> &nbsp;<sub>HR · Supervisor</sub></summary>


Record which days an employee works, which shift they work, and which days are their rest days.


**Before you start**

- You are signed in as HR Personnel or a Supervisor.
- The shifts you need already exist in the Shift Catalog.


**Steps**

1. **Open the schedule editor.** Open the employee's profile (HR: Employee Management; supervisors: **My Team**), select the **Schedule** tab, and select **Set Weekly Schedule** or **Edit Schedule**.

   Supervisors can set schedules for their direct reports only — not their own, which HR sets.

   *Note:* HR Personnel set their own schedule and the schedules of staff below HR. Another HR person's or Sister's schedule only Sister changes.

   *Where:* Employee profile → Schedule → Configure Weekly Schedule<br>
   *You should see:* The **Configure Weekly Schedule** window opens, showing the employee's name and the date the schedule will start.

2. **1. Schedule Start Date.** Set the date this schedule begins.

   The schedule applies from this date onwards. The previous schedule stays in the history, so past weeks are still shown as they actually were.

   *Where:* Configure Weekly Schedule → 1. Schedule Start Date<br>
   *You should see:* The header shows the start date you chose.

3. **2. Regular Shift.** Choose the shift the employee normally works. Each option shows the shift name and its hours. If the employee works more than one shift in a day, use **Add Another Shift**.

   The regular shift is applied to every day that is not a rest day and has not been given its own shift.

   *Where:* Configure Weekly Schedule → 2. Regular Shift<br>
   *You should see:* The chosen shift and its hours are shown underneath the selector.

4. **3. Rest Day(s).** Select each day that is a rest day. Selected days are marked "Rest day"; the others read "Working". You may select more than one, or none.

   *Note:* A rest day is part of the schedule. It is not leave, and it does not use any leave credit.

   *Where:* Configure Weekly Schedule → 3. Rest Day(s)<br>
   *You should see:* The weekly preview updates as you select days.

5. **4. Weekly Preview, then save.** Check the seven-day preview. Each day reads Working with its shift, Rest Day, or Needs Setup. Use **Customise** on any day that should differ. If anything is still unresolved, the window lists it before you can save. When it is right, select **Save Weekly Schedule**.

   *Important:* If the save button is unavailable, read the note underneath it — it names exactly what still needs attention.

   *Where:* Configure Weekly Schedule → Save Weekly Schedule<br>
   *You should see:* A confirmation appears and the Schedule tab shows the new week, with the change added to the schedule history.


**What happens next:** The schedule is used by attendance monitoring from the start date. The previous schedule remains in the history for earlier dates.

**If something goes wrong**

- *The save button is greyed out.* — Look at the note beneath it and the list above. Usually one or more working days still need a shift chosen.
- *A day shows "Needs Setup".* — That day is neither a rest day nor assigned a shift. Use Customise to give it a shift, or mark it as a rest day.
- *It says two shifts overlap.* — Two shifts on the same day cover the same hours. Choose shifts that do not overlap.
- *There are no shifts to choose.* — Add the shift to the Shift Catalog first — that is HR Personnel only.

**Tips**

- Use the start date to plan ahead: set a future date and the new pattern takes effect on that day by itself.
- The History tab on Work Schedule shows who changed a schedule and when.

</details>

<details>
<summary><b>How to Use the Holiday Calendar</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Know which dates are holidays, special non-working days, organisation non-working days or suspensions.


**Before you start**

- You are signed in. The calendar is kept up to date by HR.


**Steps**

1. **Open the calendar.** In the menu, open **Attendance** and select **Holiday Calendar**.

   *Where:* Left menu → Attendance → Holiday Calendar<br>
   *You should see:* The entries for the year are listed.

2. **Read an entry.** Each entry shows its date, name, type, status and **Who Works** — the units HR marked as working that day. Every other unit observes it.

   *Where:* Holiday Calendar → list<br>
   *You should see:* You know whether your unit works on that day.


**What happens next:** For staff in a working unit, their normal schedule stands that day and they are not counted as on holiday.

**If something goes wrong**

- *A holiday is missing.* — Ask HR — only HR can change the calendar.

**Tips**

- A holiday is not a rest day or leave — the three are recorded separately.

</details>

<details>
<summary><b>How Attendance Is Imported (Mustard Seedtime Export)</b> &nbsp;<sub>HR · Supervisor</sub></summary>


Explain where attendance records come from, how HR imports them, and why some dates show no data.


**Before you start**

- You are signed in as HR Personnel or a Supervisor. Only HR Personnel can import.


**Steps**

1. **Understand the chain.** Staff record their time on the biometric device. HR exports the Mustard Seedtime Timesheet Report (an Excel .xls file) and imports it into HRISense. HRISense is not connected to the device directly.

   *Note:* Each person in the export is matched by their timekeeping code, never by name.

   *You should see:* You know which step produces the data HRISense shows.

2. **Upload the export (HR).** Open **Daily Monitoring**, select the **Import** tab, then select **Upload export** and choose the file.

   Uploading changes nothing on its own. HRISense reads the file and compares every employee-day with what it already holds.

   *Note:* Until it is applied, only you or Sister can cancel your upload. Another HR person cannot.

   *Where:* Attendance → Daily Monitoring → Import → Upload export<br>
   *You should see:* The import appears in Import history with a review list of every row.

3. **Review what was held back (HR).** Select **Apply import** (or the "need a decision" line): if anything is waiting, the **Review before applying** window lists only those days, grouped by reason — a clock-in that was never closed, work on a holiday or a day off, a record that differs from the one on file. For each day, or a whole group at once, choose **Import** / **Use file** to take the file's version, **Skip** / **Keep record** to leave it out, or **Fix** to correct the clock-in and clock-out pairs and the status yourself, with a reason. A fixed day is imported as an HR correction.

   *Important:* A record HR corrected — by hand or with Fix before import — is never overwritten by a later import unless you deliberately choose Use file. The device's original punches stay on file beside your fix.

   *Note:* A held day of an HR person or Sister can only be taken as uploaded. Only Sister skips, keeps or corrects another HR person's day, and nobody decides their own.

   *Where:* Import → review list<br>
   *You should see:* Every row that could write has a decision.

4. **Apply the import (HR).** Select **Apply import** — in the review window once nothing is left, or on the page. Only the days you accepted or fixed are written.

   *Where:* Import → Apply import<br>
   *You should see:* Attendance for the imported period appears in Daily Monitoring and the Attendance Tally.


**What happens next:** Days the export does not cover — or days with no punches — stay without a record. "No imported record" means no data was received for that day. It is never an absence.

**If something goes wrong**

- *A whole period shows no attendance.* — The export for that period has not been imported yet. Supervisors: raise it with HR. It is not a fault in the monitoring screens.
- *Apply import is refused.* — Some days still need a decision. Select Apply import to open the Review before applying window, and choose Import, Skip or Fix for each day (or for a whole group).
- *A code in the file matches nobody.* — HR maps the code to the right employee (the screen suggests the closest name), or the row is skipped.

**Tips**

- HRISense records attendance hours only. Pay is calculated outside HRISense.

</details>

<details>
<summary><b>How to Maintain the Holiday Calendar (HR)</b> &nbsp;<sub>HR</sub></summary>


Keep the organisation's holidays and non-working days correct, so attendance, schedules and imports treat them properly.


**Before you start**

- You are signed in as HR Personnel.


**Steps**

1. **Fetch and approve public holidays.** On **Holiday Calendar**, fetch the suggestions for the year. The year's Philippine holidays are added as **Pending**; **Approve** each one that applies, or **Ignore** it.

   *Where:* Holiday Calendar → fetch suggestions → Approve / Ignore<br>
   *You should see:* Approved holidays are in force.

2. **Add your own entries.** Add a holiday, special non-working day, organisation non-working day or suspension that the list does not have. Edit it later if it changes.

   *Where:* Holiday Calendar → add entry<br>
   *You should see:* Your entry is created already approved.

3. **Mark the units that work.** Open **Working units** on an entry and tick the units expected to work that day (for example Pastoral Care / Homelife Services).

   For staff in those units the entry does not apply: their normal schedule stands and they are not counted as on holiday.

   *Where:* Holiday Calendar → Working units<br>
   *You should see:* **Who Works** shows those units; all others observe the day.

4. **Retire an entry.** Deactivate an entry that no longer applies and confirm.

   *Where:* Holiday Calendar → deactivate<br>
   *You should see:* It stops applying to attendance; the record is kept for history.


**What happens next:** Approved entries appear on Daily Monitoring, schedule coverage, the dashboard calendar and in import checks. Every change is kept in the schedule history.

**If something goes wrong**

- *It says an entry with this date and name already exists.* — Edit the existing entry instead of adding it again.

**Tips**

- Nothing is pre-set: every unit observes an entry until you mark it as working.

</details>


---

## Leave Management

Leave follows Hospicio's paper *Leave Application Form*: the employee files, their head recommends, and
HR decides.

1. The employee files a request; HRISense shows their balances first.
2. Their **supervisor endorses** it, **proposes a change** or **declines** it. Top-level roles go straight to HR.
3. **HR approves, revises or declines** it, and can file leave on someone's behalf.

HR sets each employee's yearly **leave entitlements**. The **Leave Calendar** shows your own leave, and HR
sees the whole organisation.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/hr-leave-requests.webp" alt="All leave requests (HR)"><br><sub>All leave requests (HR)</sub></td>
<td width="50%" valign="top"><img src="docs/readme/sup-leave-requests.webp" alt="Team leave requests (supervisor)"><br><sub>Team leave requests (supervisor)</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/readme/emp-leave-new.webp" alt="Filing a leave request"><br><sub>Filing a leave request</sub></td>
<td width="50%" valign="top"><img src="docs/readme/hr-leave-calendar.webp" alt="Organization Leave Calendar"><br><sub>Organization Leave Calendar</sub></td>
</tr>
</table>

#### Step by step (8 guides)

<details>
<summary><b>How to File a Leave Request</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Submit a leave request so it can be endorsed and decided.


**Before you start**

- You are signed in to HRISense.
- You know the type of leave and the dates.


**Steps**

1. **Open the request form.** In the menu on the left, open **Leave Management** and select **New Request**.

   *Where:* Left menu → Leave Management → New Request<br>
   *You should see:* The leave request form opens.

2. **Check your employee information.** The **Employee Information** block shows your name, position, date employed and unit / department from your record — you do not type them. HR Personnel can file on behalf of another employee, or for several employees at once, under **Request For**.

   If something in your employee information is wrong, ask HR to correct your record.

   *Where:* New Request → Request For<br>
   *You should see:* Your details are shown at the top of the form.

3. **Choose the type, dates and details.** Choose the **Leave Type** — grouped as on Hospicio's paper form (VL, SL/EL, BL, Paternity / Maternity, Leave Without Pay, Others / Offset / Solo Parent). Set the **Start Date** and **End Date**; the **Total Number of Leave Applied** is worked out for you. Write the **Reason**, and add your **Address During Leave** and **Contact Number** (your mobile is filled in; change it if you will use another).

   *Tip:* Check the **Leave Record** — Total Available, Less: This Leave, Balance After Leave — before you submit. You can still file for more than you have; your head and HR decide, and may approve fewer days.

   *Where:* New Request → Leave Type, Start Date, End Date, Reason<br>
   *You should see:* The form shows the type, dates, total days, reason and your leave record.

4. **Submit.** Submit the request.

   *Note:* HR Personnel and Sister: your own leave is accepted as soon as you file it, if it starts today or later and you have enough leave credits of that type. The days are charged at once, Sister is notified, and you can cancel it until it starts.

   *Where:* New Request → submit<br>
   *You should see:* A confirmation appears and the request is listed under Leave Requests as **Waiting for head** (or **Waiting for HR** if you have no assigned head).


**What happens next:** Your head / supervisor reviews it first — they may endorse it, propose a change (other dates or fewer days), or decline it. HR Personnel then make the final decision and may approve it as requested, approve the proposed change, or approve other dates. Open the request to see its stage, what was proposed, and — if it changed — your original request beside the final approved leave. You are notified at each step.

**If something goes wrong**

- *The dates are refused.* — Check that the end date is not before the start date, and that the dates are not already covered by another request.
- *My request still says Waiting for head after several days.* — Your head has not acted on it yet. Follow it up with them. You can also cancel it from the request while it is still waiting.
- *I need leave for a day that is already my rest day.* — A rest day is already a non-working day, so no leave is needed for it. Ask HR if you are unsure how your week is set up.

**Tips**

- File as early as you can — units need time to arrange cover.
- Leave is not the same as a rest day. Rest days come from your weekly schedule.

</details>

<details>
<summary><b>How to Check Your Leave Requests</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Follow a leave request from filing to decision.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open Leave Requests.** In the menu on the left, open **Leave Management** and select **Leave Requests**.

   *Where:* Left menu → Leave Management → Leave Requests<br>
   *You should see:* Your requests are listed with their type, dates and status.

2. **Read the stage.** Each request shows its stage in plain words: **Waiting for head** (or **Waiting for HR** if you have no head), **Endorsed — with HR**, **Change proposed — with HR**, **Approved**, **Approved with changes**, **Declined** or **Cancelled**. Select **View** to open the full request.

   The request shows a stage tracker, your leave record for that type, any change your head proposed, the reason if it was declined, and its history.

   *Where:* Leave Requests → My Requests → View<br>
   *You should see:* You can see exactly where the request is and who has acted on it.


**What happens next:** You are notified when the status changes. Approved leave appears on the leave calendar.

**If something goes wrong**

- *My request was declined and I do not know why.* — Open the request — the reason is shown with the decision.
- *I cannot see a request I filed.* — Check any status filter on the page, then look again. Cancelled requests may be hidden by the default view.

**Tips**

- The bell icon at the top right also tells you when a decision has been made.

</details>

<details>
<summary><b>How to Cancel a Leave Request</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Withdraw a leave request so it is no longer waiting for a decision.


**Before you start**

- You are signed in.
- The request has not already been decided in a way that prevents cancelling.


**Steps**

1. **Open the request.** Go to **Leave Management** → **Leave Requests** and select the request.

   *Where:* Leave Requests → request<br>
   *You should see:* The request details open.

2. **Cancel it.** Select **Cancel request** and confirm. This is possible only while the request is still waiting for a decision.

   Cancelling releases any days that were being held against your balance while the request was awaiting a decision.

   *Where:* Request → cancel<br>
   *You should see:* The request shows as **Cancelled** and is no longer waiting on anyone.


**What happens next:** The request stays in your list as cancelled, so the history is preserved.

**If something goes wrong**

- *There is no cancel action.* — The request may already be decided. Speak to HR Personnel if approved leave needs to be undone.

**Tips**

- Cancel as soon as you know, so your supervisor is not reviewing something that is no longer needed.

</details>

<details>
<summary><b>How to Read Your Leave Balances</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


See how much leave of each type is recorded for you.


**Before you start**

- You are signed in.


**Steps**

1. **Open your leave balances.** Open **My Profile** and select **Leave**. Your dashboard's **Your Leave Balances** panel shows the same available figures.

   *Where:* My Profile → Leave<br>
   *You should see:* A table shows each leave type recorded for you, by year.

2. **Read the columns.** The columns are **Year**, **Leave type**, **Total**, **Source**, **Used**, **Pending**, **Forfeited** and **Available**. Above them, **Entitlement by completed years of service** shows your start date, your completed years and what each leave type gives you.

   Pending is days held for requests that have been filed but not yet decided. Available is what is left once used, pending and forfeited days are taken off the total. Source says whether the total follows your completed years (Automatic) or was entered by HR.

   *Note:* Vacation: 0 days before your first completed year, 10 days from 1 completed year, 15 from 3. Sick: 7 and Bereavement: 5 from 1 completed year. Paternity and Solo Parent: 7 from 1 completed year, only if HR has marked you eligible. A year is completed on the anniversary of your start date.

   *Where:* Leave Balances table<br>
   *You should see:* You can see what is available for each leave type.


**What happens next:** Filing a request moves days into Pending; a decision then moves them to Used or releases them.

**If something goes wrong**

- *No balances are listed.* — Automatic balances start after your first completed year of service. For other leave types, HR records the balance — contact HR Personnel.
- *A figure does not match my own record.* — Raise it with HR Personnel — balances are maintained by HR.

**Tips**

- Check your balance before filing, so you are not surprised by the decision.

</details>

<details>
<summary><b>How to Set an Employee's Leave Balances</b> &nbsp;<sub>HR</sub></summary>


Check the automatic entitlement, and record or correct the leave credits that are entered by HR.


**Before you start**

- You are signed in as HR Personnel.
- Vacation, Sick, Bereavement, Paternity and Solo Parent leave are calculated from completed years of service; you only enter other leave types or deliberate exceptions.


**Steps**

1. **Open the employee's balances.** Open the employee's 201 profile and select the **Leave Balances** tab.

   *Where:* Employee profile → Leave Balances<br>
   *You should see:* The balances already recorded are listed by year and leave type.

2. **Add or change a balance.** Choose the **Year** and the **Leave type**, then enter the total and, if applicable, any forfeited days.

   *Important:* A total you enter is marked as entered by HR and the automatic entitlement will not change it. To go back to the policy figure, use **Use policy** in the entitlement table. Used and pending days are maintained by HRISense from actual requests.

   *Note:* Nobody changes their own leave balance, and only Sister changes the balance of another HR person or Sister. Your own balance follows the automatic yearly entitlement.

   *Where:* Leave Balances → add / edit<br>
   *You should see:* The form holds the figures you entered.

3. **Save.** Save the balance.

   *Where:* Leave Balances → save<br>
   *You should see:* The table shows the new figures, and the employee sees them on their own profile.


**What happens next:** The employee's requests are measured against the recorded balance, and the remaining figure updates as requests are decided.

**If something goes wrong**

- *The remaining figure is not what I expected.* — Remaining is the total less used, pending and forfeited days. Check whether the employee has requests awaiting a decision.
- *An employee has no balances at all.* — Automatic balances are created once the employee has a completed year of service (Paternity and Solo Parent only if marked eligible). Use **Update leave entitlements** on the Leave page to apply them to everyone now. Other leave types are added by HR.
- *The policy figure and the balance differ.* — The balance was entered by HR, so it is kept. Select **Use policy** in the entitlement table if it should follow the completed-years entitlement instead.

**Tips**

- Record balances per year, so the previous year's figures stay intact.

</details>

<details>
<summary><b>How to Endorse, Propose a Change to, or Decline a Team Member's Leave</b> &nbsp;<sub>Supervisor</sub></summary>


Give your view on a team member's leave request before HR makes the final decision.


**Before you start**

- You are signed in as a Supervisor.
- The employee is recorded as reporting to you.


**Steps**

1. **Open Leave Requests.** In the menu on the left, open **Leave Management** and select **Leave Requests**.

   *Where:* Left menu → Leave Management → Leave Requests<br>
   *You should see:* Requests from your team are listed, with **Pending** ones waiting on you.

2. **Review the request.** Select **View** on a request. One screen shows the employee (position, unit, date employed, years of service), the leave type, dates, total days, reason, address and contact during leave, and the **Leave Record** — total available, less this leave, balance after.

   *Where:* Leave Requests → request<br>
   *You should see:* The full request opens in a panel.

3. **Endorse, propose a change, or decline.** Select **Endorse to HR** to recommend it as filed (a note to HR is optional). If other dates or fewer days would work better, select **Propose a change**, set the **From** and **To**, give the reason, and select **Endorse with this change**. Select **Decline** only if it cannot be supported, and give the reason.

   Neither endorsing nor proposing approves the leave — HR decides. A proposal does not change the employee's request: HR sees both and chooses. The employee is told what you proposed.

   *Important:* Declining ends the request, so the reason you give is what the employee will read. Most disagreements are better handled with **Propose a change**.

   *Where:* Request panel → Endorse to HR / Propose a change / Decline<br>
   *You should see:* The status becomes **Endorsed — with HR** or **Change proposed — with HR**, or **Declined** with your reason.


**What happens next:** Endorsed requests go to HR Personnel. The employee is notified of each change.

**If something goes wrong**

- *A team member says they filed leave but I cannot see it.* — You only see requests from staff recorded as reporting to you. Ask HR Personnel to check the supervisor assignment on their record.
- *I endorsed by mistake.* — Contact HR Personnel before they decide — they can still reject the request.

**Tips**

- Endorse promptly. A request left pending is waiting on you, not on HR.

</details>

<details>
<summary><b>How to Approve, Revise or Decline a Leave Request</b> &nbsp;<sub>HR</sub></summary>


Decide leave requests, so employees and units know where they stand.


**Before you start**

- You are signed in as HR Personnel.


**Steps**

1. **Open Leave Requests.** In the menu on the left, open **Leave Management** and select **Leave Requests**. Look for requests marked **Endorsed — with HR** or **Change proposed — with HR**.

   You can also decide a request that is still Pending, but usually the supervisor endorses it first.

   *Where:* Left menu → Leave Management → Leave Requests<br>
   *You should see:* Requests are listed with their status.

2. **Review it.** Select **View**. One screen shows the employee and their years of service, the request, the head's note and any **change proposed** by the head, the **Leave Record** (including the balance if the proposal is approved), and the history.

   *Where:* Leave Requests → request<br>
   *You should see:* The full request opens.

3. **Decide.** Select **Approve** (or **Approve as requested**) to grant what was filed; **Approve proposed change** to grant the head's dates; or **Approve other dates** to set your own From / To with a reason. Select **Decline** and give the reason if it cannot be granted.

   When the approved leave differs, the employee's original request is kept and shown beside the final approved leave, with the reason. The balance is charged the final days, never the original ones.

   *Important:* The decision is final in HRISense and the employee is notified.

   *Note:* You never decide your own leave or that of another HR person or Sister: leave filed by HR Personnel and Sister is accepted automatically, so it does not wait for a decision.

   *Where:* Request panel → Approve / Approve proposed change / Approve other dates / Decline<br>
   *You should see:* The request shows as **Approved**, **Approved with changes** or **Declined**, and the employee's balance is updated.


**What happens next:** Approved leave appears on the leave calendar and in the leave report. The employee is notified either way.

**If something goes wrong**

- *A request has no Approve or Decline buttons.* — It is your own leave, or the leave of another HR person or Sister. Those are accepted automatically when filed; only Sister changes another HR person's leave.
- *The employee has no balance for that leave type.* — Record the balance on their Leave Balances tab first, then decide the request.
- *I approved the wrong request.* — Speak to the employee and their supervisor. Corrections should be recorded openly rather than quietly reversed.

**Tips**

- Check the leave calendar before approving, so a unit is not left short.

</details>

<details>
<summary><b>How to Use the Leave Calendar</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


See leave laid out across the month rather than as a list.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open the calendar.** In the menu on the left, open **Leave Management** and select **Leave Calendar**.

   What you see depends on your role: HR Personnel see the whole hospital, supervisors see their team, and employees see their own leave.

   *Where:* Left menu → Leave Management → Leave Calendar<br>
   *You should see:* The month opens with leave marked on the relevant dates.

2. **Read a date.** Select a date to see who is on leave that day and what type it is.

   *Where:* Leave Calendar → date<br>
   *You should see:* The people on leave that day are listed.


**What happens next:** You can move straight to filing a request for dates you have identified as free.

**If something goes wrong**

- *Approved leave is not shown.* — Check you are looking at the right month, and that any filters are cleared.

**Tips**

- Rest days are not shown here — they belong to the weekly schedule, not to leave.

</details>


---

## Performance Evaluations

Structured reviews built on Hospicio's **official evaluation forms**.

- **Templates**: the evaluation forms with their review areas, statements and rating method.
- **Cycles**: HR runs each cycle as one of two types. In a **Standard Evaluation** the head rates alone. In a **Weighted Multi-Rater Evaluation** the employee (20%), a peer (20%) and the head (60%) all rate.
- The head discusses the result with the employee, and **HR reviews and finalises** it. Averages and the overall result are calculated automatically.
- Employees see their own evaluation once it is finalised and made visible.

<p align="center"><img src="docs/readme/hr-evaluations.webp" alt="Performance Evaluations: Hospicio's official forms" width="100%"><br><sub>Performance Evaluations: Hospicio's official forms</sub></p>

#### Step by step (5 guides)

<details>
<summary><b>How to Create an Evaluation Form Template</b> &nbsp;<sub>HR</sub></summary>


Set up the form that evaluators fill in, so every evaluation asks the same questions.


**Before you start**

- You are signed in as HR Personnel.
- The criteria and their weighting have been agreed.


**Steps**

1. **Open the templates list.** In the menu on the left, select **Evaluations**, then open the **Evaluation Templates** tab.

   Hospicio de San Jose’s official forms — Eval Form 1 to 4 and the Simplified Evaluation for Coordinators, Supervisors, and Heads — are listed first and marked **Official · Hospicio de San Jose**. They can be viewed and used, never edited: select **View**, then **Duplicate as Custom** to make your own version. Your own templates are marked **Custom**.

   *Where:* Left menu → Evaluations → Evaluation Templates<br>
   *You should see:* Existing templates are listed with their rating method, number of review areas or criteria, and status.

2. **Create the template.** Select **New Template**. Give it a name and choose the rating method — each card shows the exact answers evaluators will choose from, and the **Rating Scale** below it lists them. Add flat **Criteria**, or **Review areas with statements** like the Hospicio forms. With **Weighted Scoring** on, press **Auto-Distribute to 100%** to share the weights equally, then adjust any of them; the total must read **100% / 100% · Ready** before you can save. Optionally tick **Used for job roles** so employees in those roles are always evaluated with this template.

   *Tip:* Write criteria in plain language — the people filling in the form are not always HR staff. Auto-Distribute is an HRISense convenience: Hospicio’s paper forms print no weights.

   *Where:* Templates → Create Template<br>
   *You should see:* The template form holds all your criteria.

3. **Save and manage.** Save the template. Use the edit action to change one, or deactivate a template that should no longer be used.

   *Important:* Changing a template does not change evaluations already completed with it.

   *Where:* Templates → Save / Edit / Deactivate<br>
   *You should see:* The template appears in the list and can be chosen when creating a cycle.


**What happens next:** The template can now be selected when you create an evaluation cycle.

**If something goes wrong**

- *I cannot deactivate a template.* — It may be in use by an active cycle. Close the cycle first.

**Tips**

- Keep the number of criteria manageable — long forms get rushed.

</details>

<details>
<summary><b>How to Create and Run an Evaluation Cycle</b> &nbsp;<sub>HR</sub></summary>


Run a round of evaluations as a **Standard Evaluation** (the head / supervisor / coordinator evaluates the employee) or a **Weighted Multi-Rater Evaluation** (self 20% + peer 20% + head 60%). Either way the head discusses it with the employee, then HR finalises.


**Before you start**

- You are signed in as HR Personnel.
- An active evaluation template exists.


**Steps**

1. **Open the cycles list.** Select **Evaluations** in the menu on the left and open **Evaluation Cycles**. The summary cards show Employees Under Review, Not Started, In Progress, Head Evaluation Submitted and Completed.

   *Where:* Left menu → Evaluations → Evaluation Cycles<br>
   *You should see:* You can see the state of every current cycle at a glance.

2. **Create the cycle.** Select **New Evaluation Cycle**. First choose the **Evaluation Type**: **Standard Evaluation** or **Weighted Multi-Rater Evaluation** (the chosen card is marked **Selected**). Give the cycle a name, choose the **Form Template** (and, for an official form, its **Nature of Appraisal** / **Type of Evaluation**), set the period it covers, choose which employees it applies to, and how the head / supervisor / coordinator is first chosen (immediate supervisor, one evaluator, or manual). The last step lists **Templates that will be used** — employees whose job role has its own template (for example Maintenance Staff → Eval Form 1) get that one.

   **Standard:** only the head / supervisor / coordinator rates — no self rating, no peer rating. Each review area's average, the overall result and its percentage are calculated automatically (for example **4.13 / 5 · 82.6%**). **Weighted Multi-Rater:** the employee rates themselves, the peers you select rate them, and the head rates them; the final result is **self 20% + peer 20% + head 60%** — Hospicio's official weighting, which cannot be changed. Several peers share the one 20% (their scores are averaged first). The result reads like **4.33 / 5 · Equivalent 86.6%**, with each component shown. The type cannot be changed after the cycle is created.

   *Important:* HR and other full-access administrators (including Sister) are not offered as the **Designated Evaluator**: HR administers evaluations and does not rate.

   *Note:* HR Personnel and Sister are left out of every cycle: they are not evaluated in the system. The preview says how many were left out.

   *Where:* Cycles → Create Cycle<br>
   *You should see:* The cycle form holds the template, the period and the scope.

3. **Choose the evaluators.** Open the cycle. For each employee select **Evaluators** to assign or change the **head / supervisor / coordinator** and — in a Weighted Multi-Rater cycle — to add **peer evaluators**, from a unit you choose or individually. Only the people you tick are added.

   Each employee row shows the head evaluation, the Discussion and HR finalization (and, in a weighted cycle, Self rating and Peer evaluations, x of y completed). HR manages who evaluates but never enters ratings: you cannot pick yourself, HR and Sister are never peers, and they are the head only of their own direct reports.

   *Where:* Evaluations → Cycles → cycle → Evaluators<br>
   *You should see:* Every employee has a head evaluator, and (weighted cycles) the peers you chose are listed.

4. **Close the cycle when finished.** When all evaluations are finalised, close the cycle.

   *Important:* Closing stops further evaluations being submitted for that period.

   *Where:* Cycles → Close Evaluation Cycle<br>
   *You should see:* The cycle status becomes closed and it moves out of the active list.


**What happens next:** Evaluators complete their assignments, then HR finalises each one.

**If something goes wrong**

- *An employee has no assignment.* — Check the cycle scope — they may not be included, or they may have joined after the cycle was created.
- *An employee shows "Not assigned" for the head evaluation.* — The employee had no supervisor (or the cycle used Manual Assignment). Select **Evaluators** on their row and choose the head / supervisor / coordinator.

**Tips**

- The summary cards are the quickest way to see how far along a cycle is.

</details>

<details>
<summary><b>How to Complete an Evaluation You Have Been Assigned</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Record your assessment against the agreed criteria — of yourself (self rating), of a colleague HR asked you to rate (peer evaluation), or of someone you lead (head / supervisor / coordinator evaluation).


**Before you start**

- You are signed in.
- An evaluation has been assigned to you. Only the assigned evaluator can rate — HR does not rate on anyone's behalf.


**Steps**

1. **Find your assignment.** Select **Evaluations** in the menu on the left and open **My Evaluations**. The **Your Part** column says whether each is your self rating, a peer evaluation or a head evaluation.

   *Where:* Left menu → Evaluations → My Evaluations<br>
   *You should see:* Your assignments are listed with the employee, your part and the cycle.

2. **Start the evaluation.** Select **Start Evaluation** on the assignment.

   *Where:* Assignment → Start Evaluation<br>
   *You should see:* The evaluation form opens with the criteria from the template.

3. **Fill it in and save a draft.** Rate each statement — the choices show their number and meaning (for example **4 — Very Good**), and the rating scale stays visible at the top with your progress (**18 of 39 items answered**). Add comments, the general comments and, on Hospicio’s Forms 1–4, the **Goals and Objectives**. Save as a draft at any point if you need to come back to it.

   *Tip:* Comments are as valuable as the ratings — write what you actually observed.

   *Where:* Evaluation form → save draft<br>
   *You should see:* The assignment shows as In Progress and your work is kept.

4. **Submit.** When it is complete, select **Review & Submit**. Check the summary — answered and unanswered items, comments and the calculated score — then select **Submit Evaluation**.

   *Important:* You can **Reopen to edit** until HR finalises — for a head evaluation, only until the discussion is recorded.

   *Where:* Evaluation form → Submit Evaluation<br>
   *You should see:* The assignment shows as **Submitted**.

5. **Head evaluator: record the discussion.** After submitting a head evaluation, discuss it with the employee. Then open it again (**Record Discussion**), enter the **Discussion date** and **Discussion notes**, and select **Mark discussion completed**.

   *Important:* HR cannot finalise the evaluation until the discussion is recorded. After it is recorded your ratings are locked.

   *Where:* Evaluation form → Discussion with the evaluated employee<br>
   *You should see:* The evaluation shows the discussion as Completed with its date.


**What happens next:** When the head evaluation and the discussion are complete — and, in a Weighted Multi-Rater cycle, the self rating and every selected peer evaluation — HR Personnel finalise it. The employee then sees the result if HR made it visible; peer ratings are never shown to them.

**If something goes wrong**

- *Submit is unavailable.* — Every statement must be rated first. The form says how many are left and marks each one **Not rated yet**.
- *I need to change something after submitting.* — Open it and select **Reopen to edit**, then submit again. This is not possible once HR has finalised it, or — for a head evaluation — once the discussion is recorded.

**Tips**

- Save a draft if you are interrupted — nothing is lost.

</details>

<details>
<summary><b>How to Finalise a Submitted Evaluation</b> &nbsp;<sub>HR</sub></summary>


Complete the evaluation process so the result becomes part of the employee's record.


**Before you start**

- You are signed in as HR Personnel.
- The head evaluation is submitted and the head has recorded the discussion with the employee. In a Weighted Multi-Rater cycle, the self rating and every selected peer evaluation are submitted too.


**Steps**

1. **Find submitted evaluations.** Open **Evaluations**, open the cycle, and filter by **Ready for HR**.

   *Where:* Evaluations → Cycles → cycle → Ready for HR<br>
   *You should see:* The employees whose evaluations are complete are listed.

2. **Review the evaluation.** Select **Review & finalize** on the employee's row. The head evaluation opens with the result — **Result — Standard Evaluation** (area averages, overall, %) or **Final rating** (self, peer and head with their 20 / 20 / 60 contributions). In a weighted cycle the workflow panel lists each component; use **View** to read the self rating and each peer evaluation.

   *Important:* HR does not rate and cannot change ratings. If something needs correcting, the evaluator reopens their own rating.

   *Where:* Assignment → evaluation<br>
   *You should see:* You have read the full evaluation.

3. **Finalise.** Select **Finalize Evaluation** and decide whether the employee may see it.

   *Where:* Evaluation → Finalize<br>
   *You should see:* The evaluation shows as Completed. If HR made it visible, the employee sees the head evaluation on their Evaluations tab.


**What happens next:** The employee can see the finalised evaluation on their own profile.

**If something goes wrong**

- *An evaluation has been submitted with an obvious error.* — Speak to the evaluator before finalising. Corrections come from the person who made the assessment (Reopen to edit).
- *Finalize is not available.* — The panel lists what is missing — the head evaluation or the discussion (and, in a weighted cycle, a self rating or a peer evaluation). A peer who will not submit can be removed under **Evaluators**.
- *It says another HR administrator must finalize it.* — You cannot finalise your own evaluation, or one you rated as a head. Another HR administrator — or Sister — finalises it.

**Tips**

- Finalise promptly so employees receive their feedback while it is still current.

</details>

<details>
<summary><b>How to Read Your Own Evaluation</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Read the feedback recorded about your performance.


**Before you start**

- You are signed in.
- An evaluation for you has been finalised.


**Steps**

1. **Open your profile.** Open **My Profile** (left menu, or your name at the top right), then select **Evaluations**.

   *Where:* My Profile → Evaluations<br>
   *You should see:* Your finalised evaluations are listed by cycle.

2. **Open an evaluation.** Select an evaluation to read the ratings and comments.

   *Note:* Only your finalised head / supervisor / coordinator evaluation appears here, once HR has made it visible. Your own self rating is under Evaluations → My Evaluations; peer ratings of you are not shown.

   *Where:* Evaluations tab → evaluation<br>
   *You should see:* The full evaluation opens.


**What happens next:** Discuss anything you disagree with with your supervisor or HR Personnel.

**If something goes wrong**

- *My evaluation is not there.* — It has not been finalised yet. Ask HR Personnel when it is expected.

**Tips**

- Evaluations stay on your record, so you can look back at previous cycles.

</details>


---

## Training and Seminars

HR organises trainings and seminars, adds participants, records attendance and completion, and keeps
certificates. When a training fulfils a compliance requirement, completing it records that automatically.
Everyone sees the activities and their own training history.

<p align="center"><img src="docs/readme/hr-training.webp" alt="Training & Seminars" width="100%"><br><sub>Training & Seminars</sub></p>

#### Step by step (4 guides)

<details>
<summary><b>How to Create a Training or Seminar</b> &nbsp;<sub>HR</sub></summary>


Record a training activity and the staff expected to attend it.


**Before you start**

- You are signed in as HR Personnel.
- You know the provider, venue, dates and who should attend.


**Steps**

1. **Start a new activity.** Open **Training & Seminars** and select **Create Training / Seminar**. Enter the title, the type (Training, Seminar, Workshop, Orientation, Conference or Other), the provider / facilitator and the venue.

   *Where:* Training & Seminars → Create Training / Seminar<br>
   *You should see:* Step 1 is complete.

2. **Set when it happens.** Set the start and end dates and times, the **Hours Credit**, the **Capacity**, and — if completing it satisfies a compliance requirement — choose it under **Compliance Link**. Otherwise leave **None / Standalone Training**.

   With a compliance link, marking a participant Completed records their compliance for that requirement automatically.

   *Where:* Activity form → When / Compliance Link<br>
   *You should see:* Step 2 is complete.

3. **Choose who attends.** Filter the employee list and tick the people who should attend, or use **Select Matches** to add everyone in the filter.

   *Where:* Activity form → Who should attend?<br>
   *You should see:* The participant list is built.

4. **Review and save.** Check the summary and save.

   *Where:* Activity form → Review<br>
   *You should see:* The activity is created with its participants.


**What happens next:** After the session, record each participant's outcome.

**If something goes wrong**

- *The compliance requirement I want is not listed.* — Create the requirement in Compliance first, then link it.

**Tips**

- You can add more participants later from the activity itself.

</details>

<details>
<summary><b>How to Add Participants to a Training</b> &nbsp;<sub>HR</sub></summary>


Add staff to an activity after it was created.


**Before you start**

- You are signed in as HR Personnel.
- The activity exists.


**Steps**

1. **Open the activity.** In **Training & Seminars**, open the activity.

   *Where:* Training & Seminars → activity<br>
   *You should see:* The activity shows its details, **Total Assigned** and the participant list.

2. **Add participants.** Select **Add Participants**, choose the employees and confirm.

   *Note:* Compare **Total Assigned** with the capacity. The figure can go over 100% — HRISense shows it rather than hiding it.

   *Where:* Activity → Add Participants<br>
   *You should see:* They are added to the participant list as Assigned.


**What happens next:** After the session, record each participant's outcome.

**If something goes wrong**

- *An employee is not in the list.* — Only active employees can be added. Check whether the record is archived.

**Tips**

- Add participants early so supervisors can plan cover.

</details>

<details>
<summary><b>How to Record Participation and Upload Certificates</b> &nbsp;<sub>HR</sub></summary>


Record what actually happened for each participant, and keep their certificate on file.


**Before you start**

- You are signed in as HR Personnel.
- The activity has participants.


**Steps**

1. **Set an outcome.** Open the activity and use **Update Participant Outcome** on a participant: choose **Completed**, **Did Not Attend**, **Excused** or **Cancelled**, and add the completion date, **Valid Until** date and notes where they apply. To update several people at once, select them first.

   *Important:* Record what actually happened. Marking someone Completed when they did not attend puts a false record on their file.

   *Note:* Another HR person's or Sister's row shows **HR: view only**: only Sister marks their result. When you mark your own result, Sister is notified.

   *Where:* Activity → Update Participant Outcome<br>
   *You should see:* The participant shows the new outcome.

2. **Attach the certificate.** Select **Upload Certificate** for a participant and choose the file with **Select Certificate File**. Use it again to replace a certificate.

   *Where:* Activity → Upload Certificate<br>
   *You should see:* The certificate can be downloaded by HR and by the participant.

3. **Check the compliance link.** If the activity is linked to a compliance requirement, a participant marked **Completed** automatically gets an **Accepted** compliance record for it, valid until the date you entered.

   *Where:* Compliance<br>
   *You should see:* Their compliance standing updates.


**What happens next:** Employees see their own outcome and certificate on **My Profile** → **Training**.

**If something goes wrong**

- *The compliance record did not appear.* — Check that the activity is linked to the requirement and that the participant is marked Completed.

**Tips**

- Use **Upload Activity Document** to keep the materials with the activity (HR only).

</details>

<details>
<summary><b>How to See Trainings and Your Own Training History</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


See the activities on offer and your own record of them.


**Before you start**

- You are signed in.


**Steps**

1. **Browse activities.** Select **Training & Seminars** in the menu. Search and filter the activities, and open one to read its details.

   You see the activities and their totals, but only your own participant row — not who else was assigned.

   *Where:* Left menu → Training & Seminars<br>
   *You should see:* You see what is scheduled and completed.

2. **Check your own history.** Open **My Profile** → **Training** to see your outcome for each activity, and select **Download Certificate** where one is attached.

   *Where:* My Profile → Training<br>
   *You should see:* Your training record and certificates are listed.


**What happens next:** Completed training linked to a compliance requirement also counts on your **Compliance** section.

**If something goes wrong**

- *A training I attended is not listed.* — Ask HR to check that you were added and marked Completed.
- *My certificate is missing.* — Certificates are uploaded by HR. Contact HR with the activity name and date.

**Tips**

- Upcoming trainings you are part of also appear on your dashboard calendar.

</details>


---

## Awards and Yearly Achievements

- **Awards & Recognition**: HR sets up voting groups, creates an award, and follows its steps through nominations and votes until the winners are announced. Everyone sees **My Awards**, where they nominate and vote in the awards they belong to. HR also keeps the **Hall of Fame** and the award history.
- **Yearly Achievements**: one page per year for Hospicio's achievements and milestones. HR drafts and publishes each year.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/hr-awards.webp" alt="Awards & Recognition"><br><sub>Awards & Recognition</sub></td>
<td width="50%" valign="top"><img src="docs/readme/hr-achievements.webp" alt="Yearly Achievements"><br><sub>Yearly Achievements</sub></td>
</tr>
</table>

#### Step by step (4 guides)

<details>
<summary><b>How to Nominate and Vote for Awards</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Take part in Hospicio's awards: nominate colleagues and vote, privately and once.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open Awards & Recognition.** Select **Awards & Recognition** under Performance in the menu on the left (HR: open the **My Awards** tab). **Open for you now** lists any nominations and ballots open to you.

   *Where:* Left menu → Awards & Recognition<br>
   *You should see:* You see what is open, your award history and the final results.

2. **Nominate (Employee of the Quarter).** On the card marked **Nominations open**, choose a colleague in each category — only eligible people are listed — add why if you like, and select **Nominate**. You can nominate more than one person.

   Leadership positions (the Assistant Administrator, HR Officer, the Heads, Supervisors and Coordinators) cannot be nominated for Employee of the Quarter, but they can vote.

   *You should see:* "You nominated" shows your nomination.

3. **Vote.** On the card marked **Voting open**, tap your choice in each category — where it says **Choose 2 different nominees**, pick two different people. Watch **Votes used / remaining**, then select **Submit ballot** at the bottom.

   You may vote for yourself. Everyone starts at zero votes. Nobody can see whom you voted for.

   *Important:* A ballot is submitted once and cannot be changed.

   *You should see:* The award shows **Ballot submitted** with your own choices.


**What happens next:** After voting closes, HRISense counts the votes automatically. The committee reviews and verifies the results before they are declared final; final results then appear on this page.

**If something goes wrong**

- *I cannot vote in a category.* — Employee of the Quarter categories are voted on only by employees in that group. Ask HR if you think your group is wrong.
- *Someone is missing from the list.* — They may not meet that award's rules (group, years of service, Hall of Fame, or a leadership position for Employee of the Quarter).

**Tips**

- Vincentian and Louisian eligibility uses completed years of service, counted from your hire date.

</details>

<details>
<summary><b>How to Run Awards and Recognition (HR)</b> &nbsp;<sub>HR</sub></summary>


Run each award from draft to final results. HRISense checks eligibility and counts; the committee decides.


**Before you start**

- You are signed in as HR Personnel.


**Steps**

1. **Put people in the groups (once).** Open **Voting Groups**. A group marked **Nobody yet** blocks Employee of the Quarter and the Vincentian award. Select **Choose who's in this group**, tap the job roles that belong to it — or whole units or single people — and **Save**. The window shows how many people are in the group before you save.

   Pastoral Care & Homelife Services starts empty because no job role is called Houseparents or Caregivers; add the house staff roles yourself.

   *Where:* Awards & Recognition → Voting Groups<br>
   *You should see:* Every group shows a green count of people.

2. **Create the award.** Open **Manage Awards** and select **Create award**. Step 1: pick the award (Employee of the Quarter, all of the year's recognition awards, just one of them, or a custom award). Step 2: pick the year and quarter, then **Create draft**.

   *You should see:* The award opens as a draft. Employees don't see it yet.

3. **Follow the step-by-step panel.** Each award shows a **Step by step** panel. The step marked **You are here** says what to do and has the one button for it: **Open nominations**, **Close nominations**, **Open voting**, **Close voting**, **Start the review**. Check **Who can take part** and the categories while it is still a draft, and **Save changes** if you edit them.

   *You should see:* When voting closes, the counted results appear under Results.

4. **Decide and announce.** After **Start the review**, choose **Confirm** (you can set the place) or **Not awarded** for each person on the shortlist — or **Confirm everyone left**. Then **Mark results as checked** and **Announce final results**.

   *Important:* Announced results are a permanent record and become visible to employees.

   *Note:* Nobody decides their own award: you cannot confirm your own result or add yourself to the Hall of Fame. **Confirm all** leaves your own name for another HR person or Sister to confirm.

   *You should see:* The award shows Finalized and appears in Award History.


**What happens next:** Employees see the final results on their Awards page; awardees see the award in their own history.

**If something goes wrong**

- *Open nominations / Open voting is greyed out.* — A category's group has nobody in it. The panel names the group — select Set up groups and add people to it.
- *Mark results as checked is greyed out.* — Everyone on the shortlist needs a decision first (Confirm or Not awarded).
- *Two nominees tie for the last Top place.* — Both are kept and marked Tied for the last place — the committee decides.

**Tips**

- Record Hall of Fame awardees under Hall of Fame: they are then left out as Vincentian, Louisian and Special Award nominees automatically.

</details>

<details>
<summary><b>How to Read Hospicio's Yearly Achievements</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


See what Hospicio de San Jose achieved each year.


**Before you start**

- You are signed in.


**Steps**

1. **Open Yearly Achievements.** Select **Yearly Achievements** under Performance in the menu. Each published year is a card, newest first.

   *Where:* Left menu → Yearly Achievements<br>
   *You should see:* The published years are listed.

2. **Open a year.** Select a year to read its introduction and achievements. Open any attached image or document.

   *Where:* Yearly Achievements → year<br>
   *You should see:* The year's achievements are shown.


**What happens next:** Pages are written by HR; new years appear once HR publishes them.

**If something goes wrong**

- *A page says "Sample content".* — It is an example page HR has not replaced yet. It describes no real event or person.

**Tips**

- Yearly Achievements are about the institution — they are not performance evaluations.

</details>

<details>
<summary><b>How to Create and Publish a Yearly Achievements Page (HR)</b> &nbsp;<sub>HR</sub></summary>


Keep Hospicio's record of achievements, one page per year.


**Before you start**

- You are signed in as HR Personnel.


**Steps**

1. **Create the year.** On **Yearly Achievements**, select **New year** and enter the year. There is one page per year.

   *Where:* Yearly Achievements → New year<br>
   *You should see:* A **Draft** page opens. Drafts are visible to HR only.

2. **Write the page.** Select **Edit page** to set the title, introduction and year, then **Save**.

   *Where:* Year page → Edit page<br>
   *You should see:* The page shows your introduction.

3. **Add achievements.** Select **Add achievement**: give a title and description, and optionally attach a JPG, PNG or WEBP image or a PDF (up to 5 MB). Use the edit, **Move up**, **Move down** and **Remove** buttons on each achievement.

   *Where:* Year page → Add achievement<br>
   *You should see:* The achievements appear in your chosen order.

4. **Publish.** Select **Publish** when the page is ready. **Unpublish** takes it back to Draft; **Delete** removes the page.

   *Where:* Year page → Publish<br>
   *You should see:* Everyone signed in can now read the page.


**What happens next:** Every change is recorded in the audit log.

**If something goes wrong**

- *It says a page for that year already exists.* — Open the existing page and edit it instead.

**Tips**

- The pages marked **Sample content** are examples — rewrite or delete them.

</details>


---

## Health and Compliance

- **Compliance**: HR defines requirements (licenses, certificates, clearances, trainings, government registrations), assigns them, records each person's fulfilment, and works the **Needs Attention** list of expired, missing, expiring and waiting-for-review items.
- **Medical Records** and **Psychological Records**: examinations and assessments with validity dates and HR review, linked to compliance requirements.
- **Privacy**: HR's medical notes and confidential psychological notes are HR-only and are never given to AI Assistance. Employees see their own records, and supervisors see their direct reports' compliance standing.

<table>
<tr>
<td width="33%" valign="top"><img src="docs/readme/hr-compliance.webp" alt="Compliance Monitoring"><br><sub>Compliance Monitoring</sub></td>
<td width="33%" valign="top"><img src="docs/readme/hr-medical.webp" alt="Medical & Health Records"><br><sub>Medical & Health Records</sub></td>
<td width="33%" valign="top"><img src="docs/readme/hr-psychological.webp" alt="Psychological Records"><br><sub>Psychological Records</sub></td>
</tr>
</table>

#### Step by step (7 guides)

<details>
<summary><b>How to Create a Compliance Requirement</b> &nbsp;<sub>HR</sub></summary>


Record something the hospital requires staff to hold, so HRISense can track who has it.


**Before you start**

- You are signed in as HR Personnel.
- You know who it applies to and whether it expires. HRISense presets no expiry period.


**Steps**

1. **Name it.** On **Compliance Monitoring**, select the create button to open **Create Compliance Requirement**. Optionally start from a Hospicio type — Psychological Assessment / Examination, Medical Exam, NCII Certificate — Caregiving, Professional License, or Other — then check the name and **Category** (Medical, Psychological, Certification, Professional License, Training, Document or Other).

   A starting type only fills in the name and category; nobody is assigned until you choose who it applies to.

   *Where:* Compliance → Create Compliance Requirement<br>
   *You should see:* Step 1 — "What requirement are you adding?" — is complete.

2. **Choose who needs it.** Choose **All Employees**, a **Specific Unit**, a **Specific Department**, a **Specific Role** (one or more job roles) or **Specific Employees**. For Professional License and NCII Caregiving, tick only the job roles they apply to.

   *Where:* Create Compliance Requirement → Who needs this requirement?<br>
   *You should see:* Step 2 — "Who needs this requirement?" — is complete.

3. **Decide whether it expires.** If it must be renewed, choose that it has an expiration date and set the reminder window (how many days before expiry it shows as Expiring Soon). Otherwise choose **No expiration**.

   *Where:* Create Compliance Requirement → Does this requirement expire?<br>
   *You should see:* Step 3 — "Does this requirement expire?" — is complete.

4. **Review and create.** Check the summary and create the requirement.

   *Where:* Create Compliance Requirement → Review<br>
   *You should see:* Everyone in scope is measured against it; anyone without a record appears under **Needs Attention** as Missing.


**What happens next:** Medical and Psychological requirements are fulfilled by the employee's medical or psychological records; others by compliance records, or automatically by completing a linked training.

**If something goes wrong**

- *Nobody, or the wrong people, appear against the requirement.* — Check who it applies to — the scope may be narrower or wider than intended.
- *I no longer need a requirement.* — Select **Deactivate** on it. Existing records and history are kept.

**Tips**

- Use expiry tracking for anything renewable, so it appears before it lapses.

</details>

<details>
<summary><b>How to Work the Needs Attention List</b> &nbsp;<sub>HR</sub></summary>


See where staff are out of compliance and who needs following up.


**Before you start**

- You are signed in as HR Personnel.
- At least one active requirement exists.


**Steps**

1. **Open Compliance.** Select **Compliance** in the menu. **Items Needing Attention** lists every person and requirement that needs action.

   *Where:* Left menu → Compliance → Needs Attention<br>
   *You should see:* The list is ordered Expired, Missing, Expiring Soon, Needs Review.

2. **Read the reason.** Each row shows its reason: **Missing** (nothing on file), **Expiring Soon** (inside the reminder window), **Expired**, or **Needs Review** (submitted but not accepted).

   *Note:* Statuses are worked out from the records each time the page opens, so they are always current.

   *Where:* Needs Attention → Attention Reason<br>
   *You should see:* You know what each person needs.

3. **Act on a row.** Select **Add Record** to record a fulfilment, or **View Medical** / **View Psych** for health requirements, which are handled on the Medical and Psychological pages.

   *Where:* Needs Attention → Add Record / View Medical / View Psych<br>
   *You should see:* The record is added or reviewed where it belongs.


**What happens next:** The **Requirements** and **Employees** tabs show the same standing per requirement and per employee.

**If something goes wrong**

- *Somebody appears who should not be in scope.* — Check who the requirement applies to.

**Tips**

- Work Expired first, then Missing and Expiring Soon.

</details>

<details>
<summary><b>How to Record an Employee's Compliance</b> &nbsp;<sub>HR</sub></summary>


Record that an employee has met a requirement, and keep the evidence with it.


**Before you start**

- You are signed in as HR Personnel.
- You have the document or reference from the employee.


**Steps**

1. **Open Record Compliance Fulfillment.** Select **Add Record** on a Needs Attention row, or open the employee's profile → **Compliance** and select **Record Fulfillment**.

   *Where:* Compliance → Add Record / Employee profile → Compliance → Record Fulfillment<br>
   *You should see:* The **Record Compliance Fulfillment** form opens.

2. **Fill it in.** Choose the requirement, enter the completion date and — if it expires — the valid-until date, add notes, and attach the document.

   *Note:* For your own record, the certificate or reference number is required; the record is then accepted automatically and Sister is notified. Another HR person's or Sister's records are view-only.

   *Where:* Record Compliance Fulfillment<br>
   *You should see:* The form is complete.

3. **Submit.** Submit the record.

   *Note:* The record is saved as **Pending review**, so the requirement shows as **Needs Review** for that employee.

   *Where:* Record Compliance Fulfillment → submit<br>
   *You should see:* The record appears on the employee's Compliance section.


**What happens next:** Medical and psychological requirements are reviewed on their own pages (**Administrative Review**). A linked training marked Completed records compliance automatically as Accepted.

**If something goes wrong**

- *The requirement I need is not listed for this employee.* — It does not apply to them. Check who the requirement applies to.
- *A record I submitted stays at Needs Review.* — HRISense does not yet have a screen for accepting general compliance records — only medical and psychological records are reviewed (on their own pages). The record stays Pending review.

**Tips**

- Record the valid-until date accurately: it drives the Expiring Soon and Expired statuses.

</details>

<details>
<summary><b>How to Check Your Own Compliance Standing</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Know what the hospital requires of you and what is still outstanding.


**Before you start**

- You are signed in.


**Steps**

1. **Open your compliance.** Select your name at the top right, choose **My Profile**, then open the **Compliance** tab.

   *Where:* My Profile → Compliance<br>
   *You should see:* Each requirement that applies to you is listed with its status.

2. **Read the statuses.** Each requirement that applies to you shows **Compliant**, **Expiring Soon**, **Expired**, **Missing** (nothing recorded yet) or **Needs Review** (submitted, waiting for HR).

   *Where:* Compliance tab<br>
   *You should see:* You know what you still need to submit or renew.


**What happens next:** Submit anything outstanding to HR Personnel, who record it against your file.

**If something goes wrong**

- *I submitted a document but it still shows as needing attention.* — It is probably waiting for HR to review it. Allow a little time, then follow up.

**Tips**

- Renew before the expiry date — an expired requirement affects the whole unit's standing.

</details>

<details>
<summary><b>How to Record and Review a Medical Examination</b> &nbsp;<sub>HR</sub></summary>


Keep employees' medical examination records in one confidential place.


**Before you start**

- You are signed in as HR Personnel.
- You have the examination result.


**Steps**

1. **Add the record.** Open **Medical Records** and select **Add Medical Record**. Choose the employee, enter the exam type, date and clinician or clinic, then add the record information — an optional compliance link, the valid-until date, notes and the report — and review it.

   *Important:* HR notes are for HR only. Never put clinical detail anywhere a supervisor could read it. The attached report is the employee's own result: they can open it on My Profile.

   *Where:* Medical Records → Add Medical Record<br>
   *You should see:* The record is saved as **Pending review**.

2. **Review it.** Open the record and use **Administrative Review** to mark it **Accepted** or **Needs Correction**, with a reason.

   If the record is linked to a Medical compliance requirement, its review and expiry decide the employee's compliance status.

   *Note:* Your own record is accepted automatically once its file is attached, so you never review it yourself. Another HR person's or Sister's record is view-only; only Sister changes it.

   *Where:* Medical record → Administrative Review<br>
   *You should see:* The review status updates.

3. **Manage documents.** Upload, download or delete the record's documents. Edit or delete the record if it was entered wrongly.

   *Where:* Medical record → documents<br>
   *You should see:* Documents stay with the record. HR and the employee can open them; supervisors cannot. The employee is notified when you upload one.


**What happens next:** The employee can read their own record on **My Profile → Medical** (without HR notes) and open or download its files. Supervisors cannot see it.

**If something goes wrong**

- *A supervisor asks to see a medical result.* — Supervisors cannot access medical records. Share only what is needed operationally, such as whether the employee is fit for duty.

**Tips**

- Keep summaries neutral; detail belongs in the attached report.

</details>

<details>
<summary><b>How to Record and Review a Psychological Assessment</b> &nbsp;<sub>HR</sub></summary>


Keep psychological assessments securely, with a clear line between what the employee may read and what stays confidential.


**Before you start**

- You are signed in as HR Personnel.
- You have the assessment result.


**Steps**

1. **Add the record.** Open **Psychological** and select **Add Psychological Record**. Choose the employee, enter the assessment type, date and psychologist or clinic, decide whether it fulfils a requirement (and its expiry), then write the **employee-visible summary** and the **confidential notes**, set each document as employee-visible or HR only, and review.

   *Important:* The employee can read the summary. Confidential findings belong only in the confidential notes.

   *Note:* The confidential notes on an HR person's or Sister's record are for Sister only. Your own record is accepted automatically once its file is attached, and another HR person's record is view-only.

   *Where:* Psychological → Add Psychological Record<br>
   *You should see:* The record is saved as **Pending review**.

2. **Review it.** Use **Administrative Review** to mark it **Accepted** or **Needs Correction**, with a reason.

   *Where:* Psychological record → Administrative Review<br>
   *You should see:* A linked Psychological requirement updates for that employee.

3. **Correct it if needed.** If something confidential went into the summary, edit the record straight away and move it to the confidential notes.

   *Where:* Psychological record → Edit<br>
   *You should see:* The employee sees only what was meant for them.


**What happens next:** The employee sees only the summary and the documents marked for them. Supervisors see nothing.

**If something goes wrong**

- *I am unsure whether something belongs in the summary.* — Leave it out of the summary and keep it in the confidential notes.

**Tips**

- Confidential notes are never shown to the employee, to supervisors, or to AI Assistance.

</details>

<details>
<summary><b>Who Can See Health Records</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Be clear about who can see health information, so nobody assumes more or less privacy than actually exists.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **What an employee sees.** On **My Profile** → **Medical** and **Psychological** you can read your own records: your medical records without HR notes, and only the summary and documents HR made visible to you for psychological assessments. The **Psychological** page in the menu shows the same results.

   *Note:* Confidential HR notes are not shown to you. You can open or download the files of your own medical records on **My Profile → Medical**, and you are notified when HR uploads one.

   *Where:* My Profile → Medical / Psychological<br>
   *You should see:* You understand what appears on your own profile.

2. **What a supervisor sees.** Supervisors do not see medical or psychological records for their team.

   Supervisors see attendance, schedules and leave for their direct reports. Health information is not part of that.

   *You should see:* You know not to expect health information in the supervisor view.

3. **What HR Personnel see.** HR Personnel can see and record health information, including the confidential notes.

   *Important:* Access is recorded in the activity history. Only open a record when you have a genuine reason to.

   *You should see:* You understand the responsibility that comes with the access.


**What happens next:** If you believe something confidential has been shared wrongly, report it to HR immediately.

**If something goes wrong**

- *A supervisor needs to know whether staff are fit for duty.* — HR Personnel can confirm fitness for duty without disclosing the medical detail behind it.

**Tips**

- When in doubt, share the decision, not the diagnosis.

</details>


---

## Announcements and Notifications

- **Announcements**: HR writes notices for everyone or for chosen units, roles or people, with priority, pinning, scheduling, expiry, attachments and **read receipts**. Recipients see them on their dashboard and in Announcements, with an unread badge.
- **Notifications**: live updates about leave, evaluations, training, compliance, birthdays and more, with read and unread filters.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/hr-announcements.webp" alt="Announcements (HR)"><br><sub>Announcements (HR)</sub></td>
<td width="50%" valign="top"><img src="docs/readme/hr-notifications.webp" alt="Notifications"><br><sub>Notifications</sub></td>
</tr>
</table>

#### Step by step (6 guides)

<details>
<summary><b>How to Write and Publish an Announcement</b> &nbsp;<sub>HR</sub></summary>


Tell staff something in a way that is recorded and can be checked later.


**Before you start**

- You are signed in as HR Personnel.
- You know who the notice is for.


**Steps**

1. **Write the details.** Open **Announcements** (the **Manage** view) and select **Create Announcement**. Enter the title and message, choose the priority (**Normal**, **Important** or **Urgent**), pin it if it should stay on top, and add attachments (PDF, JPG, PNG, WEBP, DOC or DOCX, up to 10 MB each). Select **Next Step**.

   *Where:* Announcements → Create Announcement → Details<br>
   *You should see:* Step 1 — Announcement Details — is complete.

2. **Choose the audience.** Add one or more audience groups — all employees, or any mix of units, departments, job roles and specific employees — and check the **Audience Preview**.

   *Where:* Create Announcement → Target Audience<br>
   *You should see:* You see exactly who will receive it.

3. **Set when it appears.** Publish now or choose a future publish time, and optionally an end time.

   *Where:* Create Announcement → Schedule<br>
   *You should see:* Step 3 — Publishing Schedule & Expiry — is complete.

4. **Review and publish.** Check the review, then select **Publish Announcement**, **Schedule Announcement**, or **Save as Draft**.

   *Important:* On publishing or scheduling, the recipient list is fixed. The audience and publish time cannot be changed afterwards.

   *Where:* Create Announcement → Review<br>
   *You should see:* The notice is published, scheduled or saved as a draft.


**What happens next:** Recipients see it in their Announcements feed and on their dashboard; you can see who has read it.

**If something goes wrong**

- *Nobody can see the announcement.* — Check that it is published (not a draft or still scheduled) and that the audience is right.
- *I published something with a mistake.* — Edit the text, or archive it and publish a corrected one. A published announcement must be archived before it can be deleted.

**Tips**

- Write the title so it makes sense on its own — that is all many people read.

</details>

<details>
<summary><b>How to Choose Who Receives an Announcement</b> &nbsp;<sub>HR</sub></summary>


Send a notice to exactly the right people.


**Before you start**

- You are signed in as HR Personnel.
- You are creating or editing an announcement that has not been published yet.


**Steps**

1. **Add audience groups.** On the **Target Audience** step, choose all employees, or add groups by **Unit**, **Department**, **Job Role** or specific **Employee**. You can combine several groups.

   *Where:* Create Announcement → Target Audience<br>
   *You should see:* The groups are listed. Adding the same group twice is refused.

2. **Preview the recipients.** Open **Audience Preview** to see exactly who would receive it.

   *Important:* Once published or scheduled, the recipient list is fixed as a record of who was told.

   *Where:* Target Audience → Audience Preview<br>
   *You should see:* The preview lists the recipients.


**What happens next:** Read tracking always refers to the people who were actually addressed.

**If something goes wrong**

- *The preview is smaller than I expected.* — Only active employees are included. Check the groups you chose.
- *Someone says they did not receive it.* — Open the announcement's recipient list and check whether they were included.

**Tips**

- Narrow audiences get read. Hospital-wide notices get skimmed.

</details>

<details>
<summary><b>How to See Who Has Read an Announcement</b> &nbsp;<sub>HR</sub></summary>


Know whether an important notice has actually reached people.


**Before you start**

- You are signed in as HR Personnel.
- The announcement has been published.


**Steps**

1. **Open the announcement.** From **Announcements**, open the published notice.

   *Where:* Announcements → announcement<br>
   *You should see:* The announcement opens with its recipients and read statistics.

2. **Read the statistics.** Read **Recipient Read Statistics** (select **View breakdown** for the figures), and open **Announcement Recipients** to see who has and has not read it.

   *Note:* Read status reflects who opened the notice in HRISense. It is not proof that somebody has acted on it.

   *Where:* Announcement → read statistics<br>
   *You should see:* You can see the read count and the outstanding recipients.


**What happens next:** Follow up with unread recipients through their supervisor if the notice is important.

**If something goes wrong**

- *The read count is very low.* — Consider whether the audience was right and whether the title made the importance clear.

**Tips**

- For anything critical, use the read list to follow up rather than assuming everybody saw it.

</details>

<details>
<summary><b>How to Read Announcements Addressed to You</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Keep up with the notices sent to you.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open Announcements.** Select **Announcements** in the menu. The number beside it is how many you have not read. Pinned notices are shown first. (HR switches from **Manage** to their own feed.)

   *Where:* Left menu → Announcements<br>
   *You should see:* Your published announcements are listed.

2. **Open a notice.** Select **Open Notice** to read it in full and download any attachment.

   Opening it marks it as read, which is how HR knows it reached you.

   *Where:* Announcements → Open Notice<br>
   *You should see:* The notice opens and your unread count goes down.


**What happens next:** Current announcements also appear at the top of your dashboard.

**If something goes wrong**

- *Someone mentions a notice I never received.* — You only receive notices addressed to you. Ask HR if you should have been included.

**Tips**

- Urgent notices are marked as such — read those first.

</details>

<details>
<summary><b>How to Use Notifications</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


See the updates HRISense has sent you and go straight to what they are about.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Use the bell.** Select the bell at the top right to see your latest notifications. The number on it is your unread count; it updates by itself while HRISense is open.

   *Where:* Top bar → bell<br>
   *You should see:* The latest notifications are listed.

2. **Open one.** Select a notification to mark it read and go to the page it refers to — for example a leave request.

   *Where:* Bell → notification<br>
   *You should see:* The related page opens.

3. **See them all.** Select **Notifications** in the menu (or **View all** under the bell). Switch between **All** and **Unread**.

   *Where:* Left menu → Notifications<br>
   *You should see:* Your full list opens.


**What happens next:** Read notifications stay in your list, so you can look back at them.

**If something goes wrong**

- *What will I be notified about?* — Leave being filed, endorsed, approved or declined (depending on your role); calendar notes HR posts to you; birthdays coming up (HR and supervisors); and, for HR, an applicant email that failed to send.
- *I am not notified about my team's leave.* — Notifications follow the reporting line. Ask HR to check that the staff concerned report to you.

**Tips**

- Announcements have their own unread count, beside **Announcements** in the menu.

</details>

<details>
<summary><b>How to Mark Notifications as Read</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Keep your notification list manageable.


**Before you start**

- You are signed in and have at least one unread notification.


**Steps**

1. **Mark one as read.** Select the notification. Opening it marks it read.

   *Where:* Notifications → notification<br>
   *You should see:* The unread count goes down by one.

2. **Mark them all.** On the **Notifications** page, select **Mark all read**.

   *Important:* This clears everything currently unread, so read anything important first.

   *Where:* Notifications → Mark all read<br>
   *You should see:* The unread count goes to zero.


**What happens next:** Notifications stay in the list, just no longer marked unread.

**Tips**

- Use **Unread** on the Notifications page to see only what you have not read.

</details>


---

## Reports and Analytics

Ready-made workforce reports for HR: **Headcount**, **Attendance**, **Leave Requests**, **Compliance
Standing**, **Training & Seminars**, **Evaluations** and **Recruitment Pipeline**. Each report has date and
unit filters, charts with their data, and a plain-language summary. It exports to **CSV, Excel or PDF**.

<p align="center"><img src="docs/readme/hr-reports.webp" alt="Reports & Analytics" width="100%"><br><sub>Reports & Analytics</sub></p>

#### Step by step (2 guides)

<details>
<summary><b>How to Generate a Report</b> &nbsp;<sub>HR</sub></summary>


Produce a workforce report from the records already in HRISense.


**Before you start**

- You are signed in as HR Personnel. Reports are HR-only.


**Steps**

1. **Open Reports & Analytics.** Select **Reports & Analytics** in the menu.

   *Where:* Left menu → Reports & Analytics<br>
   *You should see:* The report picker opens.

2. **Choose a report.** Pick **Headcount**, **Attendance**, **Leave Requests**, **Compliance Standing**, **Training & Seminars**, **Evaluations** or **Recruitment Pipeline**.

   *Where:* Reports → report<br>
   *You should see:* The report loads with its figures, charts and table.

3. **Set the filters.** Set the period where the report uses one, and narrow it to a unit if you need to. **Clear filters** resets them.

   *Where:* Report → period / unit<br>
   *You should see:* The figures update.

4. **Read it.** Read the summary tiles, **About this report**, the charts (counts and percentages) and the table. Select **View data** on a chart to see each category's count, its share of the total, and the total.

   *Note:* Every figure comes from HRISense records. In the Attendance report, "no imported record" is its own category and is never counted as absent.

   *Where:* Report → charts → View data<br>
   *You should see:* You can see exactly how each percentage was reached.


**What happens next:** Export the report if you need to take it away.

**If something goes wrong**

- *The report is empty.* — Widen the period and clear the unit filter. An empty report usually means there are no records in that period.
- *A figure I expected is missing.* — Reports only cover what HRISense records — pay, for example, is not recorded here.

**Tips**

- Set the filters before exporting: the export contains what is on screen.

</details>

<details>
<summary><b>How to Export a Report</b> &nbsp;<sub>HR</sub></summary>


Take a report out of HRISense for a meeting or a file copy.


**Before you start**

- You are signed in as HR Personnel.
- The report already shows what you want.


**Steps**

1. **Set the filters first.** Make sure the period and unit filter are exactly what you want before exporting.

   *Where:* Report → filters<br>
   *You should see:* The report on screen is the report you want to send.

2. **Export.** Select **Export** and choose **CSV**, **Excel** or **PDF**.

   *Important:* Exports contain employee information. Store them securely and do not send them outside the hospital.

   *Where:* Report → export<br>
   *You should see:* Your browser saves the file.


**What happens next:** The file is a snapshot of the moment you exported it. Export again after the records change.

**If something goes wrong**

- *Nothing downloads.* — Your browser may be blocking downloads. Allow downloads for HRISense and try again.
- *The export does not match what I saw.* — Check that the filters had finished applying before you exported, then export again.

**Tips**

- Excel is easiest for sharing; CSV is easiest for further analysis.

</details>


---

## AI Assistance

**HRISense's assistant** answers questions about HRISense and about the records the signed-in person may see,
in plain language, with charts where they help. Everyone can use it, each within their own access: from
the **AI Assistance** page, or the **Ask AI** button in the corner of every page. People can ask in English,
Filipino or Taglish, using everyday words ("nurse", "caretaker", "bantay").

**It is read-only and advisory.** It never approves, hires, rejects or changes anything. The one thing it
prepares is a draft job opening for HR, and that is created only when HR presses **Publish**.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/hr-ai-assistance.webp" alt="The assistant, with suggested questions for HR"><br><sub>The assistant, with suggested questions for HR</sub></td>
<td width="50%" valign="top"><img src="docs/readme/hr-ai-quick.webp" alt="Quick analytics: compliance standing by unit"><br><sub>Quick analytics: compliance standing by unit</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/readme/sup-ai-hr.webp" alt="A supervisor asking how to reach HR"><br><sub>A supervisor asking how to reach HR</sub></td>
<td width="50%" valign="top"><img src="docs/readme/hr-ai-summary.webp" alt="HR's Workforce summary"><br><sub>HR's Workforce summary</sub></td>
</tr>
</table>

### What each person can ask about

| | Employee | Supervisor | HR |
|---|:-:|:-:|:-:|
| How HRISense works (the Help Center guides for their role) | ✅ | ✅ | ✅ |
| Their own schedule, attendance, leave and balances, training, evaluations, compliance, announcements, notifications | ✅ | ✅ | ✅ |
| Their **direct reports'** attendance, schedules, leave, compliance and training (no personal details, no employee numbers) | — | ✅ | ✅ |
| Any employee's work records, and organisation figures: headcount, attendance coverage, leave awaiting HR, compliance and expiries, training completion, evaluations, recruitment | — | — | ✅ |
| Finding people by role, kind of work, unit, experience or length of service | own record | self and direct reports | ✅ |
| Preparing a job opening; comparing an opening's applicants | — | — | ✅ |
| How to reach HR: the **HR Office Contact** HR records in Settings | ✅ | ✅ | ✅ |

**Never available to the assistant, for anyone:** passwords and keys, addresses, phone numbers, personal
emails, emergency contacts, government ID and licence numbers, photos, HR's medical notes, confidential
psychological notes, document and résumé contents, interview notes and evaluator comments.

### How an answer is produced

1. **Who is asking** is read from the signed-in account on every question: access level, employee record and direct reports. Nothing typed in the chat can change it.
2. **A fixed guard** refuses requests for secrets, code or SQL, attempts to change its instructions or claim another role, and unrelated topics, without calling any AI. For supervisors and employees, questions with one correct answer for their role (how to reach HR, HR staff's or their supervisor's details, other people's records) are answered directly by the server.
3. **Narrow lookup tools only.** The AI can only call the read-only lookups offered to that access level (44 in all, such as attendance, team overview, compliance overview, find employees, the org catalog, Help Center search). Each lookup checks the person's access again. There is no general database or SQL access.
4. **All figures come from the server**: counts, rates, balances, coverage, length of service. Charts are drawn from those figures, never from numbers the AI writes.
5. **The answer is checked** before it is shown. Code is removed, ID numbers and anything that looks like a credential are hidden, and links are kept only if the person can open that page.
6. **Everything is logged**: the question, the answer, the lookups used and whose records were read.

**Rules it follows:** a day with no attendance record is never called an absence. It lists people by a
stated fact (experience, length of service) but never calls anyone "the best". It never predicts
performance or attrition, never ranks or judges applicants, and never recommends a decision about a
specific person.

### More than chat

- **Quick analytics**: ready-made charts such as *My attendance (last 6 months)*, *My leave balances*, *My team's attendance today*, *Compliance standing* and *Recruitment pipeline*. They are calculated directly from HRISense with **no AI involved**, so they work even without an AI provider.
- **Workforce summary** (HR): the workforce fact sheet for the last 7 to 180 days, and **Generate summary**, which writes observations, areas for review and data gaps from that fact sheet only. Each observation links to the page that holds the records.
- **Job openings** (HR): "Prepare a job opening for 2 Clinic Staff" produces a complete, checked draft card to publish or edit in the form first.
- **Comparing applicants** (HR): lists each applicant's reported experience, documents, stage and interviews against the opening's qualifications. It never ranks or recommends.
- **Export**: any answer saves as **PDF or Excel**, with its charts and their data.

#### Step by step (5 guides)

<details>
<summary><b>How to Use AI Assistance</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Get quick answers about HRISense and about your own records — and, for supervisors, your direct reports; for HR, the whole workforce — in plain language, with charts where they help.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open the assistant.** Select **Ask AI** in the lower-right corner of any page, or **AI Assistance** in the left menu for the full page with your conversation history.

   *Where:* Ask AI button, or Left menu → AI Assistance<br>
   *You should see:* The assistant opens and shows the access your answers will use (Employee, Supervisor or HR).

2. **Ask a question.** Pick one of the suggested questions or type your own, then press **Enter**. Use your own words, in English, Filipino or Taglish — for example "May nurse ba tayo na 10 years na?" or "Who are our most experienced caretakers?".

   *Tip:* You do not need Hospicio's exact job titles: the assistant knows that nursing is done by the **Clinic Staff** and that caretakers are the **Pastoral Care / Homelife** staff, and it tells you which roles it used. Be specific about the period, for example "my attendance from 1 to 15 September".

   *Where:* AI Assistance → question box<br>
   *You should see:* The assistant looks the answer up in HRISense and replies.

3. **Read the answer.** Read the reply. A label above it tells you when something was outside your access, when no data was found, or when AI is not configured. Charts have a **View data** button that shows the exact figures.

   Answers are built only from HRISense records you are allowed to see. When nothing matches exactly, the assistant says so and offers the closest match instead of a bare "no". **Experience** means the years before Hospicio plus the length of service at Hospicio; the answer gives both and the total. A day with no attendance record means no data was imported for it — it is never counted as an absence.

   *Where:* AI Assistance → answer<br>
   *You should see:* You have the answer, and any chart or page link that goes with it.

4. **Follow up or open the record.** Select a suggested follow-up question, type your own, or select a button under the answer. Each button opens the exact record — an employee's profile on the right section, a compliance requirement, a training activity, a job opening or an application.

   *Where:* Answer → follow-up or page link<br>
   *You should see:* The conversation continues, or the record opens in its module.

5. **Export the answer (optional).** Under any answer, select **PDF** to save it for reading or printing, or **Excel** to work with its tables and chart figures.

   *Where:* Answer → Export: PDF / Excel<br>
   *You should see:* The file downloads with the date and time it was exported, then the answer, its charts and their data, and an "AI-generated" note. The question you typed is not included.

6. **Decide and act yourself.** Check anything important on the page it links to, then take any action there yourself.

   *Important:* The assistant is read-only. It cannot file, endorse, approve or reject leave, change schedules, hire applicants or change any record. The one thing it prepares is a **job opening for HR**, which is posted only when HR presses **Publish**.

   *Where:* The linked module<br>
   *You should see:* You act on verified records in the right module.


**What happens next:** Your conversation is saved on the AI Assistance page under **Your conversations**. Only you can see it.

**If something goes wrong**

- *The answer is labelled "AI not configured".* — No AI provider key has been added on this server yet. You still get links to the matching Help Center guides; everything else in HRISense works normally.
- *The answer is labelled "Outside your access".* — The information belongs to someone you are not allowed to see. Employees see only their own records; supervisors see their own and their direct reports'. Your access comes from your HRISense account and cannot be changed in the chat.
- *The assistant says it can only help with HRISense.* — It answers questions about HRISense, your authorised records and Hospicio de San Jose HR workflows only. It does not handle payroll or general questions.
- *It says you have asked a lot of questions.* — There is an hourly limit per person. Wait a little and try again.

**Tips**

- Select **New chat** to start a fresh topic; earlier conversations stay in your list until you remove them.
- The chart button beside the question box opens **Quick analytics** — ready-made charts (for example your attendance over the last 6 months) calculated directly from HRISense, which work even when AI is not configured.
- Attendance rate counts only days that have a record: Present, Late and Half day are presence; only an Absent record is an absence. Days with no imported record are never counted as absent — record coverage shows how complete the data is.
- The assistant never sees passwords, government ID numbers, addresses, phone numbers, salaries, résumé contents, medical HR notes or confidential psychological notes.
- Birth dates and ages are private: HR can see anyone's, and everyone else only their own. Supervisors see their team's work details, never their personal details.
- Ask how to reach HR ("How do I contact HR?") and the assistant gives the HR office contact and the names of the HR staff. HR records that contact in **Settings**, under **HR Office Contact**.
- The assistant answers within your role. If you ask about someone outside your access, it says so and tells you who can help, and it does not add details you did not ask for.
- When it lists people by experience, age or trainings, the assistant only states the facts — it never calls anyone "the best" or recommends a person. The choice stays with you.

</details>

<details>
<summary><b>How to Use AI Assistance for Workforce Decision Support</b> &nbsp;<sub>HR</sub></summary>


Use the organisation figures and the assistant to see where HR attention is needed.


**Before you start**

- You are signed in as HR Personnel.


**Steps**

1. **Open the workforce summary.** On **AI Assistance**, select the **Workforce summary** tab.

   These figures are counted directly from your records and are available whether or not AI is configured.

   *Where:* AI Assistance → Workforce summary<br>
   *You should see:* Headcount, attendance, leave, compliance, training, evaluation and recruitment figures appear.

2. **Generate a written summary (optional).** Select **Generate summary** to have the figures read and summarised.

   *Where:* Workforce summary → Generate summary<br>
   *You should see:* A written summary appears, separating what the data shows from what may be worth reviewing.

3. **Ask the assistant.** Switch to the **Assistant** tab and ask an organisation-wide question, for example "Who has no imported attendance record today?" or "Chart training completion by unit".

   *Where:* AI Assistance → Assistant<br>
   *You should see:* The answer lists the figures, with a chart where it helps and links to the pages to act on.

4. **Decide in the module.** Open the linked module (Leave Requests, Compliance, Daily Monitoring…) and make any decision there.

   *Important:* The assistant only presents facts. It never approves, rejects, hires, finalizes or changes a record, and it does not rate or rank individual people.

   *Where:* The linked module<br>
   *You should see:* Every decision is made by HR on the actual records.


**What happens next:** Each question, the lookups the assistant made and whose records it read are logged for auditing.

**If something goes wrong**

- *Generate summary is greyed out.* — AI is not configured on this server. The figures remain accurate; only the written summary needs AI.
- *Attendance shows many days with no record.* — That means attendance has not been imported for those days yet. It is not absence. Import the latest biometric export from Daily Monitoring → Import.

**Tips**

- Compliance "expiring within 30 days" is a plain date check; "Expiring soon" uses each requirement's own reminder window.
- Medical HR notes and confidential psychological notes are never sent to the AI, even for HR.

</details>

<details>
<summary><b>How to Create a Job Opening with AI Assistance</b> &nbsp;<sub>HR</sub></summary>


Let the assistant write a complete job opening — description, responsibilities, qualifications, required documents and dates — for you to check and publish.


**Before you start**

- You are signed in as HR Personnel.
- The position exists under Job Roles.


**Steps**

1. **Ask for the opening.** In **AI Assistance**, type what you need, for example "Prepare a job opening for 2 Clinic Staff, at least 10 years of experience, closing December 15".

   Anything you leave out gets a sensible default — 1 vacancy, Regular, opening today and closing 30 days later — and the assistant says which values it assumed.

   *Where:* AI Assistance → question box<br>
   *You should see:* The answer shows a **job opening card** with every field, marked **Not published yet**.

2. **Review the breakdown.** Read the title, role, unit, employment type, vacancies, dates, description, responsibilities, qualifications and required documents. To change something, ask in the chat ("make it 3 vacancies") — the assistant prepares a new card.

   *Where:* Answer → job opening card<br>
   *You should see:* The card shows exactly what will appear on the Careers page.

3. **Publish it, or edit it in the form first.** Select **Publish job opening** to post it now, or **Edit in the form first** to open the Job Openings form already filled in.

   *Important:* Nothing is posted until you press Publish. The assistant itself never publishes.

   *Note:* Only an **HR Officer** or **Sister** publishes to the Careers page. When an HR Assistant presses Publish, the opening is saved as a **draft** in Job Openings for an HR Officer to publish.

   *Where:* Job opening card → Publish job opening<br>
   *You should see:* The card changes to **Published · JO-…**, with buttons to open the job opening and its Careers page.

4. **Check it on the Careers page.** Select **View on the Careers page** to see it as applicants will.

   *Where:* Job opening card → View on the Careers page<br>
   *You should see:* The vacancy is listed on the public Careers page and accepts applications until its closing date.


**What happens next:** The opening is created and published through Job Openings like any other, and recorded in the Audit Logs under your name.

**If something goes wrong**

- *The assistant says the role does not exist.* — Add the position under Job Roles first, or pick the closest existing role.
- *The card says "Saved as draft".* — Your account can create job openings but not publish them. An HR Officer publishes it from Recruitment → Job Openings.

**Tips**

- Ask "Compare the applicants for this opening" later to see the applicants side by side.

</details>

<details>
<summary><b>How to Compare Applicants with AI Assistance</b> &nbsp;<sub>HR</sub></summary>


Lay the applicants of one opening next to each other — reported experience, documents submitted, stage and interviews — so HR can choose.


**Before you start**

- You are signed in as HR Personnel.


**Steps**

1. **Ask for the comparison.** Type "Compare the applicants for the Clinic Staff opening". Without an opening named, the assistant lists the openings and asks which one.

   *Where:* AI Assistance → question box<br>
   *You should see:* A table of the applicants with their reported experience, documents, stage and interviews, and the opening's qualifications.

2. **Open an application.** Select the button under the answer for the applicant you want to look at.

   *Where:* Answer → applicant button<br>
   *You should see:* The applicant's record opens in Recruitment → Applicants.

3. **Decide yourself.** Review the documents and interviews in the application, then move the applicant forward there.

   *Important:* The assistant never ranks, scores or recommends applicants, and never reads résumés or interview notes. The experience shown is what the applicant typed on the Careers form, not verified.

   *Where:* Recruitment → Applicants<br>
   *You should see:* HR makes the hiring decision on the actual records.


**What happens next:** The question and the lookups made are logged for auditing.

**If something goes wrong**

- *Reported experience says "not given".* — The applicant left the optional experience field blank on the Careers form.

</details>

<details>
<summary><b>How to Export an AI Answer to PDF or Excel</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Keep or share what the assistant showed you — its text, charts and the figures behind them.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Choose the answer.** Find the answer in the chat. Under it, next to **Export:**, select **PDF** or **Excel**. On the **Workforce summary** tab, use **Export PDF** or **Export Excel** above the AI summary.

   *Where:* Answer → Export: PDF / Excel<br>
   *You should see:* The file downloads.

2. **Open the file.** The **PDF** has the date and time it was exported, the answer, each chart with its data table, the links and an "AI-generated" note. The **Excel** workbook has the answer on the first sheet and every table and chart's figures on their own sheets. The question you typed is not included.

   *Where:* Downloads<br>
   *You should see:* You have exactly what the assistant showed, with the numbers ready to work with.


**What happens next:** Nothing changes in HRISense; the export is a copy of the stored answer.

**If something goes wrong**

- *There is no Export button under an answer.* — Refusals and errors cannot be exported — only real answers. Ask again, then export.

**Tips**

- Check important figures on the HRISense page the answer links to before you share them.

</details>


---

## Audit Logs

Every consequential action is recorded: who did what, to which record, and when. HR reviews them by area
(Employees, Attendance & Schedules, Leave, Training & Compliance, Recruitment and more), with search and
filters. Sign-ins and other security events are kept apart under **Security & Authentication**.

<p align="center"><img src="docs/readme/hr-audit.webp" alt="Audit Logs" width="100%"><br><sub>Audit Logs</sub></p>

#### Step by step (1 guides)

<details>
<summary><b>How to Review the Audit Logs</b> &nbsp;<sub>HR</sub></summary>


Find out who changed what in HRISense, to which record, and when — for a query, a complaint or an audit.


**Before you start**

- You are signed in as HR Personnel.


**Steps**

1. **Open Audit Logs.** Select **Audit Logs** in the menu on the left.

   This page is available to HR Personnel only. It opens on **All Changes**: what was created, updated, approved, archived and so on, newest first.

   *Where:* Left menu → Audit Logs<br>
   *You should see:* Recent changes are listed as plain sentences, newest first.

2. **Choose a tab.** Select a tab to see one area — for example **Leave**, **Employees** or **Attendance & Schedules**. Sign-ins, sign-outs, failed sign-ins and password or account changes are under **Security & Authentication**.

   Sign-in activity is kept apart so it does not bury the changes HR usually needs.

   *Where:* Audit Logs → tabs<br>
   *You should see:* The list shows only that area; each tab shows how many events match.

3. **Narrow the list.** Search for a person, an action (for example *approved*) or a record title, and use the filters: **Module**, **Action type**, **Performed by**, **Target / record**, **Result** and the **From / To** dates. On a phone, select **Filters**.

   *Where:* Audit Logs → search and filters<br>
   *You should see:* Only matching entries remain; the filters in use are shown as chips you can remove.

4. **Open the detail.** Select an entry to see who did it, when, the module, the action, the person and record it concerned, and the before and after values it recorded.

   *Note:* Only what the entry actually recorded is shown. Passwords, tokens and confidential notes are never shown, ID numbers show only that they changed, and medical and psychological entries never show their contents.

   *Where:* Audit Logs → entry detail<br>
   *You should see:* The detail panel opens with the safe information only.


**What happens next:** A single employee's history is also available on the **Timeline** tab of their 201 profile.

**If something goes wrong**

- *I cannot find an action I know happened.* — Check you are on the right tab (sign-ins are under Security & Authentication), widen the dates and select **Clear all**, then search again.
- *An entry does not show the old value.* — Only values the entry recorded are shown. Some actions record just what was done, and sensitive fields never show their values.

**Tips**

- The Timeline tab is quicker when your question is about one employee.

</details>


---

## Settings and Help Center

- **Settings**: a link to your profile, changing your password, light or dark appearance, showing or hiding the HRISense buddy, and a link to your notifications. HR also records the **HR Office Contact** there, the only contact the AI gives staff.
- **Help Center**: 94 step-by-step guides. Each reader sees only the guides for their role, can search them, and can print any guide. Many pages have a **Help** button that opens the guide for that page.

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/hr-settings.webp" alt="Settings"><br><sub>Settings</sub></td>
<td width="50%" valign="top"><img src="docs/readme/hr-help-center.webp" alt="Help Center"><br><sub>Help Center</sub></td>
</tr>
</table>

#### Step by step (2 guides)

<details>
<summary><b>How to Use Settings</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Manage the few things about HRISense that are yours to control.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open Settings.** Select **Settings** in the menu, or in the profile menu at the top right.

   *Where:* Left menu → Settings<br>
   *You should see:* Five cards appear: My Profile, Security, Appearance, HRISense buddy and Notifications. HR also sees HR Office Contact.

2. **My Profile and Security.** Under **My Profile**, select **Open** to go to your own record. Under **Security**, select **Change password**.

   *Where:* Settings → My Profile / Security<br>
   *You should see:* Your profile opens, or the password form appears.

3. **Appearance and the HRISense buddy.** Choose light or dark under **Appearance**. Under **HRISense buddy**, choose **Show buddy** or **Hide buddy** for the little AI helper at the edge of the screen.

   *Note:* Both choices are remembered on this device only.

   *Where:* Settings → Appearance / HRISense buddy<br>
   *You should see:* HRISense changes straight away.

4. **Notifications.** The **Notifications** card opens your notification list.

   *Where:* Settings → Notifications<br>
   *You should see:* Your notifications open.


**What happens next:** Your choices stay on this device the next time you sign in here.

**If something goes wrong**

- *Staff need a way to reach HR.* — HR fills in **HR Office Contact** in Settings with the office phone, email and location. AI Assistance gives staff only these details, so HR staff's own numbers and emails stay private.
- *I want to change my name or contact details here.* — Use **My Profile** → **Edit My Profile** for your phone numbers, addresses and emergency contacts. Everything else is kept by HR.
- *My dark mode choice did not follow me to another computer.* — The choice is stored on the device where you set it.

**Tips**

- HRISense notifies you in the app; there are no email preferences to set.

</details>

<details>
<summary><b>How to Find and Print a Guide</b> &nbsp;<sub>HR · Supervisor · Employee</sub></summary>


Find written instructions for anything you can do in HRISense.


**Before you start**

- You are signed in to HRISense.


**Steps**

1. **Open the Help Center.** Select **Help Center** in the menu on the left. Many pages also have a small help link that opens the guide for that page.

   *Where:* Left menu → Help Center<br>
   *You should see:* The Help Center opens with a search box, topic filters, the common tasks, and the guides grouped by category.

2. **Search.** Type what you are trying to do, such as "file leave" or "reset password".

   You only see guides for the parts of HRISense your account can use, so nothing you find will be about a page you cannot open.

   *Where:* Help Center → search<br>
   *You should see:* Matching guides are listed.

3. **Browse by topic.** If you would rather browse, select a topic above the guides, such as **Time & Attendance** — the topics follow the groups in the left menu. Each category shows its first few guides; select **Show all** to see the rest.

   *Where:* Help Center → topic → Show all<br>
   *You should see:* Only the categories in that topic are shown, each with its guides listed. Select **All topics** to see everything again.

4. **Read and print.** Open a guide and follow the steps. Select **Open …** (for example **Open Leave Requests**) to go straight to the page it describes, **Copy Link** to share it, or **Print Guide** to print it or save it as a PDF.

   *Where:* Guide → Print Guide<br>
   *You should see:* The printed copy contains the steps without the surrounding navigation.


**What happens next:** Each guide ends with related guides, so you can follow a workflow from one to the next.

**If something goes wrong**

- *A guide says it is not available for my account.* — It covers something only another role can do. Ask HR Personnel if you think you should have access.
- *My search finds nothing.* — Try fewer words, or browse by topic instead.

**Tips**

- A printed guide is useful at a workstation where staff are learning a new task.

</details>


---

## Security and privacy

- **The server decides.** Every permission is checked by the API on every request. Hiding a button is a convenience, not the protection, and changing a URL or an ID never reaches a record the screen would not show.
- **Least privilege.** Employees see their own records. Supervisors see only the work view of their direct reports: no personal details, birth dates or employee numbers. HR sees everyone.
- **Nothing is destroyed.** Employees are archived, not deleted, and their history is kept.
- **Everything important is audited**, including AI questions that read another person's records.
- **Sensitive notes stay with HR.** HR's medical notes and confidential psychological notes never leave HR, not even to AI Assistance.
- **Sign-in protection**: hashed passwords, short-lived access tokens, rate limits on every kind of request, a per-browser wrong-password lock, and a CAPTCHA.
- **Nothing is inferred** that the data does not say. For example, a missing attendance record is shown as *No imported record*, never as *Absent*.

---

## Running HRISense

```bash
npm install          # installs the web app, the API and the shared package
npm run dev          # starts the web app and the API together
npm run typecheck    # type-checks every workspace
npm test --workspace=apps/api   # runs the API's automated tests
```

How to set up the database, the demo data and the hosted website is in
[`docs/DEVELOPMENT_SETUP.md`](docs/DEVELOPMENT_SETUP.md).

---

## Documentation

| Document | What it covers |
|---|---|
| [`docs/HRISENSE_SYSTEM_REFERENCE.md`](docs/HRISENSE_SYSTEM_REFERENCE.md) | Everything HRISense does: every module, screen, button, rule and permission |
| [`docs/HRISENSE_AI_ARCHITECTURE.md`](docs/HRISENSE_AI_ARCHITECTURE.md) | How AI Assistance works and is kept safe |
| [`docs/DEVELOPMENT_SETUP.md`](docs/DEVELOPMENT_SETUP.md) | Installing, running and hosting HRISense |
| [`apps/api/prisma/demo/README.md`](apps/api/prisma/demo/README.md) | The demo data and the demo accounts |

---

## The team

HSJ HRISense was designed and built for Hospicio de San Jose by:

| | Role |
|---|---|
| **Earl Angelo Roldan** | Lead developer, DevOps and security, Scrum Master |
| **Enzo Benedict Rosales** | UI/UX design |
| **Maria Cielo Salazar** | Documentation and quality assurance |
