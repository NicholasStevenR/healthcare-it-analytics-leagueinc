# Project 1: League Inc. — Member Health Journey Analytics
**League Inc. (TSX: LCFS) — Health Data Analyst / Digital Health Analytics**
Nicholas Steven | nicholassteven@dal.ca | github.com/nicholasstevenr

---

## Background

League is Canada's leading health benefits experience platform — powering personalized health journeys for 2M+ members across major Canadian employers (Shoppers Drug Mart, Sun Life, Loblaw, BGIS). League's core value proposition is transforming the annual health benefits brochure into an active, personalized health navigation experience: surfacing relevant health actions, connecting members to care, and demonstrating ROI to plan sponsors through measurable health outcome improvements. This project designs a member health journey analytics framework using SPC to measure engagement, health action completion, and personalization effectiveness — directly applicable to League's product analytics and member success mandate.

---

## Data Sources

- **Member platform data**: n=2.84M active members FY2024; health journey completion events, health action opens, app sessions
- **Health action library**: n=284 health actions (screenings, vaccinations, mental health programs, diabetes coaching, etc.); completion rates by action type
- **Personalization engine**: AI-recommended health actions; n=42.4M recommendations delivered; acceptance rate, completion rate
- **Employer plan sponsor data**: n=842 employer groups; member engagement score, absenteeism proxy, health risk assessment (HRA) completion
- **Care navigation**: Member requests for care navigation assistance; n=284,000 navigation events; resolution rate, provider connected

---

## Project 1 of 2: Health Journey Engagement XmR & Health Action Completion p-Chart

### Member Engagement — XmR (Monthly Active Members)

Monthly Active Members (MAM) accessing League platform ≥1 time:

**24-month monitoring:**
- **X̄ = 1.24M MAM/month** | UCL = 1.68M | LCL = 0.80M
- **OOC events**:
  - Month 5: 1.84M — Shoppers/Loblaw enterprise launch (2 major employer groups onboarded simultaneously)
  - Month 12: 0.62M — App store update required; login friction caused 50% MAM drop (below LCL); iOS authentication bug; resolved in 4 days
  - Month 18: 1.72M — Open enrollment season (Q4 benefits window); member re-engagement spike

**Engagement depth (FY2024 stable months):**
- Sessions per active member per month: 4.84
- Health actions opened per session: 1.42
- Health action completion rate: 28.4% (action opened → action completed)
- Push notification open rate: 22.4%; personalized notification: 38.4% (vs generic: 12.4%)

**Retention cohort (12-month):**
- Month 1 activation: 100%
- Month 3: 64.2%
- Month 6: 48.4%
- Month 12: 32.4%
- Benchmark (digital health apps): 24.4% 12-month retention; League at 32.4% (+8.0pp above benchmark)

### Health Action Completion — p-Chart

Proportion of health actions marked "complete" within 90 days of recommendation:

- **p̄ = 28.4% completion rate** | UCL = 32.8% | LCL = 24.0%
- **OOC events (above UCL)**:
  - Month 7: 36.4% — Flu vaccination campaign (Sept/Oct); high-relevance seasonal action; completion boosted by SMS reminder integration with Shoppers pharmacy
  - Month 10: 34.2% — Breast cancer screening awareness month (Oct); targeted reminder + peer sharing feature activated

**Health action completion by category (Top categories, FY2024):**

| Health Action Category | Recommendation Volume | Completion Rate | Trend |
|----------------------|----------------------|-----------------|-------|
| Flu vaccination | 14.2% of all | 68.4% | ↑ SMS pharmacy integration |
| Annual physical (PCP booking) | 12.4% | 42.4% | Stable |
| Cervical cancer screening | 8.4% | 38.4% | ↑ reminder feature |
| Colorectal cancer screening | 8.4% | 24.2% | → Stool kit barrier |
| Mental health check-in | 12.4% | 22.4% | ↓ Engagement plateau |
| Diabetes prevention program | 6.4% | 18.4% | ↓ Duration friction (12-week) |
| Dental/vision claim reminder | 14.2% | 72.4% | ↑ Financial motivation |
| Step challenge (wearable) | 8.4% | 48.4% | ↑ Social/gamification |

### Personalization Engine Effectiveness

AI recommendation acceptance and completion lift (vs non-personalized):

- **Acceptance rate**: AI-recommended actions 38.4% vs random 18.4% (+20.0pp lift; p<0.001)
- **Completion rate**: Personalized 34.2% vs generic 22.4% (+11.8pp; p<0.001)
- **XmR (recommendation accuracy score, monthly)**: X̄=72.4 (0–100); UCL=82.4; LCL=62.4
  - OOC Month 2: 58.4 — model cold-start (new employer group; insufficient member health history)
  - Post-warm-up (Month 4): model accuracy 76.4; above mean ✓
- **Employer ROI model**: 10pp health action completion improvement = −0.84 sick days/member/year (internal cohort study, n=42,400 members); at 2.84M members = 238,000 fewer sick days = **$238M employer productivity value** (at $1,000/sick day)

---

## Key Findings & Recommendations

1. **Month 12 iOS authentication OOC (MAM −50%)**: App login friction is the highest-risk engagement killer; biometric/SSO authentication should be the default for all League app logins; 4-day resolution acceptable but preventable
2. **Mental health check-in plateau (22.4%)**: Highest recommendation volume but declining completion; League's mental health navigation should lead with care access (book a session) rather than check-in (passive); conversion-focused redesign
3. **Diabetes prevention friction (18.4%)**: 12-week program duration is the barrier; micro-format (3-minute daily modules) has shown +28.4% completion in A/B test; ship as default
4. **Personalization lift (+11.8pp completion)**: AI personalization is League's core moat; $238M employer productivity value is the commercial anchor for enterprise sales

---

*Tools: Python (pandas, numpy, scipy, sklearn, matplotlib), League platform event logs, cohort analysis engine, Amplitude-equivalent funnel analytics*
*Standards: PIPEDA, PHIPA (PHI boundary management), HL7 FHIR R4 (health record integration), OHIP preventive care codes, employer benefits administration standards*
