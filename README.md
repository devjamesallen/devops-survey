# DevOps Skills Self-Assessment

A single-page survey for onboarding new DevOps team members. Collects self-rated skill levels and open-ended responses across 19 categories, then emails the results via [EmailJS](https://www.emailjs.com).

## Setup

### 1. Deploy to GitHub Pages

Push this repo to GitHub, then go to **Settings → Pages → Source** and select the `main` branch. Your survey will be live at `https://<your-username>.github.io/devops-skills-survey/`.

### 2. Configure EmailJS (free tier — 200 emails/month)

1. Create a free account at [emailjs.com](https://www.emailjs.com)
2. **Add an Email Service** — connect your Gmail (or other provider) and copy the **Service ID**
3. **Create an Email Template** with these variables:

   ```
   Subject: {{subject}}

   DevOps Skills Assessment submitted by {{from_name}}

   {{results}}
   ```

4. Copy your **Template ID**
5. Go to **Account → General** and copy your **Public Key**
6. Open `index.html` and replace the three placeholder values near the top of the `<script>` block:

   ```js
   const EMAILJS_PUBLIC_KEY  = 'YOUR_PUBLIC_KEY';
   const EMAILJS_SERVICE_ID  = 'YOUR_SERVICE_ID';
   const EMAILJS_TEMPLATE_ID = 'YOUR_TEMPLATE_ID';
   ```

### 3. Test

Open `index.html` in a browser, fill out a few fields, and hit **Submit**. You should receive the results in your inbox.

## What's in the survey

| # | Section | Type |
|---|---------|------|
| 1 | Command Line & Linux | 3 scales + 1 open |
| 2 | Scripting & Automation | 3 scales + 1 open |
| 3 | Version Control | 3 scales + 1 open |
| 4 | CI/CD & Build Pipelines | 2 scales + 1 open |
| 5 | Containers | 3 scales |
| 6 | Infrastructure & Configuration | 2 scales + 1 open |
| 7 | Monitoring & Observability | 2 scales |
| 8 | Cluster Computing | 2 scales |
| 9 | Networking & Security | 2 scales |
| 10 | Orchestration | 1 scale + 1 open |
| 11 | Documentation & Process | 2 scales |
| 12 | Current Role | 1 open |
| 13 | Mission & Purpose | 2 open |
| 14 | Mentoring Style | 1 scale |
| 15 | Simulation Environments | 1 scale + 1 open |
| 16 | Local LLMs & AI Tools | 2 scales |
| 17 | Organizational Access | 2 open |
| 18 | How You Work Best | 3 open |
| 19 | Goals | 2 open |
