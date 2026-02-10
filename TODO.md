# Agent HQ - Development TODO

## 🎯 GOAL: Ship MVP in 7 Days

---

## Day 1-2: Landing Page + Validation

### Landing Page
- [ ] Write compelling copy ("Stop context-switching between AI agents")
- [ ] Design simple layout (hero + features + email signup)
- [ ] Build with HTML/CSS (single page)
- [ ] Add email capture (Formspree or Tally)
- [ ] Deploy to Vercel
- [ ] Get custom domain (agenthq.ai or similar)

### Market Validation
- [ ] Post on X: "I have 4 AI agents. Coordinating them is hell. Building Agent HQ to solve it. Who wants beta?"
- [ ] Monitor responses (target: 50+ likes or 10+ "I need this" comments)
- [ ] DM interested people for beta access
- [ ] Create waitlist (Google Sheet or Notion)

**Success Criteria:** 20+ beta signups

---

## Day 3-5: Build MVP

### Backend
- [ ] Set up Node.js + Express server
- [ ] Create agent routing logic:
  - Parse user input (detect intent)
  - Route to appropriate OpenClaw skill(s)
  - Coordinate responses
  - Return unified output
- [ ] Integrate 3 agents:
  - Research (web_search skill)
  - Writer (content generation)
  - Coder (code generation)
- [ ] Add basic error handling
- [ ] Test with 10 example queries

### Frontend
- [ ] Simple chat interface (text input + output display)
- [ ] Loading states ("Agent HQ is coordinating...")
- [ ] Show which agents are working
- [ ] Display final result
- [ ] Mobile responsive

### Infrastructure
- [ ] Deploy backend (Railway or Render free tier)
- [ ] Connect frontend to backend
- [ ] Add basic auth (email-only access for beta)
- [ ] Set up logging

**Success Criteria:** Working prototype that can handle basic multi-agent requests

---

## Day 6-7: Beta Testing + Iteration

### Launch to Beta Users
- [ ] Send invites to waitlist (10 users first)
- [ ] Create quick start guide
- [ ] Set up feedback channel (Discord or Telegram)
- [ ] Monitor usage + errors

### Iterate
- [ ] Fix critical bugs
- [ ] Improve routing logic based on real queries
- [ ] Polish UX (make it feel snappy)
- [ ] Add 2-3 example queries ("Try: Write a blog post about...")

### Prepare for Launch
- [ ] Write launch tweet/thread
- [ ] Create demo video (1-2 minutes)
- [ ] Set up billing (Stripe + pricing page)
- [ ] Polish landing page with testimonials

**Success Criteria:** 10 beta users successfully using Agent HQ, positive feedback

---

## Week 2: Public Launch

- [ ] Launch on X, ProductHunt, HackerNews
- [ ] Enable paid signups ($19/month)
- [ ] Target: 50 paying users in week 2
- [ ] Continue iterating based on feedback

---

## Week 3-4: Add Finance Agent (Foundation)

- [ ] Create "Finance Agent" (advice only, no money movement)
- [ ] User uploads bank statement PDF
- [ ] Agent analyzes spending, gives recommendations
- [ ] Show savings opportunities
- [ ] Test with 10 beta users

**This plants the seed for AutoPilot Money.**

---

## Current Status

**Last Updated:** 2026-02-09  
**Phase:** Planning → Execution  
**Next Action:** Build landing page

---

**Let's ship this.** 🐙
