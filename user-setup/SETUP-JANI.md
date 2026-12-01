# Setup checklist — Jani's job search

This is a candidate-specific configuration for the AutoJob desktop application. It is not a hosted 24/7 service.

## 1. Install and run
1. Use the official Windows installer from the [AutoJob releases page](https://github.com/feritzcan2/AutoJob/releases/latest).
2. Install Node/AI CLI only if building from source; the packaged desktop app is the simpler route.
3. Open AutoJob and create a new Job Search workspace.
4. Upload the latest CV locally in AutoJob. Keep the PDF out of this public GitHub repository.
5. Select an AI assistant provider supported by AutoJob (Claude Code, Codex CLI, or OpenCode) and authenticate through that provider's own sign-in flow. AI usage may be subject to that provider's plan/limits.
6. Open AutoJob's managed Chrome and sign in to LinkedIn and Indeed yourself. Do not paste passwords, cookies, or one-time codes into chat or GitHub.
7. Add the target preferences and rules from `jani-job-profile.yaml` and `JANI-AUTOMATION-INSTRUCTIONS.md`.
8. Enable the LinkedIn and Indeed sources and add the supported remote sources. Use Karachi, Pakistan for local searches; remote searches must accept Pakistan-based applicants.
9. Review the profile conflicts before enabling automatic submission.

## 2. Before automatic applications
The CV's numeric experience summary and the listed role dates do not agree. The CV also lists Resolute Digital as current while earlier user context said unemployed. Keep applications paused when forms require either disputed fact.

No salary expectation, salary floor, work authorization, notice period, earliest start date, or language levels are supplied in the CV. Never invent these values. Applications requiring them must be held for the user's answer.

## 3. What AutoJob can do
- Search LinkedIn, Indeed, employer career pages, Workable, FreeHire, Himalayas, We Work Remotely and other supported sources.
- Score vacancies against the CV and saved rules.
- Prepare role-specific cover letters and application answers.
- Submit through supported application forms when automatic mode is enabled and all required facts are verified.
- Track application outcomes in its desktop workspace.
- Prepare recruiter messages for review.

## 4. What it does not provide by itself
- It is a desktop application, not a cloud-hosted mobile dashboard. Scheduled scans require AutoJob and the computer to remain running.
- It does not guarantee 24/7 execution on free hosting.
- CAPTCHA, MFA, 2FA and identity verification remain manual; never bypass them.
- Its documented notifications include Telegram. This configuration does not promise ordinary personal WhatsApp notifications.
- Gmail reply monitoring, automatic interview-reply classification, a PWA dashboard, and company-specific interview research are separate integrations/development work and are not configured by these profile files.
- LinkedIn/Indeed sign-in is done by the user in the managed browser. Do not store credentials in this repository.

## 5. Privacy
This repository is public. The configuration deliberately excludes the candidate's email, phone number, and CV file. Keep those details in AutoJob's local profile and document store. Never commit API keys, passwords, browser cookies, OAuth tokens, or personal documents.
