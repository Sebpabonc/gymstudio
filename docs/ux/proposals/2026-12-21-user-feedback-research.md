# What lifters say about workout and AI-trainer apps, and what it means for growing GymStudio

- **Date:** 2026-12-21 · **Author:** UXer · **Status:** research proposal, **needs PO approval** before anything becomes an Issue
- **Trigger:** Sebas asked to "read all the feedback people leave in different forums" to learn how to scale GymStudio beyond one active user (3 accounts today).
- **Scope:** public feedback from roughly mid-2025 to December 2026 on Hevy, Strong, Fitbod, JEFIT, Alpha Progression, Boostcamp, JuggernautAI, Liftin' and 2026 AI coaching apps. Pricing and churn data. A comparison with GymStudio as it is on `main` today (commit `028d33d`, build 14).
- **Role boundaries:** nothing here changes code, content or data. Fitness items (program templates, progression) go to the PT. Import/export, pricing, AI cost and sync go to the Tech Lead. Priorities and price go to the PO.

---

## 0. How to read this

### Evidence labels

| Label | Meaning |
|---|---|
| **Many** | The same point appears in 3 or more independent sources (different publishers, or app-store reviews by different people) |
| **Some** | 2 independent sources |
| **One** | A single source or a single reviewer. Treat as an anecdote |
| **Strong / Moderate / Practical** (section 5 only) | Strength of the case for a product move. Strong = many independent sources plus hard data. Moderate = consistent but mostly secondary sources. Practical = sound reasoning from our own product facts, little outside proof |

### Limits, said plainly

