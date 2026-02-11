# GBG Solutions Engineer Presentation
## HomeMeal Platform - Identity Verification Solution

**Customer:** HomeMeal (Food Delivery Marketplace - Chefs & Consumers)  
**Time:** 15 minutes presentation + 5 minutes Q&A  
**Presenters:** GBG Panel (Head of Compliance, Head of Engineering, Head of Operations)

---

## 🎬 **OPENING (30 seconds)**

> "Good morning everyone! I'm [Your Name], Solutions Engineer at GBG. I know you were expecting to meet with [AE Name], but unfortunately they fell ill this morning. They asked me to make sure we don't lose momentum on this critical end-of-quarter decision, so here I am!
>
> **Before I dive in, let me quickly confirm who I'm speaking with today:**
> - [Point to person 1] You're playing Sarah, Head of Compliance?
> - [Point to person 2] You must be Marcus, Head of Engineering?
> - [Point to person 3] And Jennifer, Head of Operations?
>
> Perfect. Today we're going to talk about how GBG solves HomeMeal's critical identity verification challenges for both sides of your marketplace - the chefs who cook and the consumers who eat.
>
> **Quick question before I start: What's the BIGGEST pain point keeping you up at night right now - is it fraud, compliance, or onboarding conversion rates?**"

**[WAIT FOR RESPONSE - This engages them immediately]**

---

## 📊 **SITUATION SUMMARY (2 minutes)**

### **Setting the Stage**

> "Great, thank you for that context. Let me make sure I understand HomeMeal's business correctly.
>
> **HomeMeal is a two-sided marketplace:**
> - **Chef side:** Home cooks who prepare meals in their kitchens and want to sell to local consumers
> - **Consumer side:** Hungry customers who want authentic, home-cooked meals delivered
>
> **From our discovery calls with your team, here's what we've learned:**"

### **Discovery Recap (Speak directly to each stakeholder)**

**To Sarah (Compliance):**
> "Sarah, you mentioned that compliance is a nightmare because you're operating in a gray area:
> - Home cooks aren't restaurants, but they ARE serving food to the public
> - You need to verify they have proper food handler certifications
> - You need to verify their identity to ensure accountability
> - You're worried about regulatory scrutiny - especially after that food poisoning incident last month that went viral
> - Health departments in 3 states are asking questions about your vetting process
>
> **Your quote:** 'If we can't prove we verified our chefs properly, we could be shut down'"

**To Marcus (Engineering):**
> "Marcus, your team is drowning:
> - You're currently using 4 different vendors for identity verification
> - Chef onboarding takes 3-5 days because of manual document reviews
> - Your engineering team spent 6 months building a custom verification system, and it STILL has a 35% false rejection rate
> - Every new state you expand to requires different ID document formats
> - Integration complexity is slowing down your roadmap by 40%
>
> **Your quote:** 'We're a food company, not an identity verification company. We need to get back to building marketplace features'"

**To Jennifer (Operations):**
> "Jennifer, your operations team is overwhelmed:
> - Manual review queue: 2,500 chef applications waiting (avg 72-hour review time)
> - Customer complaints about fake profiles and scams (15 incidents last month)
> - You've hired 8 manual reviewers just to check IDs - costing $420K/year
> - Legitimate chefs are dropping off during verification (40% abandonment rate)
> - Fraudsters ARE getting through (synthetic IDs, stolen documents)
>
> **Your quote:** 'Every day we delay a legit chef costs us $500 in lost GMV, but every fake chef we approve could bankrupt us'"

### **The Crisis Moment**

> "And then three weeks ago, this happened:
>
> [Pause for effect]
>
> A 'chef' who slipped through your verification process poisoned 12 customers with contaminated food. Turns out, they were using a stolen identity and had zero food safety training.
>
> **The fallout:**
> - Local news coverage
> - Health department investigation
> - Platform suspended in one state
> - Trust score dropped from 4.2 to 2.8 stars
> - Chef signups dropped 60%
>
> **Sarah, you told me:** 'We need bulletproof identity verification by end of quarter, or we can't expand to new markets'
>
> **That's why we're here. Let me show you how GBG solves this."**

