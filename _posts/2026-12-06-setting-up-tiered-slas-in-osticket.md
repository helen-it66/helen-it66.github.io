---
layout: post
title: "Setting Up Tiered SLAs in osTicket (and What They're Really For)"
---

In my [last post]({{ site.baseurl }}{% post_url 2026-11-28-building-a-help-desk-server-with-osticket %}), I built a help desk server with osTicket. A ticketing system tracks *what* needs doing, but on its own it doesn't say *how fast*. That's the job of an **SLA**, so this time I set up tiered SLA plans for Northfield Supply and read up on how real IT teams design them.

## What an SLA is

A **Service Level Agreement** is a written agreement between a service provider and its customers that sets out the service, the performance standards, and who is accountable for meeting them. In IT support, it mostly comes down to two questions: how quickly will someone respond, and how quickly will the problem be fixed? ([ManageEngine](https://www.manageengine.com/products/service-desk/automation/what-is-service-level-agreement-sla.html))

Those two clocks are measured separately:

- **Response time:** how quickly a technician picks up and acknowledges the ticket.
- **Resolution time:** how long until the problem is actually fixed.

Brocent makes the point that a fast response with no resolution target is an incomplete promise. Acknowledging a ticket isn't the same as solving it. ([Brocent](https://www.brocent.com/blog/posts/it-support-sla-priority-levels-p1-p2-p3-p4))

## How priority decides the deadline

Not every ticket deserves the same urgency. Most service desks set SLA targets by **priority**, and priority comes from two things combined ([ManageEngine](https://www.manageengine.com/products/service-desk/automation/what-is-service-level-agreement-sla.html), [Brocent](https://www.brocent.com/blog/posts/it-support-sla-priority-levels-p1-p2-p3-p4)):

- **Impact:** how much of the business is affected: one person, a department, or the whole company.
- **Urgency:** how quickly the consequences get worse.

Plotting the two on a matrix gives the priority level. Brocent also notes that timing changes urgency: the same outage at 9 a.m. can be more urgent than at 6 p.m.

Here are the typical targets my reading described. They're benchmarks, not rules; each organization sets its own.

| Priority | What it looks like | Typical response | Typical resolution |
|---|---|---|---|
| P1 Critical | A business-critical system is down with no workaround, such as email offline or ransomware | 15 minutes | 2 to 4 hours |
| P2 High | A major function is badly degraded, or a key user is blocked | 30 to 60 minutes | 4 to 8 hours |
| P3 Medium | One or a few users affected, with a workaround | About 4 business hours | 1 to 3 business days |
| P4 Low | Requests, questions, or cosmetic issues | About 8 business hours | 3 to 5 business days |

*Targets drawn from [Brocent](https://www.brocent.com/blog/posts/it-support-sla-priority-levels-p1-p2-p3-p4) and [ITSM Tools](https://itsmtools.com/learn/sla-examples-for-it-support-templates-and-best-practices/).*

## My SLA design for Northfield Supply

I created three plans and matched them to the kinds of tickets my lab actually gets:

| SLA plan | Deadline | Help topics | Closest priority level |
|---|---|---|---|
| Urgent | 2 hours | Account locked, Password reset | P2: one user completely blocked from working |
| Standard | 8 hours | Folder access, Hardware | P3: one user affected, often with a workaround |
| Planned | 40 hours (one work week) | New hire, Offboarding | P4: scheduled requests known in advance |

My reasoning: a locked-out employee can't do anything until they're fixed, so that's the most urgent thing my small help desk handles. Folder access matters, but the person can usually keep working on other things. Onboarding and offboarding are planned ahead, so a week is realistic, and it lines up with the 3 to 5 business days typically given to low-priority requests.

## Setting it up in osTicket

**1. Create the plans.** In the Admin Panel, under **Manage, SLA Plans**, I added Urgent (2 hours), Standard (8 hours) and Planned (40 hours), with overdue alerts turned on.

**2. Set a default.** Under **Settings, Tickets**, I set **Standard** as the default SLA, so no ticket is ever without a deadline.

**3. Attach plans to help topics.** Each help topic got its own SLA. When a user picks "Account locked", the ticket automatically gets the 2-hour Urgent plan and its due time. No technician has to remember to set it.

**4. Let osTicket check the clock.** osTicket marks tickets overdue during its scheduled maintenance run, so I added a cron job on the Ubuntu server to run it every 5 minutes as the web server's user:

```bash
sudo crontab -u www-data -e
```
```
*/5 * * * * php /var/www/html/osticket/api/cron.php
```

`*/5 * * * *` means "every 5 minutes, every hour, every day." Running it as `www-data`, the same account Apache uses, gives it the right permissions on osTicket's files.

**5. Test it.** I opened tickets under different help topics, checked that each one's due date matched its plan, and watched an Urgent ticket turn **Overdue** in the queue once its deadline passed.

## What the reading taught me beyond the setup

Setting up the plans took an evening. Understanding what makes an SLA *good* was the more useful part.

**Promise only what you can deliver.** ManageEngine warns that SLAs which overpromise and underdeliver damage trust in the service desk. ITSM Tools suggests starting with conservative targets, setting commitments the team can meet about 95% of the time, and tightening them as processes improve. ([ManageEngine](https://www.manageengine.com/products/service-desk/automation/what-is-service-level-agreement-sla.html), [ITSM Tools](https://itsmtools.com/learn/sla-examples-for-it-support-templates-and-best-practices/))

**Escalate before the breach, not after.** ITSM Tools describes alerting a supervisor when half the SLA time has passed, involving a manager at 80%, and escalating automatically at 100%. ManageEngine separates **functional escalation**, sending the ticket to a specialist, from **hierarchical escalation**, bringing in management. ([ITSM Tools](https://itsmtools.com/learn/sla-examples-for-it-support-templates-and-best-practices/), [ManageEngine](https://www.manageengine.com/products/service-desk/automation/what-is-service-level-agreement-sla.html))

**Don't inflate priorities.** If everything is marked P1, nothing is. Brocent recommends writing concrete examples of each level into the SLA, so everyone agrees on what "critical" means before an incident happens. ([Brocent](https://www.brocent.com/blog/posts/it-support-sla-priority-levels-p1-p2-p3-p4))

**SLA compliance isn't the whole story.** ManageEngine cautions that judging technicians only on meeting SLAs can push them toward fast but inaccurate closures, and suggests pairing SLA results with customer satisfaction scores. That stuck with me. Closing a ticket on time doesn't help if the user calls back the next day. ([ManageEngine](https://www.manageengine.com/products/service-desk/automation/what-is-service-level-agreement-sla.html))

**Dependencies can break an SLA.** A help desk often waits on someone else, like a vendor, another team, or an approval. Brocent points to internal agreements with those groups, and ITSM Tools recommends building buffer time into resolution targets for exactly this reason. My Offboarding tickets need HR approval, which is part of why I gave them a full week. ([Brocent](https://www.brocent.com/blog/posts/it-support-sla-priority-levels-p1-p2-p3-p4), [ITSM Tools](https://itsmtools.com/learn/sla-examples-for-it-support-templates-and-best-practices/))

## Where my lab setup falls short of a real SLA

Comparing my setup with the reading showed some honest gaps:

- **One clock instead of two.** Each osTicket SLA plan here sets a single deadline, so I'm tracking resolution time but not a separate first response target.
- **The clock runs around the clock.** Real SLAs usually count only business hours for lower priorities, so a ticket opened Friday at 5 p.m. doesn't go overdue over the weekend. Mine doesn't make that distinction yet.
- **No reporting yet.** Real teams review SLA compliance regularly. With a handful of practice tickets, I don't have meaningful numbers.

Knowing these limits is part of understanding SLAs, and they're my next improvements.

## What I learned

- **An SLA is a promise with a clock on it**, and the best ones are realistic, specific, and agreed in advance.
- **Priority equals impact plus urgency.** That's how I decide which ticket to work next, not just which arrived first.
- **Automation keeps the promise.** Attaching SLAs to help topics means every ticket gets the right deadline without anyone remembering.
- **Escalation should happen before a breach**, while there's still time to meet the deadline.
- **Speed isn't the same as quality.** Meeting the SLA only counts if the problem stays fixed.

## Sources

- ManageEngine, [What is a Service Level Agreement (SLA)?](https://www.manageengine.com/products/service-desk/automation/what-is-service-level-agreement-sla.html)
- ITSM Tools, [SLA Examples for IT Support: Templates and Best Practices](https://itsmtools.com/learn/sla-examples-for-it-support-templates-and-best-practices/)
- Brocent, [IT Support SLA Priority Levels: P1, P2, P3, P4](https://www.brocent.com/blog/posts/it-support-sla-priority-levels-p1-p2-p3-p4)