- **Reddit could not be read directly.** Both the search tool and the fetch tool refuse `reddit.com` for automated clients. Everything labelled "Reddit" below comes from **secondary syntheses of Reddit threads**. Three of them were published by **competing apps** (Cora, GymAdapt, FitCraft); each one is flagged where used. Cora calls its quotes "paraphrased composites", not real posts. No Reddit quote appears in this document.
- **App Store review pages** show only about 10 reviews each, often old (Strong's visible set runs 2019–2023). They show themes, not frequency. Fitbod's first fetch returned HTTP 429; the retry worked.
- **Hevy's own October 2026 update page** returned HTTP 403. Its content is known only through a search-engine summary (marked).
- **Many review sites are affiliate or competitor blogs** with conflicting prices. Where prices disagree, the official page or the App Store is preferred and the conflict is noted.
- **The live app was not re-walked for this report.** The GymStudio comparison uses the source on `main`, `AGENTS.md`, the Fitbod review of 2026-11-01 (which included an on-device session) and the commit log since then.

---

## 1. Top recurring loves and pains

### 1.1 What people love (ranked by how often it appears)

| # | Love | How often | Sources | What it means for GymStudio |
|---|---|---|---|---|
| L1 | **Fast, low-friction set logging.** Strong is the default in strength subs mainly for speed; Hevy for being a fast, clean logbook | Many | Cora synthesis (competitor, Mar–May 2026) [1]; GymAdapt (competitor, Oct 2026) [2]; FitCraft (competitor, Aug 2026) [3]; Strong App Store reviews 2019–2022 [5] | Our 3-tap logging (Big Done, in-row editing #470) is the core asset. Protect it in every new feature |
| L2 | **A generous free tier with no ads.** Hevy's free logging is unlimited with no ads; Reddit advice is "start free, upgrade only when a limit bites" | Many | Cora [1]; FitCraft [3]; Hevy App Store reviews 2025 [4]; SensAI Hevy review 2026 [9] | Being free today is a real draw, not just a launch tactic |
| L3 | **Free, proven, coach-built programs** (Boostcamp: GZCLP, 5/3/1, nSuns) | Many | Cora [1]; GymAdapt [2]; FitCraft [3]; Fortune Boostcamp review 2026 [12] | People want a plan they trust. We have one PT-built plan path; we need a few more starter programs |
| L4 | **Exercise demo videos**, especially for beginners | Many | Hevy App Store review 06/2025 [4]; Fitbod App Store reviews 2022–2024 [6]; GarageGymReviews Fitbod, Sep 2026 [7]; FitnessDrum on Alpha Progression 2026 [13] | Our 19 technique clips (#467, #466) match this. Coverage of the full plan matters more than polish |
| L5 | **The app tells me what to lift next** (auto progression) | Some to Many | Alpha Progression official listing [14]; Liftin' App Store editorial [15]; Hevy Trainer help page (Pro feature, 2026) [16]; JuggernautAI reviews [17] | Our trainer engine already does this, with a reason. That reason is rarer than the number |
| L6 | **Good progress charts and muscle analytics** | Some | Hevy App Store reviews 2024–2025 [4]; Cora (weak charts listed as a switch reason) [1] | Our simplified Progress (#454, #462) fits; keep it glanceable |
| L7 | **Supersets, rest timer, Apple Watch logging** | Some | Strong App Store reviews 2019–2022 [5]; Hevy App Store review 02/2025 [4] | We have supersets and a rest timer with Live Activity. No Watch |

### 1.2 What people complain about (ranked by how often it appears)

| # | Pain | How often | Sources | What it means for GymStudio |
|---|---|---|---|---|
| P1 | **Paying (or being capped) for basic logging.** Strong's 3-routine free cap; "too expensive for a simple log"; Boostcamp moving once-free features to Premium; JEFIT's ads, where removing ads is the main reason to pay | Many | Cora [1]; Strong App Store and Play reviews (older) [5][18]; Boostcamp user review on JustUseApp [19]; JEFIT community posts and review sites [20] | Promise that logging and history stay free. Never take a free feature away later |
| P2 | **"AI" that randomises workouts or suggests odd loads.** Reddit is described as sceptical of apps that change sessions daily because progress becomes hard to see; Fitbod loads called "wildly off" for Olympic lifts; odd replacement exercises | Many | GymAdapt [2] and FitCraft [3] (both competitors); GarageGymReviews Fitbod, Sep 2026 [7]; SensAI / GhostFit Fitbod roundups 2026 [8]; our own on-device Fitbod session, 2026-10-31 (rear-delt replacement offered a Turkish get-up) | Our stable 6-week PT plan with a reason per weight is exactly the answer. Say it in the store listing |
| P3 | **Billing and cancellation problems** (trial converting to a charge, subscription still billing) | Some | PissedConsumer Fitbod complaints 2026, user-submitted and unverified [10]; Trustpilot JEFIT 2021 (old) [20]; RevenueCat 2025: health and fitness has "unusually high" refund rates [21] | If we charge, make trial end and cancel steps obvious. This is a trust lead we can own |
| P4 | **Sync, Watch and Health bugs; timers breaking after updates** | Some | Fitbod App Store reviews 2019, 2024, 09/2025 [6]; FitCraft summary [3]; JustUseApp Fitbod (out of sync) [11] | Reliability is a feature. Our offline-first design helps; any Health integration must be solid before it ships |
| P5 | **Rigid exercise database** (cannot merge, rename or delete; custom-exercise caps) | Some | Strong App Store review 10/2023 [5]; Hevy free tier caps custom exercises at 7 [9] | Our catalogue is PT-curated by design. Offer a clear "my exercise isn't here" path rather than a free-for-all |
| P6 | **Slow logging or a dated, cluttered UI** (a top switch reason; JEFIT seen as dated) | Some | Cora [1]; Brace AI / review sites on JEFIT [20] | Same lesson as L1, from the other side |
| P7 | **Social feed is polarising**: motivating for some, distracting for others | Some | Cora [1]; Hevy App Store review 09/2023 [4] | Do not build a feed now. A private share card is enough |
| P8 | **The app does not notice when you stop or when life changes** (injury, missed weeks) | One to Some | Fitbod App Store review 01/2025 (injury) [6]; FitCraft framing (competitor) [3] | Matches research on early abandonment (section 2.2). A "welcome back" path is cheap and rare |

---

## 2. Why people switch and churn; what they pay for

### 2.1 Why people switch apps

| Reason | How often | Sources |
|---|---|---|
| Logging feels slow | Many (named the most common reason by Cora) | Cora [1]; FitCraft [3] |
| Hit a free-tier limit (routines, chart history) | Many | Cora [1]; Hevy free caps: 4 routines, 3 months of graphs [9]; Strong 3 routines [2] |
| Charts too basic once experienced | Some | Cora [1] |
| Program model too rigid, or too random | Some | Cora [1]; GymAdapt [2] |
| Data spread across several apps that do not sync | One (Cora) | Cora [1] |
| Price or a paywall surprise | Many | see P1 |

**Switching cost is the workout history.** Hevy built a Strong CSV importer, and Strong's exports cannot be imported back into Strong [22][23]. Third parties also sell importers from Hevy and Strong (Arvo, Repko, Strength Journeys) [23]. Nobody switches lightly if they would lose a year of numbers.

**People already take their data to ChatGPT.** One Hevy reviewer (Oct 2026) praised exporting workouts to use with ChatGPT [4]. A search summary of Hevy's October 2026 update says Hevy now works inside ChatGPT, with more AI connectors to come, while its own Trainer is advertised as algorithmic, "no AI" [16][24] (page itself returned 403; one source).

**The 2026 AI-trainer market is crowded and unproven.** An App Store search returns a long run of near-identical "AI Personal Trainer" apps (Lifted, LFTR, LiftSetGo, Liftune and more) [15]. Product Hunt 2026 launches (Ray, MyTrainer, Gymex, NRStrength, RallyFit) mostly show few or no reviews; Ray was the most visible at 169 upvotes [25]. "AI" alone is not a reason to choose an app. Peer-reviewed expert ratings of plans written by general chatbots point the same way: reasonable in general, weak on individual detail, and different from one run to the next [27].

### 2.2 Churn in fitness apps generally

- A 2024 JMIR scoping review (18 studies, 525,824 participants) found a **median of 70% of users stop within 100 days**, mostly soon after install; physical-activity apps last somewhat longer [26].
- A 2021 survey found **losing interest** was the top reason for stopping (55.5% of those who stopped), ahead of poor engagement and difficulty of use [26].
- RevenueCat 2025 (75,000 apps): health and fitness converts **39.9% of trials to paid** at the median (68.3% for the top 10%), about **2x higher on iOS than Android**; **cheap annual plans keep up to 36% after a year vs 6.7% for high-priced monthly**; nearly 30% of annual plans are cancelled in month one; only 5% of health and fitness apps reach $10,000 total revenue in two years [21].

### 2.3 What people pay for, and typical prices (US, checked 2026-12-21)

| App | Model | Price | Source |
|---|---|---|---|
| Hevy | Free logging, Pro for limits and Trainer | $2.99/mo, $23.99/yr, $74.99 lifetime | SensAI 2026 [9] |
| Strong | Free with 3 routines, Pro | about $4.99/mo, $29.99/yr, $99.99 lifetime | Dr. Muscle review (date unclear) [18] |
| Boostcamp | Free programs, Pro analytics and exclusive programs | $14.99/mo, $59.99/yr, 7-day trial | Boostcamp's own page [12] |
| Alpha Progression | Free logging; progression and generated plans are Pro | $12.99/mo, $79.99/yr, 14-day trial on annual | Official site [14] |
| Fitbod | No free tier, 7-day trial | $15.99/mo, $95.99/yr (our on-device paywall showed $24.99/$149.99 on 2026-10-31) | GarageGymReviews, Sep 2026 [7]; Fitbod review 2026-11-01 |
| JEFIT | Free with ads, Elite | $6.99–12.99/mo, about $69.99/yr (sources conflict) | Review sites [20] |
| JuggernautAI | Paid only | $34.99/mo, $299–349.99/yr | SensAI / FitnessVolt comparisons 2026 [17] |

**Pattern (Many):** logging is free almost everywhere; people pay for **the plan and the progression brain** (Alpha Progression gates exactly that). Loggers sit at about $24–30 a year; plan-and-progression apps at $60–96; powerlifting AI coaches at about $300–350. This matches our draft pricing in `docs/marketing/2026-10-10-rollout-and-monetization.md` (§5: free logging; Pro test at $7.99/mo or $49.99/yr).

---

## 3. How GymStudio compares today

Based on `AGENTS.md`, `src/`, the Fitbod review (2026-11-01) and merges since then (#437–#477).

### 3.1 Where we are already strong (against what people ask for)

| What people want | GymStudio today | Evidence in repo |
|---|---|---|
| Fast logging (L1, P6) | 3 taps for a set; edit kg and reps in the row; supersets | `src/components/WorkoutPlan.tsx`, `SupersetLogger.tsx`, #470 |
| A trusted plan, not a random one (L3, P2) | PT-built 6-week blocks; personal plans built from PT templates and approved rules; AI changes kept only if rule-safe | `src/plans/`, `AGENTS.md` "Personal plans" |
| "What to lift next", with a reason (L5) | Trainer engine with invariants and PT-owned rules; explanations | `src/trainer/engine.ts`, `explain.ts`, `invariants.test.ts` |
| Free, no ads (L2, P1) | Free; no ads or tracking | `docs/governance/app-store/app-store-connect-answers.md` |
| Demo videos (L4) | 19 technique clips on the workout card | #466, #467 |
| Reliability, works without signal (P4) | Offline-first; account optional for logging | `docs/architecture/auth-and-sync.md` |
| Trust and privacy (P3) | AI only after consent; in-app account deletion; Sign in with Apple | `src/components/AiConsentPrompt.tsx`, #440, #441 |
| Spanish | In-app EN/ES toggle, PT-approved Spanish tips | `src/i18n/` |

### 3.2 Where we are weak (what would stop a second, third, tenth user)

| Gap | Why it matters (section) | State in repo |
|---|---|---|
| **No import of Strong/Hevy history, no export of ours** | History is the switching cost (2.1); export is also a trust signal | No import or export path found in `src/screens/ProfileScreen.tsx` / `ProfileDataSections.tsx` |
| **A guest cannot get a plan without an account** | Early abandonment (2.2); Fitbod also asks for an account first, so this is a chance to beat it | `src/i18n/sections/app.ts:99` "Sign in to create your plan" (see section 7) |
| **One person's program is the main content** | People want a choice of proven programs (L3) | Training blocks are the PO's private program (migration 028); templates exist in `docs/fitness/approved/templates/` |
| **No reminder or "welcome back" path** | Losing interest is the top reason to stop (2.2, P8) | No workout-day reminder found in `src/` (only rest alerts in `src/native/restAlerts.ts`) |
| **iPhone (TestFlight) and web only; no Watch, no Apple Health** | Watch logging is a love for Strong users (L7); Android users rely on the web app | `ios/` only; no HealthKit code |
| **Kilograms only** | Most US reviewers and sources speak in pounds | No pound unit found in `src/` |
| **No public price or "free forever" promise** | Paywall surprises drive switching (P1) | Pricing still a draft in the monetization doc |
| **No in-app feedback channel for beta users** | We cannot learn from users we do not hear | AI help + feedback button prototype is parked (memory note) |

---

## 4. Opportunity in one paragraph

Lifters say the same three things in many places: logging must be fast and free, the plan must be trustworthy and stable, and "AI" that reshuffles workouts is a turn-off. GymStudio already does the hard parts (fast logging, a PT plan that stays put, a reason for each number, privacy). What blocks growth is not the core experience; it is **getting in** (no import, no guest plan, one person's program) and **coming back** (no reminder, no welcome-back path). Those are mostly small or medium jobs.

---

## 5. Prioritised product moves (max 10)

Ranked by expected impact on getting from 1 to roughly 50–200 active users (the "wider beta" phase in the rollout doc), then by effort.

| # | Move | What the user sees (step by step) | Evidence | Impact | Effort | Depends on |
|---|---|---|---|---|---|---|
| 1 | **Bring your history in, take it out** | Profile → "Import from Strong or Hevy" → pick the CSV → preview "142 workouts, 31 exercises matched, 4 need a match" → match the 4 from PT catalogue suggestions → done; Progress shows the old history. Also "Export my data" (CSV) | **Moderate** (switch reasons [1]; Hevy and third parties built importers [22][23]; no direct Reddit) | High | M | TL (storage boundary, mapping to catalogue ids, never change ids), GOV (data inventory) |
| 2 | **Write the "free forever" promise down** | Store listing and Profile say: logging, history, videos and progress are free, always. If Pro comes later, it covers only the AI trainer layer, with trial-end reminder and one-tap cancel steps | **Strong** (P1 Many; RevenueCat retention and refund data [21]) | High | S | PO (price), GOV (terms) |
| 3 | **Start today without an account** | Open app → "Build my plan" → 6 first-run questions → today's workout, saved on the device → after the first finished workout, "Save to your account so you don't lose it" | **Moderate** (70% stop within 100 days, mostly early [26]; Fitbod gates the plan behind sign-up, seen on device 2026-11-01) | High | M | TL (guest plan in local storage, later merge; `GuestDataPrompt.tsx` already moves guest data) |
| 4 | **A small library of PT starter programs** | First run offers 3–4 named programs (for example full body 3 days, upper/lower 4 days, push/pull/legs) with who it is for; each a 6-week block | **Strong** (L3 Many [1][2][3][12]) | High | M | **PT** (programs at the strong-evidence standard), TL (templates already exist) |
| 5 | **Say "stable plan, AI explains" everywhere** | Store subtitle, screenshots and first-run copy lead with: the plan stays put for 6 weeks; every weight comes with a reason; AI never reshuffles your workout | **Moderate** (P2 Many, but most sources are competitors [2][3][7][8]) | Medium-High | S | Socialer, GOV (listing rules), PO |
| 6 | **Welcome-back and workout-day reminder** | Opt-in reminder on planned days ("Upper A today, about 50 min"). After 7+ days away: "Pick up where you left off" with lighter first session per PT rules, no streak reset | **Moderate** (losing interest 55.5% [26]; P8) | Medium-High | S–M | **PT** (return-to-training rule), TL (local notifications) |
| 7 | **In-app feedback plus a measured beta** | A "Tell us" button on Profile and after a finished workout (one question, optional text); 50–200 testers via TestFlight and web; track day-0 first workout, week-4 retention | **Practical** (rollout doc targets; we cannot learn from one user) | High (learning) | S | TL (where feedback is stored), GOV (privacy text) |
| 8 | **Pounds and real equipment steps** | Profile → Units: kg or lb; plate and dumbbell steps follow the chosen unit | **Practical** (US sources and reviews use lb; Fitbod allows per-exercise units) | Medium | M | **PT** (load steps in lb), TL (trainer engine invariants) |
| 9 | **Ask the AI about my training** | On Progress: "Ask about my last block" → grounded answer from your own history and the PT plan, with what data was used; plus an export format an outside assistant can read | **Practical** (users already take Hevy data to ChatGPT [4]; Hevy added a ChatGPT connector [24]) | Medium | M | TL (gateway, cost caps), guardrails in `docs/ux/README.md` |
| 10 | **Apple Health write, then Watch** | After finishing, the workout appears in Apple Health (time, strength workout). Watch later | **Moderate** (L7, P4 [5][6]) | Medium | M (Health), L (Watch) | TL, GOV (health data disclosure) |

### Impact / effort

```
            Low effort (S)            Medium (M)                     Large (L)
High     2 Free promise           1 Import/export
impact   5 Positioning            3 Start without account
         7 Feedback + beta        4 PT starter programs
Medium   6 Reminder/welcome back  8 Pounds                       10b Watch
                                  9 Ask the AI
                                  10a Apple Health
```

**Quick wins:** 2, 5, 7, then 6. **Bigger bets:** 1, 3, 4 (these unlock new users). **Later:** 8, 9, 10.

### What not to do (from the same feedback)

- Do not add a public social feed now (P7).
- Do not let AI regenerate workouts or loads outside PT rules (P2); keep "engine decides, AI explains".
- Do not gate logging, history or charts behind Pro, and never remove a free feature later (P1).
- Do not hide the trial end or the cancel path (P3).
- Do not market "AI Personal Trainer" as the main claim; the store is full of them (2.1).

---

## 6. Risks and how to measure success

| Risk | Mitigation |
|---|---|
| Import maps exercises wrongly and corrupts history or trainer loads | Preview and manual match before saving; imported entries never change catalogue ids; trainer invariants run on imported history (AI Trainer checklist) |
| Guest plans lost when a phone is wiped | Prompt to save after the first finished workout; explain plainly |
| Free promise limits future revenue | Draft Pro already targets only the AI layer; RevenueCat data favours cheap annual plans [21] |
| Positioning claims we cannot prove | Every claim checked by GOV and, for fitness, by the PT |

**Success measures for the wider beta (6 weeks):** share of new users who log a workout on day 0 (target 60%); week-4 retention at or above 30% (rollout doc); share of switchers who import history; feedback responses per active user; no rise in sync or load errors.

---

## 7. Web Interface Guidelines check

- **Source:** vendored `.claude/skills/web-design-guidelines/command.md`, from Vercel commit `4ecfb9fb8d1d3b7009674869b3aaee2f904042e1`. SHA-256 verified locally on 2026-12-21: `d246b026f4f29b5823a9cc857f9edf3d2507002e055e32040cadeaf3b38e0234`, matching `docs/governance/skill-checksums.json`. Treated as reference only.
- **Scope:** this is a research report, not a UI audit. I re-checked the findings from the 2026-11-01 audit on current `main` and looked at the one surface this report proposes to change. Not a compliance claim.

```text
src/i18n/sections/app.ts:99 - guest empty state ("Sign in to create your plan") states a requirement without the benefit or an alternative; relates to move 3 (Content & Copy, still open from 2026-11-01)
src/components/WorkoutPlan.tsx, SupersetLogger.tsx - pass: no autoFocus left in src/ (command.md:110 "autoFocus ... avoid on mobile"); fixed since 2026-11-01
src/screens/ProgressScreen.tsx - pass: no title= tooltips left (were the only carrier of values on 2026-11-01)
```

---

## 8. Decisions for the PO (plain English)

1. **Free promise:** may we say publicly that logging, history, videos and progress stay free forever, and that any paid plan would only add the AI trainer layer?
2. **Import first?** Should "bring your Strong or Hevy history" be the next big piece of work, ahead of new features?
3. **Start without an account:** are you happy for new people to build a plan and train before creating an account?
4. **More programs:** should the PT write 3–4 starter programs so the app is not built only around your own blocks?
5. **Beta:** when do we invite the first 50–200 testers, and who (friends, your gym, Spanish-speaking lifters)?

---

## 9. Sources (all accessed 2026-12-21; publication dates as shown)

1. Cora Health, "Best Workout Tracker per Reddit: 200+ Threads Analyzed", published Mar 2026, updated Apr/May 2026. **Competitor; quotes are composites.** https://www.corahealth.app/blog/best-workout-tracker-reddit
2. GymAdapt, "Best Workout App According to Reddit (2026)", updated Oct 2026. **Competitor.** https://gymadapt.com/learn/best-workout-apps-reddit/
3. FitCraft, "Best Workout Apps According to Reddit (2026)", Jul–Aug 2026. **Competitor.** https://getfitcraft.com/compare/best-fitness-apps-reddit
4. Hevy, App Store ratings and reviews (4.9, about 110K ratings; reviews 2022–Oct 2026). https://apps.apple.com/us/app/hevy-workout-tracker-gym-log/id1458862350?see-all=reviews
5. Strong, App Store ratings and reviews (4.9, about 109K ratings; visible reviews 2019–2023). https://apps.apple.com/ca/app/strong-workout-tracker-gym-log/id464254577?see-all=reviews
6. Fitbod, App Store ratings and reviews (4.8, about 293K ratings; visible reviews 2019–09/2025). https://apps.apple.com/us/app/fitbod-gym-fitness-planner/id1041517543?see-all=reviews
7. GarageGymReviews, "Fitbod Review", updated 2026-09-25. https://www.garagegymreviews.com/fitbod-review
8. SensAI, "Fitbod Review 2026" and GhostFit, "Fitbod App Reviews 2026" (both sell AI apps). https://www.sensai.fit/blog/fitbod-review-2026 · https://ghostfit.ai/blog/app-comparisons/fitbod-app-reviews-2026-is-fitbod-worth-it-pros-cons
9. SensAI, "Hevy Review 2026: Pricing, Free vs Pro Limits". https://www.sensai.fit/blog/hevy-review-2026
10. PissedConsumer, Fitbod reviews (user-submitted, unverified, 2026). https://fitbod.pissedconsumer.com/review.html
11. JustUseApp, Fitbod reviews (2026). https://justuseapp.com/en/app/1041517543/fitbod-workout-fitness-plans/reviews
12. Fortune, "Boostcamp review" (2026) and Boostcamp pricing page (company page). https://fortune.com/article/boostcamp-review/ · https://boostcamp.app/best/free
13. FitnessDrum, "Alpha Progression App Review (Updated for 2026)" (may be affiliate). https://fitnessdrum.com/alpha-progression-app-review/
14. Alpha Progression, official site (pricing, Pro features). https://alphaprogression.com/en
15. App Store editorial "Apps We Love" (Liftin'), and App Store search results for AI trainer apps (Lifted, LFTR, LiftSetGo, Liftune). https://apps.apple.com/cd/ipad/story/id1886174384 · https://apps.apple.com/us/app/id6752468754 · https://apps.apple.com/us/app/id6751642141
16. Hevy Help Center, "What is Hevy Trainer?" (2026). https://help.hevyapp.com/hc/en-us/articles/38385724273047-Hevy-Trainer-Explained-How-It-Builds-Your-Workout-Program
17. SensAI, "Juggernaut AI vs RP Hypertrophy vs Alpha Progression (2026)"; FitnessVolt, "RPE Calculator vs JuggernautAI". https://www.sensai.fit/blog/juggernaut-ai-vs-rp-hypertrophy-vs-alpha-progression-2026 · https://fitnessvolt.com/rpe-training/comparisons/rpe-calculator-vs-juggernautai/
18. Dr. Muscle, "Strong Workout App Review" (date unclear; competitor) and Strong Google Play listing. https://dr-muscle.com/strong-workout-app-review/ · https://play.google.com/store/apps/details?id=io.strongapp.strong&hl=en_US
19. JustUseApp, Boostcamp reviews. https://justuseapp.com/en/app/1529354455/boostcamp-gym-workout-planner/reviews
20. JEFIT community threads on Elite; JustUseApp JEFIT (May 2026); Trustpilot JEFIT (2021). https://www.jefit.com/post/134969022/anyone-using-the-elite-plan-compared-to-the-free-how-do-you-like-it · https://justuseapp.com/en/app/449810000/jefit-workout-planner-gym-log/reviews · https://trustpilot.com/review/jefit.com
21. RevenueCat, "State of Subscription Apps 2025", and Athletech News coverage of the health and fitness figures. https://revenuecat.com/state-of-subscription-apps-2025 · https://athletechnews.com/?p=124212
22. Hevy Help Center, "Log previous workouts and import CSV". https://help.hevyapp.com/hc/en-us/articles/35687878672663-Tutorial-Log-Previous-Workouts-and-Import-CSV
23. Arvo, "Import your Hevy or Strong history" (third-party importer; cites Strong's re-import limit); Strength Journeys import changelog, Mar 2026. https://arvo.guru/fr/blog/hevy-to-arvo-csv-import · https://strengthjourneys.canny.io/changelog/new-import-system-and-updates-for-week-ended-friday-march-27-2026
24. Hevy, "Community updates, October 2026" (HTTP 403 to the fetch tool; content known from a search summary only). https://www.hevyapp.com/community-updates/october-26/
25. Product Hunt launches 2026: Ray, MyTrainer, Gymex, NRStrength. https://www.producthunt.com/posts/ray-6 · https://www.producthunt.com/products/mytrainer/launches · https://www.producthunt.com/products/gymex-fitness-train-smarter · https://www.producthunt.com/products/nrstrength-ai-gamified-fitness/launches
26. Kidman et al., "When and Why Adults Abandon Lifestyle Behavior and Mental Health Mobile Apps: Scoping Review", JMIR 2024; includes the 2021 survey figure on losing interest. https://www.jmir.org/2024//e56897 · https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11694054/
27. Context on AI-generated programs: Biology of Sport 2025–2026 expert evaluations of GPT and Gemini training plans (reasonable in general, weak on individual detail, variable between runs). https://www.termedia.pl/A-professional-assessment-of-training-plans-for-muscle-hypertrophy-and-maximal-strength-developed-by-generative-artificial-intelligence,78,56339,1,1.html · https://www.termedia.pl/More-details-less-variability-A-crossover-design-study-on-the-impact-of-information-granularity-on-ChatGPT-s-training-program-stability,78,56667,1,1.html