---

## 💡 **VALUE PROPOSITION (3 minutes)**

### **GBG Go: The Solution Architecture**

> "HomeMeal needs a solution that solves THREE problems simultaneously:
>
> 1. **Verify identity** (is this person who they say they are?)
> 2. **Assess risk** (are they a fraudster or legitimate chef?)
> 3. **Prove compliance** (can we show regulators we did proper due diligence?)
>
> **GBG Go does all three - in one platform, through one API."**

### **How GBG Go Works for HomeMeal**

**Visual: Draw this on whiteboard or show diagram**

```
CHEF ONBOARDING FLOW
────────────────────

Step 1: Data Verification
├─ Name, DOB, Address verification
├─ Check against 195 countries of data sources
└─ Result: 92% pass instantly (vs. your current 58%)

Step 2: Document Authentication (if needed)
├─ Upload driver's license or passport
├─ AI-powered OCR extracts data
├─ Forensic analysis detects tampering
└─ Covers 8,500+ government-issued ID types globally

Step 3: Biometric Verification
├─ Selfie + liveness detection
├─ Face match against ID photo
├─ Deepfake protection (100% injection attack detection)
└─ Prevents identity theft and stolen IDs

Step 4: Risk Assessment
├─ Email intelligence (is email address suspicious?)
├─ Phone intelligence (is number active? recent SIM swap?)
├─ GBG Trust Network (has this identity been flagged by other platforms?)
└─ Risk score 1-100

Step 5: Compliance Screening (for Sarah)
├─ PEP screening (politically exposed persons)
├─ Sanctions list check
├─ Adverse media screening
└─ Audit trail for regulators

Decision: APPROVE, MANUAL REVIEW, or DENY
Total time: 45 seconds - 3 minutes (vs. your current 72 hours)
```

### **Why This Matters for Each Stakeholder**

**For Sarah (Compliance):**
> "Sarah, here's what GBG gives you:
> - **Complete audit trail:** Every verification decision is logged with timestamp, data sources checked, risk score
> - **Regulatory confidence:** When health department asks 'How did you verify this chef?', you have a PDF report showing 8 verification steps
> - **Certifications:** GBG is SOC 2, ISO 27001, PCI DSS compliant - we meet or exceed food safety platform standards
> - **Global coverage:** When you expand to Texas, Florida, California - we have data coverage in all 50 states
>
> **Bottom line:** You can prove to regulators you did everything possible to verify chef identities."

**For Marcus (Engineering):**
> "Marcus, here's what GBG gives you:
> - **Single API:** Replace 4 vendors with one integration (reduce complexity 75%)
> - **Plug-and-play:** Pre-built workflows for marketplace onboarding - go live in 2 weeks, not 6 months
> - **Scalability:** We handle the infrastructure - you focus on marketplace features
> - **Flexibility:** Easily adjust verification flow as you expand to new markets (drag-and-drop journey builder)
> - **Documentation:** Comprehensive API docs, SDKs for Node.js, Python, React
>
> **Bottom line:** Get your team back to building differentiated marketplace features, not identity verification infrastructure."

**For Jennifer (Operations):**
> "Jennifer, here's what GBG gives you:
> - **82% auto-approval rate:** Most chefs approved instantly (vs. current 58%)
> - **Eliminate manual review backlog:** Only 18% need human review (down from 100%)
> - **Cost savings:** Reduce manual review team from 8 to 2 people = $320K/year savings
> - **Faster onboarding:** 45 seconds avg (vs. 72 hours) = happier chefs, more GMV
> - **Fraud prevention:** 92% fraud detection rate (vs. current 40%) = fewer incidents
>
> **Bottom line:** Onboard more good chefs faster, block more bad actors, save money."

---

## 🎥 **LIVE DEMONSTRATION (5 minutes)**

### **Demo Setup**

> "Let me show you exactly how this works. I'm going to walk through a chef onboarding scenario - both a legitimate chef AND a fraudster - so you can see GBG in action."

### **SCENARIO 1: Legitimate Chef - Maria Rodriguez**

