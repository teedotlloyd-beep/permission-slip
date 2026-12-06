# Permission Slip: 5-minute demo script

I record in one browser plus a second browser profile (or incognito) so I can switch users without logging out. Before I hit record, I open each tab below and log in.

| Tab | User | Opens to |
|---|---|---|
| 1 | Penny Fieldtrip (employee, requester) | `/ps` |
| 2 | Delores Tardy (AI Review Board, reviewer) | `/ps` |
| 3 | Rex Recess (Penny's manager, governance admin) | `/ps?id=ps_approvals` |
| 4 | Gerald Gradebook (auditor) | Permission Slip Overview dashboard |
| 5 | Admin | ATF test "Low request is auto-approved" |

**Before recording:** use tool names that aren't in the Registry yet (like *Lunch Menu Helper*, *Field Day Planner*, *Counselor Notes AI*). Close other tabs and turn off notifications.

---

## 0:00 to 0:30 · The problem (title slide or portal home)

> "Hi, I'm Tonieka. Everybody's trying AI tools right now, teachers, nurses, everybody. Some of them are harmless, but some touch student or health data, and most of them never get looked at. So I built Permission Slip on ServiceNow. Every AI tool goes through one front door, gets a risk tier, goes to the right person, and there's a record of it."

Show the portal home: the hero, Chappy's bubble, the four tiles and the Approval Journey.

## 0:30 to 1:15 · Ask Chappy, then a Low request (Tab 1, Penny)

1. Click **Ask Chappy** and type `tier`. Chappy explains Low, Medium and High.
2. Click **Request a Slip**. Fill in *Lunch Menu Helper* with internal data only and submit.
3. Open **My Slips**. The request is already **Closed Complete**.

> "Low risk tools don't have to wait on anybody. The flow approves it, saves a System decision and adds it to the Registry."

## 1:15 to 2:15 · A High request is rejected with a reason (Tabs 1 and 2)

1. Penny requests *Counselor Notes AI* with **health data**. Show that the tier is **High**.
2. Switch to **Delores** and open **Approvals**. Show the notes box, then click **Reject** with no note, and the widget asks for a reason.
3. Type a note ("Health data needs a signed vendor agreement first") and reject.
4. Back on Penny, show the request is **Closed Incomplete** and the note is on the decision.

> "You can't reject without saying why. That way Penny knows what to fix, and an auditor can see the reason later."

## 2:15 to 3:00 · A Medium request goes to the manager (Tabs 1, 3)

1. Penny requests *Field Day Planner* with customer data, so it's **Medium**.
2. Switch to **Rex** (Penny's manager) and approve it with a short note.
3. Open the **Registry** page and show the new tool as **Active** with a review date one year out.

## 3:00 to 3:30 · Something went wrong (Tab 1)

1. Penny clicks **Report an AI issue** in the footer, picks *Field Day Planner*, and submits.
2. Open the Registry again. The tool is now **Under review**.

> "Getting approved isn't the end. A job runs every night and flags tools that are due for review, and anybody can send a tool back for review with one click."

## 3:30 to 4:15 · Reviewers and auditors (Tabs 2 and 4)

1. **Delores** opens **Review Workspace** from the menu: the plum theme, the score cards, the Pending by Risk Tier chart and My Approvals.
2. **Gerald** opens the **Dashboard**: requests by tier, Registry by status, open incidents and requests this month. Open a request to show the form is read-only.

## 4:15 to 4:45 · Proof it works (Tab 5)

Run the ATF test **Low request is auto-approved** and show **5/5 Success**.

> "Everything is locked down by role, cross-scope access is set to Enforcing, and I have an automated test that checks the main path still works."

## 4:45 to 5:00 · Close

> "That's Permission Slip. Every AI tool gets a permission slip before it goes to work. The code, my build notes and all 52 challenges I ran into are on my GitHub. Thanks for watching!"

---

### Recording tips

- **Tools:** Windows Snipping Tool (Record), Loom or OBS. Edit in Clipchamp.
- **Screen:** 1920×1080, browser zoom 110%, bookmarks bar hidden.
- **Upload:** YouTube as **Unlisted**, then paste the link into the README in two places (top line and Live demo).
- **After recording:** close or delete the demo records so the dashboard numbers stay clean.
