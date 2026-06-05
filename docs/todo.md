# Grocery Assistant — Roadmap

## Phase 1 — Basic Automation (current focus)

Core loop: scheduled trigger → talk to stakeholders via email → assemble & send final list.

- [x] GA-0001 Repo skeleton — CI/CD, Claude config, `.gitignore`, `pyproject.toml`, READMEs
- [ ] GA-0002 Infra setup — Google Cloud project, APIs, service account, Drive files, Cloud Scheduler job
- [ ] GA-0003 CI/CD finalization — deploy Cloud Functions to Google Cloud from GitHub Actions
- [ ] GA-0004 Business logic — load product catalog from Drive JSON and assemble a static shopping list on schedule
- [ ] GA-0005 Gmail integration — send the final list to a shared group email thread
- [ ] GA-0006 LLM client + Gemini integration (free tier) — conversational step: email each stakeholder, collect replies, extract quantity changes / skips / new products
- [ ] GA-0007 End-to-end testing — full weekly cycle with real accounts

---

## Phase 2 — Meals Addition (future)

- Meals library stored in `shopping_config.json` — each meal maps to a list of products with quantities
- Ask stakeholders for planned meals for the week
- Merge base catalog (Phase 1 logic) with meal-derived ingredients into the final list

---

## Phase 3 — Automatic Ordering (future)

- Integrate with a grocery store API to place the order automatically
- If a product is unavailable, find similar alternatives and ask stakeholders to pick a replacement or skip