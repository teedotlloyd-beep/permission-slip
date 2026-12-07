# Permission Slip

**Every AI tool gets a permission slip before it goes to work.**

Hi, I'm Tonieka, a ServiceNow CSA. I built Permission Slip as a portfolio project while studying for my CAD exam. It's a scoped app (`x_2225490_permis_0`) where employees ask for approval before they use an AI tool. A risk rule sorts each request into a tier, the right person approves or rejects it, and approved tools go into a registry that gets reviewed every year. Chappy is my AI Chaperone who answers questions along the way.

> I built this on my Personal Developer Instance (Australia release). All the people, schools, tools and data in it are made up.

🎮 **[Try the live demo](https://teedotlloyd-beep.github.io/permission-slip-demo/)** · 📺 [Walkthrough video](https://teedotlloyd-beep.github.io/permission-slip-demo/video/permission-slip-walkthrough.mp4) · [Demo script](docs/DEMO.md) · [Every challenge I hit](docs/CHALLENGES.md)

---

## The problem

Everybody is trying AI tools right now. A teacher finds a lesson plan generator. A nurse tries an app that writes visit notes. Someone in the front office signs up for a writing assistant to help with parent emails. Most of the time they mean well. They're just trying to save time.

The problem is that a lot of these tools need data to work, and people don't always stop to think about what they're putting in. Some tools touch student, customer or health information. Some keep what you type and use it to train their models. Some get used to help make decisions about real people, like grading, scheduling or who gets follow-up. And most of them never get looked at by anybody before they're in use.

When I looked at how a review usually happens, I kept seeing the same four problems:

**1. There's no front door.**
People ask in emails, chats, or in the hallway. Some don't ask at all. So nobody really knows how many AI tools are being used, who's using them, or what data they touch. You can't protect data you don't know is going somewhere.

**2. Everything waits in the same line.**
A spelling game and a tool that reads health records go to the same person and wait just as long. The safe requests clog up the queue, reviewers burn out, and people get tired of waiting and just use the tool anyway. A blanket "no AI" rule doesn't fix this either. It just pushes it underground.

**3. There's no record.**
The decision lives in somebody's inbox, or nowhere. If a tool gets rejected, the person often doesn't know why or what they'd need to change. And when an auditor or leadership asks "who approved this, when and why?", nobody can answer.

**4. Nobody checks back.**
Once a tool is approved, that's usually it. Vendors change their terms, tools add new features, and what was safe last year might not be safe now. If a tool does something wrong, like making something up or showing data it shouldn't, there's no easy way to report it and get it looked at again.

**Who this hurts:**

| Who | What it's like for them today |
|---|---|
| Employees | They don't know who to ask or how long it'll take, so they either wait forever or skip asking |
| Managers and reviewers | Every request lands on them the same way, with no context and no way to tell what's risky |
| IT and security | They find out about tools after the fact, sometimes after something already went wrong |
| Leadership and auditors | They can't show which AI tools are approved, who approved them or why |

## My solution

I didn't want to build something that just says "no." I wanted it to be easy to do the right thing. Every AI tool goes through the same path, but safe tools get through fast and risky tools get a real review.

**1. One front door anybody can use.**
There's one portal (`/ps`) with a **Request a Slip** form. Any employee who can log in can use it, no special role needed. I made that choice on purpose: if people need a role just to ask, they won't ask. The form asks plain questions: what's the tool, who makes it, what's it for, who uses it, and what kind of data it touches. Before they even submit, people can ask **Chappy** or check the **Help Center** to see what tier their tool will probably be.

**2. A risk tier decides who reviews it.**
A business rule scores every request as soon as it's submitted, based on the data and how the tool is used:

| What the tool does | Points |
|---|---|
| Touches internal data | +1 |
| Has an external audience | +2 |
| Touches customer data | +3 |
| Helps make decisions about people | +3 |
| Touches health data | Always **High** |

| Tier | Points | Who reviews it |
|---|---|---|
| **Low** | 0 to 2 | Nobody needs to. It's approved automatically in seconds |
| **Medium** | 3 to 5 | The requester's manager |
| **High** | 6 or more, or any health data | The **AI Review Board** |

That way reviewers only spend time on requests that actually need a person, and the low-risk stuff doesn't sit around.

**3. Every decision gets written down.**
Every outcome, even the automatic ones, is saved as a **Review Decision** that says who decided, when and what they decided. Reviewers can approve, approve with conditions, or reject, and they **can't reject without writing a reason**. When a reviewer decides, the requester gets an email, and they can follow their request on the **Approval Journey** tracker on the home page. Auditors get read-only access and a dashboard, so they can answer "who approved this and why?" without asking anybody.

**4. Approved tools stay on the radar.**
When a tool is approved, it goes into the **AI Tool Registry** with its owner, the data types it's approved for, and a review date one year out. A job runs every night and flags anything past its review date. And if a tool does something wrong, anybody can click **Report an AI issue** (the "Oops" button). That tool goes under review right away, without waiting for anybody to notice.

**What changes for each person:**

| Who | What it's like with Permission Slip |
|---|---|
| Employees | One place to ask, a quick answer for low-risk tools, and a clear reason if it's a no |
| Managers and reviewers | They only see the requests that need them, already scored and with the details they need |
| IT and security | Every tool is in one registry with its data types, owner and next review date |
| Leadership and auditors | A dashboard and a full history of every decision |

> This is a portfolio project, so I haven't measured results with real users. These are the outcomes I designed it for.

## How it works

1. **Request.** An employee goes to the portal and fills out **Request a Slip**: tool name, vendor, purpose, who uses it, and what data it touches.
2. **Score.** A business rule scores the request and sets the **risk tier**:
   - **Low:** approved automatically
   - **Medium:** goes to the requester's manager
   - **High:** goes to the **AI Review Board** group
3. **Decide.** Approvers approve or reject from the portal (a note is required to reject) or from the **Permission Slip Review** workspace. Every outcome becomes a **Review Decision**.
4. **Register.** Approved tools go into the **AI Tool Registry** with their approved data types and a review date one year out.
5. **Keep watching.** A nightly job flags tools that are past their review date. Anyone can report an **AI Incident** ("Oops") if a tool messes up, and that tool goes under review right away.

## Roles

| Role | What they can do |
|---|---|
| *(any logged-in employee)* | Submit a slip and see their own slips |
| `requester` | Everything above, plus browse the Registry, read the Help Center and report AI issues |
| `reviewer` | Includes requester. Approve or reject, use the Review workspace, write KB articles |
| `auditor` | Read-only access to requests, decisions, the Registry and the dashboard |
| `governance_admin` | Includes reviewer and auditor |

## Tables

| Table | Number | Notes |
|---|---|---|
| AI Tool Request | PSR | Extends Task, so it gets approvals, states and work notes |
| Review Decision | PSD | One for every decision: Approved, Approved with conditions or Rejected, made by a Person or the System |
| AI Tool Registry | (none) | Approved tools, owner, status, approved data types and review dates |
| AI Incident | PSI | "Oops" reports linked to a tool in the Registry |

## How I built it

| Area | What I used |
|---|---|
| Risk scoring | Before business rule. Risk fields are read-only in the dictionary and with a UI policy |
| Routing and approvals | Flow Designer: **Route AI tool request** and **Add approved tool to registry** |
| Notifications | "Permission Slip decision" email to the requester |
| Security | 4 roles with containment, own-record ACLs, a create ACL that only needs you to be logged in, a before-query rule, and runtime access set to **Enforcing** |
| Employee portal | Service Portal `/ps` with my own theme, home page, record producers in an "AI Tools" catalog category, My Slips, Registry, a branded login, header menu, footer and a guided tour |
| Phone and tablet | Bootstrap layout plus my own media queries on the hero and widgets. Tested on iPhone SE, iPad Air (both ways) and desktop |
| Custom widgets | **Approval Journey** tracker, **Chappy Bubble**, and **Permission Slip Approvals** (approve or reject with a required note) |
| Reviewer workspace | Configurable Workspace in UI Builder with its own Next Experience theme that only reviewers see, plus score cards, a chart and an approvals list |
| Knowledge | KB **Permission Slip Help** (6 articles) with user criteria |
| Chat | Virtual Agent keyword topics with Chappy's own branding |
| Integration | CSV import set and transform map into the Registry (coalesce on name, owner matched by email) |
| Automation | Scheduled Script Execution **Flag tools due for review**, runs daily |
| Reporting | Platform Analytics dashboard **Permission Slip Overview**, shared by role |
| Testing | ATF test **Low request is auto-approved** (5 steps, passes with Enforcing on) and a role-by-role impersonation retest |

## Screenshots

_Coming in `/screenshots`:_

1. Portal home page (hero, Chappy bubble, tiles, Approval Journey)
2. Request a Slip form
3. My Slips
4. Approvals widget with the reject note
5. Review workspace (plum theme)
6. Permission Slip Overview dashboard
7. Chappy chat
8. ATF result: 5/5 Success

## Want to install it?

1. **App files:** in Studio, choose **Import From Source Control** and point it at this repo.
2. **Knowledge base:** import the XML files in `/data/kb` (right-click a list header → Import XML).
3. **Registry data:** load `/data/registry-seed.csv` with the transform map **Registry Seed to AI Tool Registry**.
4. **Things that don't come with source control:** create the test users and the **AI Review Board** group, and give people the Permission Slip roles.
5. **Testing:** set `sn_atf.runner.enabled` to true, then run **Low request is auto-approved**.

## What it can't do yet (v1.0)

- People without a role can submit and track slips, but they can't report AI issues yet. The "Report an AI issue" link still shows for them.
- Chappy uses keyword topics, because Now Assist and NLU weren't available on my PDI.
- The chat greeting is a Global UI message that my other app on this instance uses too, so it doesn't come with this app.

## Challenges

I kept a log of every problem I ran into. There are 52 of them, each with what caused it, how I fixed it and what it taught me for the CAD. The whole list is in [docs/CHALLENGES.md](docs/CHALLENGES.md). These are the ones that taught me the most:

| What happened | What I learned |
|---|---|
| My workspace chart said 2 requests were pending, but my score cards said 0 | A Task's **Approval** field stays "Requested" even after the task is closed. If you want open work, filter on **Active** |
| I made my workspace theme the default and my whole PDI turned plum | Next Experience themes come from the app shell. A **UX Parent App Theme** row with an audience lets you theme just one app |
| A user with no role could still see a menu link to a table they couldn't open | Hiding a link isn't security. ACLs protect the data, and menu conditions (`gs.hasRole`) just keep the screen clean |
| My ATF test finished before the approval flow did | A **Record Validation** step with a timeout works as a "wait for the flow" step |
| Chappy's chat showed my other bot's name | The Virtual Agent **Bot Profile** points to Live Profiles, not users, and the branding comes from a branding key |
| My imported dates came in blank | Import set date maps need the exact format (`yyyy-MM-dd`) |
| I got "Granted cross scope privileges" banners the first time I submitted | **Runtime access tracking** logs every cross-scope call. Check that list before you switch to Enforcing |

## What's next

None of this is built yet. It's what I'd like to add next, grouped by release.

**Version 1.1: fix what's missing**
- Let people without a role report AI issues.
- Move Chappy's greeting into the app so it doesn't depend on a Global UI message.
- More ATF tests: Medium and High routing, the note-required-to-reject rule, and an ACL test for each role.
- **Delegation:** if a reviewer is out, their approvals go to a backup so nothing sits.

**Version 1.2: make reviews smarter**
- **Duplicate check:** when someone requests a tool, show them approved tools that already do the same thing ("We already approved Spelling Bee Buddy, want to use that?").
- **Review deadlines:** an SLA of 2 business days for Medium and 5 for High, with time-to-decision on the dashboard.
- **Required documents for High:** the vendor's privacy policy or data agreement has to be attached before the board reviews it.
- Move the risk scoring into a **Decision Table** so admins can change it without touching code.
- Track **Approved with conditions** as follow-up tasks with due dates.
- A vendor risk questionnaire for High tier tools.

**Version 1.3: keep track after approval**
- **Guidelines sign-off:** after approval, the requester confirms they read the AI use guidelines before they use the tool.
- **Who's using it:** people can "join" an approved tool, so the registry shows how many people use each one.
- When a tool hits its review date, open a renewal request automatically instead of just flagging it.
- **Retire a tool:** a flow that retires a tool and lets everyone who uses it know.
- **CMDB and Software Asset Management:** approved tools become real software records, so IT can track licenses and cost.

**Version 2.0: AI, mobile and Employee Center**
- Rebuild Chappy on **Now Assist** so he can answer from the Help Center.
- Give reviewers an AI summary of the vendor's privacy policy.
- **Now Mobile:** reviewers approve from the ServiceNow mobile app.
- Notifications in Teams or Slack.
- Move the portal into **Employee Center** so it sits with the rest of HR and IT.

## Live demo

🎮 **Try it:** [Permission Slip demo](https://teedotlloyd-beep.github.io/permission-slip-demo/)

📺 **Video:** [Watch the 2-minute walkthrough](https://teedotlloyd-beep.github.io/permission-slip-demo/video/permission-slip-walkthrough.mp4) (recorded on my clickable demo, with captions and a little theme song)

The video follows my [demo script](docs/DEMO.md):

1. **Penny** asks Chappy which tier her tool will be, then requests a Low risk tool and gets approved right away.
2. Penny requests a High risk tool. **Delores** from the AI Review Board rejects it in the portal and has to write a reason.
3. **Rex**, Penny's manager, approves a Medium tool, and it shows up in the **Registry** with a review date.
4. Penny reports a problem with the **Oops** button, and that tool goes under review.
5. **Delores** opens the Review workspace, and **Gerald** the auditor opens the dashboard in read-only mode.
6. It wraps up with how everything is locked down by role, plus my ATF test that checks the main path still works.

My PDI goes to sleep when nobody's using it, so I made a **[clickable demo](https://teedotlloyd-beep.github.io/permission-slip-demo/)** you can try anytime. It's a copy of my portal that runs in your browser with sample data. Use **Viewing as** to switch between Penny, Delores, Rex and Gerald, or click **Guided tour**. If you want to see the real thing on ServiceNow, reach out and I'll walk you through it.

---

Built by Tonieka Lloyd · ServiceNow CSA · CAD candidate
