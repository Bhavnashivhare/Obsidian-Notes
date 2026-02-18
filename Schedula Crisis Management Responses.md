**Project:** Schedula (Salon Booking App)  
**Date:** February 18, 2026

CRISIS 1: Scope Creep Emergency

1 . Problem Statement

The client has requested four major new features six days before launch while the current sprint is already at full capacity, creating a high risk of launch delay and reduced product stability

2 . 3 Whys Root Cause Analysis

**Why 1:**  
Client requested additional features after comparing Schedula with competitor apps.

**Why 2:**  
Because feature expectations were not clearly aligned and prioritized before final sprint.

**Why 3:**  
Because launch scope was not formally documented, signed off, and locked with change control process.

Root Cause:

Lack of formal scope freeze and change control before final sprint.

3 . Response Options

Option A – Add All Features Before Launch

**Trade-off:**

- Launch delayed by 2–3 weeks
    
- Increased development pressure
    
- Higher bug risk
    
- Client initially satisfied
  
Option B – Prioritize One Feature Only (WhatsApp Booking)

**Trade-off:**

- Launch on time
    
- Other features moved to Phase 2
    
- Controlled workload
    
- Balanced client expectations
  
Option C – Launch as Planned, Move All to Phase 2

**Trade-off:**

- On-time stable launch
    
- Risk of temporary client disappointment
    
- Clear roadmap needed

4 . Recommendation

Recommendation: Option B

We should prioritize WhatsApp booking if it delivers the highest business value and move remaining features to Phase 2.

This balances:

- Launch timeline
    
- Product stability
    
- Client satisfaction
    

Additionally, formally introduce a change control process for post-sprint requests.

# CRISIS 2: Team Conflict Scenario

1 . Root Cause – 3 Whys
**Why 1:**  
Developer is redoing work due to late design changes.

**Why 2:**  
Design changes are happening after development work has started.

**Why 3:**  
There is no design freeze or approval checkpoint before sprint execution.

Root Cause:
Lack of structured design-to-development handoff process.

2 . Immediate Fix (Today’s Action)

### Tell Rajesh (Developer):

"We will freeze the design version by EOD today. You will only implement approved designs going forward. No rework without PM approval."

### Tell Priya (Designer):

"All UX improvements must be finalized before sprint start. For this sprint, we’ll lock the design version after today."

### Tell Amit (QA):

"Test the latest approved version. We will confirm final UI freeze by 4 PM so you can proceed confidently."

3 . Process Change for Next Sprint

- Introduce **Design Freeze Rule** before sprint start
    
- Mandatory design approval meeting
    
- No UI changes mid-sprint without formal change request
    
- Clear version tagging for QA
  
  
CRISIS 3: Data Quality Issue

1 . 5 Whys Analysis

**Why 1:**  
Invalid time slots are being accepted.

**Why 2:**  
Validation logic for booking rules is incomplete.

**Why 3:**  
Validation was partially implemented to meet sprint deadline.

**Why 4:**  
Time slot rules were not fully defined during requirement planning.

**Why 5:**  
Business validation scenarios were not documented in acceptance criteria.

Root Cause:

Incomplete validation requirements and rushed implementation before full rule documentation.

2 . Demo Strategy 
- Use pre-configured valid test data
    
- Avoid showing edge-case scenarios
    
- Clearly state: "Advanced validation enhancements are being finalized for launch."
    

Focus demo on:

- Booking flow
    
- UI experience
    
- Core functionality
  
3 .  Client Communication (2–3 Sentences)

"We identified edge-case validation improvements during final QA testing. Core booking flow is fully functional, and we are strengthening time-slot validation rules before launch. These updates will be completed within the next three days to ensure stable release."

4 .  3-Day Action Plan
### Day 1

- Complete full validation logic implementation
    
- Cover:
    
    - Business hours restriction
        
    - Minimum appointment duration
        
    - Overlap prevention
        
    - Holiday block rules

  ### Day 2

- QA full regression testing
    
- Edge-case testing scenarios
    
- Fix critical defects immediately
  
  ### Day 3

- Final stability testing
    
- Client UAT validation
    
- Buffer for emergency fixes

  ## Prevention Strategy
To avoid similar crises:

### For Scope Creep

- Formal scope freeze before final sprint
    
- Signed-off roadmap
    
- Change request documentation
    

### For Team Conflict

- Design freeze before sprint
    
- Clear ownership and approval checkpoints
    
- Version control discipline
    

### For Data Quality

- Detailed acceptance criteria
    
- Validation checklist before coding
    
- QA involvement during requirement phase

Key PM Takeaways

- Scope creep is normal — unmanaged scope creep is dangerous.
    
- Team conflict is usually process failure, not personality issue.
    
- Transparency with clients builds long-term trust.
    
- Root cause analysis prevents repeat mistakes.