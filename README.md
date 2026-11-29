# Intern English

A personal business-English trainer for your phone, based on scenes from *The Intern* (2015).

## What's inside
- **8 scenes × 6 activities**: New Words · Business Expressions · Grammar Check · Listen & Shadow · Role-play · Writing Task
- **Speaking**: role-play by voice (speech recognition) with scoring, plus shadowing with word-by-word feedback
- **Reading/Writing**: emails, Slack messages, investor updates and incident reports, auto-checked for target phrases and grammar
- **Email Doctor**: a grammar checker for the mistakes Korean speakers make most often (discuss about, send until Friday, informations, a/an, look forward to hear …)
- **Mistake review**: every wrong answer goes to a spaced-repetition notebook (now → 1 day → 3 days → 7 days), plus a weekly mistake report
- **Fun stuff**: XP, a level ladder (Intern → Founder), streaks, badges, combos, confetti, and a 60-second "Jules Standard Time" speed round

## Put it on GitHub Pages (free)
1. Create a new repository on GitHub, e.g. `intern-english`.
2. Upload these 5 files to the repo root: `index.html`, `manifest.webmanifest`, `icon.svg`, `sw.js`, `README.md`.
3. Go to **Settings → Pages**. Under **Source**, choose **Deploy from a branch**, then branch **main** and folder **/(root)**. Click **Save**.
4. After about a minute, your app is live at `https://<your-username>.github.io/intern-english/`.
5. On your phone, open that link and choose **Add to Home Screen** to use it like an app (it also works offline).

> **About privacy:** free GitHub Pages requires a **public** repository, so anyone with the link could open the app. Your progress and answers are **never uploaded**. They're stored only in your phone's browser (localStorage). The page is set to `noindex` so search engines don't list it. Don't upload the original script PDFs to the repo.

## Tips
- Use **Chrome on Android** or **Safari on iPhone** for the microphone. On the first use, allow mic access.
- Move your progress to another device: **Me → Export backup**, then **Import** on the new device.
- Want more scenes? All lessons are in the `window.UNITS = [...]` block near the top of the main `<script>` in `index.html`. Copy one scene object and edit it.