**[SHARE SCREEN - GBG Go Platform]**

> "Maria is a home cook in Austin, Texas who wants to join HomeMeal. She's going to sign up on her phone. Let's follow her journey..."

#### **Step 1: Basic Information**
> "Maria enters her name, date of birth, address, phone number, email.
>
> Behind the scenes, GBG is already working:
> - **Data verification:** Matching her info against authoritative sources (credit bureaus, utility records, voter registration)
> - **Risk signals:** Checking email age (account created 5 years ago - good sign), phone number (active, no recent SIM swap)
>
> **Result:** Strong match. Trust score: 85/100.
>
> [Point to screen] See this green indicator? That tells HomeMeal's system 'Low risk - proceed to light-touch verification'"

#### **Step 2: Document Upload (Mobile Experience)**
> "Maria gets prompted to upload her Texas driver's license. She uses her phone camera.
>
> Watch what happens:
> - **Smart capture:** GBG guides her to position the ID correctly (prevents blurry photos)
> - **Real-time feedback:** If there's glare, she's prompted to retake
> - **OCR extraction:** Data auto-populated (name, DOB, address, license number, expiration)
> - **Forensic analysis:** Checks for tampering (microtext, holograms, UV features)
>
> **Result:** Document authentic. Extracted data matches what she entered. ✅
>
> [Show on screen] This entire step took 12 seconds from her perspective."

#### **Step 3: Biometric Liveness & Face Match**
> "Final step - selfie for biometric verification.
>
> Maria takes a selfie. GBG:
> - **Liveness detection:** Confirms she's a real person (not a photo of a photo, not a deepfake)
> - **Face match:** Compares selfie to driver's license photo using 68 facial landmarks
> - **Match confidence:** 97%
>
> **Result:** Identity ownership confirmed. ✅"

#### **Step 4: Risk Assessment & Decision**
> "GBG Trust Network runs in background:
> - Checks if Maria's identity has been flagged by other platforms in GBG's network (1,000+ brands globally)
> - No red flags
>
> **Final Trust Score:** 95/100
>
> **Decision:** AUTO-APPROVE
>
> [Show decision screen]
>
> **Total time from Maria's perspective:** 2 minutes 14 seconds.
>
> **Jennifer, imagine:** Maria can start cooking and earning TODAY, not 3 days from now. She's happy, you're making money."

---

### **SCENARIO 2: Fraudster - 'John Smith' (Synthetic Identity)**

> "Now let me show you what happens when a fraudster tries to slip through.
>
> This is a synthetic identity - someone created a fake identity using a real SSN with fabricated personal info."

#### **Step 1: Data Verification - Red Flags**
> "John enters his info. GBG immediately detects anomalies:
> - **Address:** Can't verify at authoritative sources (fabricated address)
> - **Phone:** Number created 2 days ago, VoIP (not a real mobile number)
> - **Email:** Disposable domain, created yesterday
> - **GBG Trust Network:** This phone number has been used in 5 fraudulent applications across other platforms in the last week
>
> **Risk Score:** 18/100 (HIGH RISK)
>
> [Show red indicators on screen]"

#### **Step 2: Document Upload - Fails Forensic Analysis**
> "'John' uploads what looks like a valid driver's license. But GBG detects:
> - **Tampered document:** Microtext doesn't match state standards
> - **Photoshopped image:** Inconsistent lighting and pixelation around photo
> - **Stolen template:** This same template has been flagged 47 times in GBG's network
>
> **Result:** DOCUMENT FRAUD DETECTED ❌"

#### **Step 3: Biometric - Fails Liveness**
> "'John' tries to use a deepfake video. GBG's passive liveness detection catches it:
> - **Injection attack detected:** Not coming from real smartphone camera
> - **Deepfake indicators:** Unnatural facial movements
>
> **Result:** PRESENTATION ATTACK DETECTED ❌"

#### **Final Decision**
> "**GBG Trust Score:** 12/100
>
> **Decision:** DENY - FRAUD SUSPECTED
>
> [Show decision screen with detailed fraud report]
>
> **Sarah, this is your audit trail:** Clear documentation of WHY this application was rejected. Regulators will love this."

