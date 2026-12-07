# Sample trio review (illustration only)

> Hand-written to show the format. Not real model output. The product, numbers and quotes are fictional.

**Question:** Should PayNudge add automated payment reminders?

## First pass

### PM agent
**Position:** Worth testing, but only after we define what "on time" means and measure it.
**Why it matters:**
- [Evidence] Late payment is listed as a top pain in the context file.
- [Assumption] Automated reminders will raise the on-time rate.
- [Opinion] Without a baseline metric we cannot tell if it worked.
**Risks and concerns:**
- [Assumption] Clients may find automated emails pushy and damage the freelancer's relationship.
**What I need answered:** What is the current on-time rate? Do users want control over tone and timing?
**Smallest test:** Manually send reminders for 10 users for 2 weeks and compare.

### Design agent
**Position:** Yes, if the freelancer keeps control of wording and timing.
**User problem:** [Evidence] Users dislike awkward follow-ups. [Assumption] They would trust automation to do it for them.
**Proposed flow:** 1) Freelancer enables reminders per invoice. 2) Sees a preview of the message. 3) Can pause or cancel at any time.
**Usability and accessibility risks:** [Opinion] A "set and forget" feature with no visible status will feel risky.
**What I need answered:** How do users want reminders to sound?
**Cheapest way to test:** Clickable prototype with 5 users.

### Engineering agent
**Position:** Feasible in a small first version.
**What it takes:** A scheduled job that sends one email per invoice at set intervals.
**Effort and uncertainty:** Small to medium. Main uncertainty is email deliverability.
**Technical risks:** [Assumption] Reminder emails may land in spam, which would hurt trust.
**What I need answered:** Are there legal limits on automated emails to clients in the regions served?
**Cheaper way to learn first:** Send reminders manually or from a script before building scheduling.

## Critique pass (excerpt)
- **PM on Design:** Agree on user control. Disagree that a prototype is enough, because it cannot tell us whether payments arrive sooner.
- **Engineering on PM:** A 2-week manual test is cheap and I support it. A fully automated version should wait for the result.

## Synthesis
**Where the trio agrees:** Test cheaply first. Keep the freelancer in control.
**Where it disagrees:** Whether a prototype test is enough, or a manual real-world test is needed.
**New Doubts:** Current on-time rate. Client reaction to automated emails. Legal limits on automated emails.
**Suggested smallest test:** Manual reminders for 10 users over 2 weeks, plus 5 user chats on tone.
**Decision needed from you:** (a) run the manual test first, (b) build a minimal automated version, (c) skip for now.
