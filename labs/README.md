# GRC Playground Labs

Hands-on GRC practice, one lab at a time. I document the strongest labs in detail and keep the rest to one line each. These are practice scenarios from GRC Playground, a hands-on GRC training platform. The companies and people in them are fictional.

| Lab | What I practised | Key decision |
|---|---|---|
| Vendor Review Room | Third-party risk, evidence gaps, compensating evidence | Approved with conditions, escalated to VP |
| RMF Program | NIST RMF, authorization boundary, inherited controls, POA&M, ATO | Mitigate + POA&M + formal risk acceptance |

---

## 1. Vendor Review Room 

A customer vendor review (Sarah Chen, Clearwater) required 90 days of audit-log evidence across 9 accounts. I reviewed the evidence available and found a gap I could not honestly paper over.

**What I found**
- A Splunk-to-Datadog migration ran long, leaving a **34-day audit-log gap** in the 90-day window.
- **Partial compensating evidence:** Okta sign-in records covered the full window, and the database audit trail was available from March 10 onward — helpful, but not a substitute for the missing audit logs.
- **Two flagged accounts:** one with no named owner and no review, and a break-glass account whose access period had been extended. Both touched patient data, which raised the stakes.

**My decision:** Approved with conditions, escalated to the VP — rather than claiming coverage we did not have, or blocking everything outright.

**Remediation I proposed**
- Post-incident review of the extended break-glass access.
- A named owner assigned for the unowned service account (`svc-mha-reporting`), with regular review.
- A parallel-run requirement for future logging-platform migrations, so coverage never lapses mid-transition.
- Database audit logs shipped to Datadog and retained for 90 days.

**What I learned:** In third-party risk, honesty about an evidence gap builds more trust than a perfect-looking answer. The skill is claiming only what the evidence supports, naming the residual risk, and attaching an owner and a fix to every gap.

---

## 2. RMF Program (CivicTrack)

A NIST Risk Management Framework scenario: get a system (CivicTrack) through authorization without pretending a known weakness does not exist.

**Boundary call I worked through**
- **In the boundary:** what the CivicTrack team runs and answers for.
- **Inherited:** what another team in the same company runs — CivicTrack relies on their controls, but still has to confirm they are working. "Inherited" does not mean "not my problem"; it means someone else operates the control and I verify it.

**The finding (F-004) and my response — three things together, not one**
1. **POA&M entry for F-004**, owned by Kofi, due in three weeks — the weakness is tracked with an owner and a deadline (Plan of Action and Milestones: the official remediation tracker).
2. **Interim mitigation:** the export feature switched off until the upgrade is in — reduce the risk now, not only at the fix date.
3. **Formal risk acceptance:** a request for Marcus, the authorizing official, to accept the remaining risk until then.

**What I deliberately did not do**
- Did not do nothing and wait for the upgrade.
- Did not ask to withdraw the ATO (Authority to Operate) — too extreme when a mitigation, a POA&M, and risk acceptance are in place.
- Did not dismiss F-004 as a false positive without evidence.

**What I learned:** Authorization is a risk decision, not a perfection test. A known weakness can be carried honestly if it is mitigated now, tracked on a POA&M with an owner and date, and accepted in writing by the person accountable for the risk.
