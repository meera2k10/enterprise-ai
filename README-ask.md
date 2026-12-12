# Ask my resume: a page for your GitHub Pages portfolio

This adds a new page, ask.html, to your existing portfolio repo (meera2k10/enterprise-ai), next to
ai-agents.html and concierge.html. No Streamlit is needed. It works as soon as it is uploaded.

## What the page does
- Recruiters ask questions; answers come only from your resume facts and show "Facts used" under each answer.
- Knowledge graph tab: you in the centre, linked to roles, achievements, skills, GGU projects, education and
  certifications. The facts behind the latest answer turn gold. Click any box to read its fact.
- Guardrails: sexual, adult, abusive or harassing questions are removed (never shown), the chat closes and that
  browser is blocked for 24 hours. Personal questions (age, marriage, family, religion, health, salary, address,
  phone) get a polite "please contact Meera" reply. Three attempts to break the rules also close the chat.
- Date of birth and phone number are not on the page.

## Two modes
1. Resume-only mode (default, no key, free): the page finds the best-matching resume facts and quotes them.
   Nothing can be invented, and there is no API key to protect.
2. AI mode (optional): natural answers from Groq. A GitHub Pages site is public, so a Groq key placed in the
   page could be copied by anyone. The key therefore lives in a small free Cloudflare Worker (worker.js),
   which also re-checks every question with the same guardrails plus Groq's safety model.

## Upload (resume-only mode)
1. Open github.com/meera2k10/enterprise-ai.
2. Add file > Upload files, drag in ask.html, Commit changes.
3. After about a minute, open https://meera2k10.github.io/enterprise-ai/ask.html
4. Optional: add a menu link in index.html. In the nav-links block, after the Concierge Apps link, add:
   <a href="./ask.html">Ask my resume</a>

Do not upload worker.js or this README to the portfolio repo; they are only for AI mode.

## Turn on AI mode (optional, about 10 minutes)
1. Sign up free at dash.cloudflare.com, then Workers & Pages > Create > Create Worker, name it e.g. ask-resume, Deploy.
2. Edit code: replace everything with the contents of worker.js, then Deploy.
3. Settings > Variables and Secrets > Add, type Secret, name GROQ_API_KEY, value: your Groq key. Save.
4. Copy the Worker address, e.g. https://ask-resume.yourname.workers.dev
5. In ask.html, find  const AI_PROXY_URL = "";  and put the address between the quotes. Upload ask.html again.
The Worker only accepts requests from https://meera2k10.github.io. If the AI service is down, the page falls back
to resume-only answers.

## Updating the resume facts
The facts are built from resume_kb.py in the Streamlit folder (F:\Claude\Resume QA agent\GitHub upload).
Ask Claude to rebuild ask.html and worker.js after you change it.