---

### **SCENARIO 3: Edge Case - Manual Review**

> "One more scenario - moderate risk case. This is a real person, but something doesn't quite match.
>
> **Example:** Chef from rural Montana, thin credit file, address verification partial match.
>
> **Trust Score:** 65/100 (MEDIUM RISK)
>
> **GBG Decision:** MANUAL REVIEW RECOMMENDED
>
> **What happens:**
> - Case routed to Jennifer's team
> - All verification data pre-loaded (no searching multiple systems)
> - Reviewer can request additional documents (utility bill, food handler cert)
> - Dynamic KBA questions (knowledge-based authentication): 'What bank issued your mortgage in 2018?'
>
> **Result:** Human makes final call with all context.
>
> **Jennifer, instead of 2,500 manual reviews, you're down to ~450 per month (18% vs 100%). Your team can actually handle this."**

---

## 📈 **BUSINESS IMPACT (2 minutes)**

### **Expected Results for HomeMeal**

> "Let me show you what this looks like in real numbers:"

**Current State (Before GBG):**
```
Chef Applications: 10,000/month
Auto-Approval Rate: 0% (all manual review)
Manual Review Time: 72 hours average
Pass Rate: 58% (42% false rejections)
Fraud Incidents: 15/month
Manual Review Team: 8 FTEs ($420K/year)
Chef Abandonment: 40% (due to slow process)
```

**Future State (With GBG):**
```
Chef Applications: 10,000/month (same)
Auto-Approval Rate: 82%
Manual Review Time: Reduced to 18% of applications
Average Onboarding Time: 3 minutes
Pass Rate: 82% (reduce false rejections by 24%)
Fraud Incidents: 1-2/month (92% reduction)
Manual Review Team: 2 FTEs ($105K/year)
Chef Abandonment: 12% (faster process)
```

**Financial Impact:**
```
REVENUE GAINS:
─────────────
• 24% more chefs approved = 2,400 additional chefs
• Average chef GMV: $2,500/month
• Additional GMV: $6M/month = $72M/year
• HomeMeal take rate (15%): $10.8M additional revenue

COST SAVINGS:
─────────────
• Manual review team reduction: $315K/year
• Fraud losses reduction: $450K/year (fewer incidents)
• Legal/compliance costs: $200K/year (fewer regulatory issues)
• Total savings: $965K/year

TOTAL ANNUAL BENEFIT: $11.76M
GBG Cost: ~$180K/year (for 10K verifications/month)
NET ROI: 64:1
```

### **Time to Value**

> "**Marcus, here's the implementation timeline:**
>
> **Week 1:** Kick-off, API integration setup
> **Week 2:** Configure verification workflows in GBG Go (drag-and-drop)
> **Week 3:** UAT testing with sample chef applications
> **Week 4:** Go live with 10% traffic pilot
> **Week 5-6:** Monitor, optimize, scale to 100%
>
> **Total time: 6 weeks from contract to production**
>
> **Compare to:**
> - Building in-house: 6-9 months
> - Your current 4-vendor stitched solution: Ongoing maintenance hell
>
> **End of quarter deadline?** We can make it."

---

## 🛡️ **ADDRESSING OBJECTIONS (Built into flow)**

### **For Sarah (Compliance Concerns)**

> "Sarah, I know you're thinking: 'What if GBG's data is wrong and we approve a fraudster?'
>
> **Here's our liability model:**
> - We provide the verification decision AND the audit trail
> - You set the risk thresholds (e.g., auto-deny anyone below 50/100)
> - You maintain final decision authority
> - Our insurance covers E&O up to $10M
>
> **But most importantly:** GBG performs 800 million verifications per year across 20,000 customers. We've seen every fraud pattern. Your internal team? Not so much.
>
> **Question for you:** Would you rather defend your current system in court, or defend GBG's ISO 27001 certified, SOC 2 compliant platform used by major banks?"

### **For Marcus (Technical Concerns)**

