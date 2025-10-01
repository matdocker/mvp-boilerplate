# 📋 MVP Checklist (Repeatable System – Detailed)

This checklist ensures every project follows the same repeatable process before being called “MVP ready.”  
Keep this in your repo (`docs/mvp-checklist.md`) and duplicate it into Notion for tracking progress.

---

## 1. Idea & Validation
- [ ] **Complete Lean Canvas** in Notion (Problem, Customer Segments, UVP, Solution, Channels, Revenue, Costs, Metrics, Advantage).
- [ ] **Competitor scan:** list at least 3–5 competing products and note:
  - Target audience
  - Pricing
  - Weaknesses you can exploit
- [ ] **User interviews:** talk to at least 3 potential users/customers. Capture:
  - Their current solution/workaround
  - Pain points
  - Reaction to your proposed MVP
- [ ] **Define MVP success metric:** e.g.
  - “10 beta users signed up”
  - “3 customers finish a task with MVP”
  - “50% retention after week 1”
- [ ] Decide “Go / No-Go” → If weak signals, pivot before building.

---

## 2. Technical Setup
- [ ] **Clone boilerplate repo** and rename project folder.
- [ ] **Update `README.md`:**
  - One-liner project description
  - Tech stack (frontend, backend, infra)
  - Setup steps (`git clone`, `npm install`, etc.)
- [ ] **Create initial system diagram** in `/docs` (use Excalidraw/Mermaid/Figma).
- [ ] **Write one Architecture Decision Record (ADR):**
  - Example: “Why React over Vue” or “Why PostgreSQL over MongoDB”
- [ ] **Set up version control:**
  - Create GitHub repo
  - Push initial commit
  - Enable Issues/Projects for tracking

---

## 3. Build MVP
- [ ] **Define core user flow** (the “must-have” — e.g., signup → create item → share).
- [ ] **Implement minimum viable features only:**
  - Just enough to prove the solution works
- [ ] **Add basic error handling & logging:**
  - Console logs / simple monitoring
- [ ] **Write minimal tests:**
  - At least one unit test for core function
  - One smoke test for deployment
- [ ] **Deploy MVP:**
  - Local Docker or cloud (Vercel, Railway, Heroku, Netlify, etc.)
  - Share a working demo URL

---

## 4. Documentation
- [ ] **Fill in One-Pager** (Problem → Solution → Demo → Market → Why Now).
- [ ] **Create demo video (90–120 sec):**
  - Intro: problem & solution
  - Walkthrough: core flow
  - Closing: call to action
- [ ] **Update Notion Vault row**:
  - Attach repo link
  - Attach demo link
  - Attach pitch deck link
- [ ] **Add screenshots/wireframes** to `/docs` for visual reference.

---

## 5. Feedback & Iteration
- [ ] **Run pilot test** with at least 3 users/testers.
- [ ] **Record feedback** in Notion Feedback Log:
  - Date
  - User/Source
  - Feedback
  - Next action
- [ ] **Analyze feedback:**
  - Identify top 3 recurring issues/pain points
  - Decide priority for fixes
- [ ] **Decision point:** Choose path
  - Iterate (fix + improve)
  - Launch (market it wider)
  - Archive (record learnings, move on)

---

## 6. Investor-Ready Packaging
- [ ] **Pitch deck updates:**
  - Add MVP screenshots and demo flow
  - Include market validation and early feedback
- [ ] **Polish One-Pager:**
  - Make it concise and clear (max 1 page)
  - Include problem, solution, demo link
- [ ] **Demo video link stored** in Notion Vault and README.
- [ ] **Set Notion status → “MVP Ready.”**
- [ ] Export a clean **Investor Pack:**
  - One-Pager (PDF)
  - Pitch Deck
  - Demo video link
  - Repo link

---

✅ **At the end of this checklist, you’ll have:**
- A working MVP (deployed + demo link)  
- A complete Notion package (Lean Canvas, One-Pager, Feedback Log)  
- A GitHub repo with clear docs, ADRs, and code  
- An investor-ready pack (Deck + Demo + Links)  