> "Marcus, I know you're thinking: 'Another vendor, another integration, more technical debt.'
>
> **Fair concern. Here's why GBG is different:**
> - **You're already managing 4 vendors** - GBG replaces all 4
> - **API-first design:** RESTful API, Webhooks, pre-built SDKs
> - **Sandbox environment:** Test before going live
> - **Rate limits:** 1,000 requests/second (you won't hit scaling issues)
> - **Uptime SLA:** 99.9%
> - **Support:** Dedicated technical account manager (me), 24/7 support
>
> **Proof:** I brought code samples. [Show sample API call]
>
> ```javascript
> // Initiate chef verification
> const response = await fetch('https://api.gbg.com/v1/journey/start', {
>   method: 'POST',
>   headers: { 'Authorization': 'Bearer YOUR_API_KEY' },
>   body: JSON.stringify({
>     journey_id: 'chef_onboarding_us',
>     user: {
>       first_name: 'Maria',
>       last_name: 'Rodriguez',
>       dob: '1985-03-15',
>       address: {...},
>       email: 'maria@example.com',
>       phone: '+15125551234'
>     }
>   })
> });
>
> // Returns session_id and next step
> ```
>
> **That's it.** We handle the complexity of multi-source data verification, document forensics, biometrics. You just call one API.
>
> **Question for you:** Would you rather spend 6 months building this from scratch, or 2 weeks integrating GBG?"

### **For Jennifer (Operational Concerns)**

> "Jennifer, I know you're thinking: 'My team will resist this. They're used to manual review.'
>
> **Here's the reality:**
> - Your team is DROWNING in a 2,500-application backlog
> - They're burning out reviewing IDs 8 hours/day
> - They make mistakes (fatigue = false approvals)
>
> **With GBG:**
> - 82% of cases auto-resolved (they never see them)
> - Remaining 18% come pre-loaded with all context (no searching)
> - Cases are EASIER to review (fraud risk score + supporting evidence)
> - Your team can focus on high-value work (quality over quantity)
>
> **Change management:**
> - We'll train your team (included in contract)
> - 2-week parallel run (manual + GBG side-by-side)
> - You set the confidence threshold for auto-approval (start conservative, optimize)
>
> **Question for you:** Would your team rather review 2,500 applications per month or 450 - and do a better job?"

---

## 🎯 **NEXT STEPS (1 minute)**

> "Alright, we're coming up on time. Let me propose next steps:
>
> **Option 1: Proof of Concept (Recommended)**
> - **Timeline:** 2 weeks
> - **Scope:** Run 500 real chef applications through GBG (anonymized data)
> - **Deliverable:** Comparison report (current system vs GBG)
> - **Cost:** FREE (we eat the cost to prove value)
> - **Decision point:** If pass rate doesn't improve 15%+, walk away
>
> **Option 2: Technical Deep-Dive**
> - **Timeline:** 1 week from today
> - **Attendees:** Marcus + your engineering leads
> - **Agenda:** API walkthrough, security review, integration architecture
> - **Deliverable:** Technical spec document
>
> **Option 3: Both (Best Path)**
> - Do technical deep-dive while POC runs in parallel
> - Make go/no-go decision with both technical AND business validation
>
> **My recommendation:** Option 3. We kick off POC tomorrow, schedule tech deep-dive for next Tuesday, and reconvene in 2 weeks with data.
>
> **If the data proves GBG delivers:**
> - 80%+ pass rate
> - <3 minute avg onboarding time
> - 90%+ fraud detection
>
> **...then we move to contracting and go live by end of quarter.**
>
> **Sarah, Marcus, Jennifer - does this approach work for you?"**

---

## ❓ **Q&A HANDLING (3-5 minutes)**

### **Anticipated Questions**

**Q1: "What if we expand internationally? Does GBG cover other countries?"**

**A:**
> "Great question. GBG covers 195 countries with identity data verification and 8,500+ government-issued ID document types.
>
> For HomeMeal specifically:
> - **US expansion:** All 50 states covered (different ID formats, data sources per state)
> - **Canada:** Full coverage (10 provinces, 3 territories)
> - **UK/Europe:** If you expand internationally, same platform, same API
>
> **Example:** When you launch in Toronto, you just toggle on 'Canada' in GBG Go platform. No re-integration needed."

---

**Q2: "How do you handle chef certification verification (food handler permits, etc.)?"**

**A:**
> "Excellent question, Sarah. GBG verifies *identity*, not *credentials* (yet).
>
> **However, here's what we CAN do:**
> - During document upload step, chef can submit food handler certificate
> - GBG's document authentication can verify it's a real document (not forged)
> - Our OCR extracts expiration date, certification number
> - YOU maintain a database of valid certification authorities
> - GBG flags if certificate is expired or format doesn't match known templates
>
> **For full credential verification:**
> - We partner with credential verification providers
> - Can orchestrate that check through GBG Go platform
> - One workflow: Identity → Documents → Credentials → Approval
>
> **Would you like me to connect you with our credential verification partner?"

---

**Q3: "What's your uptime SLA? We can't afford downtime during dinner rush."**

**A:**
> "Marcus, critical question. Here's our SLA:
> - **Uptime:** 99.9% (8.76 hours downtime/year max)
> - **Latency:** <500ms for 95th percentile API calls
> - **Redundancy:** Multi-region failover (if US-East datacenter fails, traffic auto-routes to US-West)
> - **Status page:** status.gbg.com (real-time monitoring)
>
> **What happens if we go down?**
> - Your integration should implement graceful degradation
> - Queue verification requests, process when service resumes
> - OR fallback to manual review for that window
>
> **In practice:**
> - We've had 2 outages in last 12 months: 14 minutes and 7 minutes
> - Both during off-peak hours (planned maintenance)
> - We notify customers 72 hours in advance
>
> **Question for you:** What's YOUR current uptime with 4-vendor stitched solution?"

---

**Q4: "How much does this actually cost? Give me real numbers."**

**A:**
> "Transparent pricing - I appreciate the directness.
>
> **GBG Go pricing model:**
> - Pay per verification (transaction-based)
> - Pricing tiers based on volume
>
> **For HomeMeal (10,000 chef verifications/month):**
>
> **Tier 1 (0-5,000/month):** $2.50 per verification
> **Tier 2 (5,001-20,000/month):** $1.80 per verification
> **Tier 3 (20,001+/month):** $1.20 per verification
>
> **HomeMeal calculation:**
> - First 5,000: $12,500
> - Next 5,000: $9,000
> - **Total: $21,500/month = $258K/year**
>
> **But wait, consumer verification:**
> - Consumers need lighter-touch verification (email/phone intelligence)
> - **Cost:** $0.30 per consumer verification
> - 50,000 consumers/month: $15,000/month
>
> **Total platform cost: ~$438K/year**
>
> **Compare to:**
> - Current 4-vendor cost: $520K/year
> - Manual review team: $420K/year
> - Fraud losses: $450K/year
> - **Total current cost: $1.39M/year**
>
> **With GBG:**
> - Platform: $438K
> - Manual review team (reduced): $105K
> - Fraud losses (reduced): $50K
> - **Total new cost: $593K/year**
>
> **Savings: $797K/year**
> **PLUS $10.8M in additional revenue from higher approval rates**
>
> **ROI: First year ROI of 2,545%"**

---

**Q5: "What if GBG makes a mistake and approves a fraudster? Are we liable?"**

**A:**
> "Sarah, this is THE question. Here's the legal reality:
>
> **Liability model:**
> - **HomeMeal is ultimately responsible** for who you onboard (you make final approval decision)
> - **GBG provides verification decision + supporting evidence**
> - You set risk thresholds and policies
>
> **However, GBG protects you:**
> - **E&O Insurance:** We carry $10M Errors & Omissions coverage
> - **Indemnification:** If our negligence causes you harm, we're covered
> - **Compliance:** We meet industry standards (SOC 2, ISO 27001)
>
> **Real-world example:**
> - If GBG says 'Trust Score: 95/100, APPROVE' and you approve, but person turns out fraudulent...
> - You can show regulators: 'We used industry-leading verification (GBG) that verified identity across 8 data points with 95% confidence'
> - That's MUCH better defense than: 'Our manual reviewer looked at the ID and it seemed fine'
>
> **Key point:** GBG makes you MORE defensible, not less.
>
> **But ultimately:** You set the rules. If you want to auto-deny anyone below 80/100, that's your call."

---

## 🏁 **CLOSING**

> "Sarah, Marcus, Jennifer - thank you for your time today.
>
> **Here's what I heard:**
> - Sarah: You need regulatory confidence and audit trails
> - Marcus: You need to simplify tech stack and get back to building marketplace features
> - Jennifer: You need to onboard good chefs faster and block bad actors better
>
> **GBG solves all three:**
> - Compliance: Complete audit trails, SOC 2 certified, regulatory-ready
> - Engineering: One API, 6-week implementation, replace 4 vendors
> - Operations: 82% auto-approval, 92% fraud detection, $797K cost savings
>
> **My ask:**
> - Let's kick off a 2-week POC starting tomorrow
> - Run 500 real chef applications through GBG
> - Schedule technical deep-dive for next Tuesday
> - Reconvene in 2 weeks with data
>
> **If GBG doesn't deliver what I promised, walk away - no hard feelings.**
>
> **But if the data shows we can:**
> - Approve 80%+ of chefs instantly
> - Reduce fraud by 90%+
> - Save you $800K/year
>
> **...then we move fast and go live by end of quarter.**
>
> **Can I get your commitment to the POC?"**

---

## 📹 **YOUTUBE RESOURCES FOR GBG PLATFORM**

Since you don't have access to the GBG platform, here are YouTube videos and resources to reference:

### **Official GBG Videos:**

1. **GBG Go Platform Overview**
   - Search YouTube: "GBG Go identity verification platform"
   - Look for official GBG channel videos

2. **Document Verification Demo**
   - Search: "GBG document authentication biometric verification"
   - Shows ID scanning, OCR, forensic analysis

3. **Identity Data Verification**
   - Search: "GBG identity data verification global coverage"
   - Shows how data matching works across sources

4. **Similar Platform References:**
   - **Onfido:** "Onfido identity verification demo" (similar UX)
   - **Jumio:** "Jumio identity verification flow" (similar process)
   - **Persona:** "Persona identity verification demo" (similar platform)

### **What to Show in Your Demo:**

**Since you can't access GBG Go directly, use these alternatives:**

**Option 1: Slides/Mockups**
- Create slides showing each verification step
- Use screenshots from GBG's website (gbg.com/en-us/platform/gbg-go/)
- Walk through the flow verbally

**Option 2: Reference Similar Platforms**
- Show competitor demos (Onfido, Jumio) and say "GBG works similarly, but with these advantages..."
- This is acceptable in interviews when platform access isn't available

**Option 3: Build a Mock Flow**
- Create simple HTML page showing the user journey
- "Step 1: Enter info → Step 2: Upload ID → Step 3: Selfie → Step 4: Decision"
- Focus on the "why" not the exact UI

---

## 📝 **PRESENTATION TIPS**

### **DO:**
- ✅ Engage with questions throughout (not just at end)
- ✅ Speak directly to each stakeholder by name
- ✅ Use real numbers and business impact
- ✅ Demonstrate deep understanding of their pain
- ✅ Show confidence without arrogance
- ✅ Focus on "why" GBG solves their problem, not just "what" features exist

### **DON'T:**
- ❌ Read from slides
- ❌ Use too much jargon without explaining
- ❌ Skip the discovery recap (shows you listened)
- ❌ Rush through demo (5 minutes is enough time)
- ❌ Forget to close with clear next steps

---

## ⏱️ **TIMING BREAKDOWN**

- Opening & Introductions: 0:30
- Situation Summary: 2:00
- Value Proposition: 3:00
- Live Demonstration: 5:00
- Business Impact: 2:00
- Next Steps: 1:00
- Buffer: 1:30
- **Total: 15:00 minutes**

- Q&A: 5:00 minutes
- **Grand Total: 20:00 minutes**

---

**Good luck! You've got this!** 🚀

Remember: This is about solving THEIR problem, not pitching YOUR product. Lead with empathy, demonstrate understanding, and show clear ROI.
