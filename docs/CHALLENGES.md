# Every challenge I hit

I kept track of every problem I ran into while building Permission Slip: what happened, what caused it, how I fixed it, and what it taught me for the CAD. There are 52 of them across 16 build sessions. Some of these took me a while, so I hope they save somebody else some time.


## Foundation and logic (sessions 1 to 7)

| # | Challenge | Cause | Fix | CAD lesson | Status |
|---|---|---|---|---|---|
| 1 | App Engine Studio's choice dialog forced a guess, and Decision defaulted to Approved | Choice type (with or without -- None --) wasn't decided up front | Every Choice field spec now states with or without -- None -- and the default | Use "with -- None --" when a person or rule must set it; "without" plus a default when there's a safe starting value | Fixed |
| 2 | A business rule didn't run when a record was updated | The update changed no field values | Change a field value when testing | Business rules fire only on a real database operation | Fixed |
| 3 | The flow didn't trigger on records created before it was activated | Record Created triggers fire only after activation | Create new test records after activating | Triggers aren't retroactive | Fixed |
| 4 | Slide Sidekick and Grade Guru stayed stuck after a flow fix | Running flow contexts keep the version they started on | Use new test records; clean up old ones in session 15 | Publishing a new flow version doesn't change contexts already running | Fixed (closed as Closed Incomplete in s15) |
| 5 | Flow execution times looked hours off | The Run Start Time pill shows UTC | Convert to local time when reading | Know which pills and fields are UTC vs. user time zone | Fixed |
| 6 | Step numbers in the flow changed after adding steps | Flow Designer renumbers steps | Refer to steps by name, not number | Data pills reference the step, so renumbering is safe | Fixed |
| 7 | Approvers couldn't use the classic approval screens | Reviewers don't have the ITIL role | Approvers use /sp?id=approvals (and later the portal Approvals page and workspace) | Role-based access shapes which UI each persona uses | Fixed |
| 8 | Low-risk auto-approval set the wrong Decided on date | The date pill came from the wrong step | Use the trigger's Created date | Pick data pills from the right step | Fixed |

## Service Portal (sessions 8 to 11)

| # | Challenge | Cause | Fix | CAD lesson | Status |
|---|---|---|---|---|---|
| 9 | Images didn't load in the hero HTML | Images uploaded in a scoped app get the scope prefix | Reference them as x_2225490_permis_0.<name> | db_image names follow the app scope | Fixed |
| 10 | Risk of breaking other portals by editing shared pages | Pages like index and ticket are shared by every portal | Built own pages (ps_index, ps_ticket) plus a Page Route Map ticket -> ps_ticket limited to the Permission Slip portal | Never edit shared OOB pages; route instead. An empty Service Portal(s) field applies the route to all portals | Fixed |
| 11 | The portal theme had no header | A Service Portal theme needs a Header widget set | Set Header = Stock Header | Theme = header + footer + CSS variables | Fixed |
| 12 | Page Designer showed "POST method not supported for API" | Still impersonating another user in a different tab | End impersonation, then edit | Impersonation is session-wide | Fixed |
| 13 | Hero art upload showed the whole preview | The preview screenshot was uploaded instead of the art PNG | Hero = HTML + art PNG + swirl PNG, uploaded separately | Know which file feeds which db_image | Fixed |
| 14 | Page Designer had no 8\|4 layout | Layout options vary | Used Container 12 + Container 9\|3 | Containers are flexible; pick the closest grid | Fixed |
| 15 | Logged-out users saw an empty menu on the login page | Menu items were limited to logged-in users | Kept gs.isLoggedIn() on menu items; login page is Public | Menu item conditions are server-side scripts | Fixed |
| 16 | Guided Tour Designer's role list stopped at "s" | The designer's role picker is truncated | Created the tour, then set the requester role on the tour record | When a designer UI fails, edit the underlying record | Fixed |

## Workspace (session 12)

| # | Challenge | Cause | Fix | CAD lesson | Status |
|---|---|---|---|---|---|
| 17 | Theme Builder rejected the logo (too big, then wrong size) | Limits: under 120 KB and at most 400 x 50 px | Made a 138 x 50 px PNG (13 KB) | Check asset limits before uploading | Fixed |
| 18 | Workspace Theme field was greyed out in UI Builder | Workspaces inherit the theme from the Unified Navigation app shell | Temporarily set Permission Slip as the instance default | Workspace theming happens at the app shell, not per workspace | Fixed |
| 19 | Making the theme default turned the whole PDI plum | The default applies to every Next Experience user | Set Coral back to Order 1; gave the Permission Slip row in m2m_app_theme (UX Parent App Themes) Applicability = audience "Permission Slip Reviewer" and Order 0. Admin picks Coral in Preferences | Theme applicability uses role-based audiences; lowest applicable order is the user's default | Fixed (Delores plum, Penny Coral) |
| 20 | New on the theme's UX Parent Applications tab opened the wrong form | That New creates a parent application, not a theme row | Discarded it; used m2m_app_theme.list | Read the form title before submitting | Fixed |
| 21 | The m2m theme row couldn't be opened from the list | No clickable link column | Right-click > Copy sys_id, then open m2m_app_theme.do?sys_id=... | Any record opens by table.do?sys_id= | Fixed |
| 22 | Workspace charts had no hex color option, and Fixed element color showed nothing | Fixed element color reads from the Chart Colors table | Created Chart Colors records (Platform Analytics Administration > Color Settings > Chart Colors) for Risk tier high/medium/low = #B91C1C/#B45309/#15803D | One set of Chart Colors colors a field's values in every chart | Fixed |
| 23 | Risk tier and Risk score are editable in the workspace | The dictionary "Display Read Only" attribute only applies in the classic UI | UI policy "Risk fields read-only" with UI type All | UI policies need UI type All (or Mobile/Service Portal) to reach other UIs | Fixed (UI type field was hidden on the form; the default already reached the workspace) |
| 24 | Workspace record page has only a Details tab | The form has no related lists | Add Approvers and Review Decision > Request as related lists | Workspace tabs come from the form's related lists | Fixed (Approvers + Review Decisions tabs) |
| 25 | Reviewers see "Access Restricted (report_view ACL)" on AI Tool Request charts | AI Tool Request extends Task, and Task's report_view ACLs need ITIL-type roles | report_view ACL on AI Tool Request for reviewer and auditor | A table-specific ACL is evaluated before the parent table's ACL | Fixed (Delores sees charts) |

## Knowledge Base (session 13)

| # | Challenge | Cause | Fix | CAD lesson | Status |
|---|---|---|---|---|---|
| 26 | New knowledge base was readable by anyone and writable by almost anyone | ServiceNow adds default criteria "Any User" (Can Read) and "Has at least one role apart from snc_internal KB" (Can Contribute) | Removed both defaults so only Permission Slip Users (read) and Permission Slip Contributors (contribute) remain | User criteria in a list are OR; Cannot Read always overrides Can Read | Fixed |
| 27 | Pasted article HTML showed up as raw code, and the ===== header line came along | The Knowledge Center block editor treats pasted HTML as text; the source file separates articles with header lines | Paste into the </> code view, without the header line | Rich-text fields store HTML; use source view to paste markup | Fixed |
| 28 | No Annotation tab or Show help field on the catalog variable form, and Tooltip cut the help message short | The variable form layout varies by release; Tooltip is limited to about 40 characters and can't hold a link | Short tooltip "Unsure? See Help Center KB0010004" plus clickable KB links in the record producer Description (code view) | Variable help options: tooltip, help text, example text; the producer Description takes HTML | Fixed |
| 29 | Delores (reviewer) had no Create article button in Knowledge Center | Knowledge Center authoring is tied to the platform knowledge role; Can Contribute alone doesn't add the button | Tested through kb_knowledge.do?sys_id=-1: Permission Slip Help appears in her Knowledge base lookup, so she can contribute | User criteria grant rights on the KB; roles still decide which UIs a user gets | Fixed (tested) |
| 30 | A user with no Permission Slip role (Abel Tuter) still saw the plum theme and menu on /ps | A Service Portal theme belongs to the portal, not the user (unlike Next Experience themes) | Kept as is: ACLs block his data. In s16 the Request create ACL dropped the role for answer = gs.isLoggedIn(), and Request read kept Opened by is Me with no role | UI visibility is not security; ACLs protect the data | Fixed (s16: Abel submitted and sees only his own slip) |

## Chappy and automation (sessions 14 to 15)

| # | Challenge | Cause | Fix | CAD lesson | Status |
|---|---|---|---|---|---|
| 31 | "Granted cross scope privileges" banners on the first Report an AI issue submit | Runtime access tracking is set to Tracking, so first cross-scope access is logged and allowed | One-time banners; switch the app to Enforcing before publish | Scoped apps record cross-scope access; Enforcing blocks anything not granted | Fixed (Enforcing on Dec 6; all 16 grants Allowed; ATF still passes) |
| 32 | Two-word Virtual Agent keywords (like "new tool") weren't allowed | Keywords match single words | Single-word keywords only, and no keyword shared between topics | Keyword topics are the fallback when NLU isn't available | Fixed |
| 33 | Chappy's chat showed Hub-Bud's name and logo | The Default Branding (Global) profile was Hub-Bud | New branding profile permission_slip_chappy, opened with sysparm_branding_key=permission_slip_chappy | Chat branding is chosen by branding key, not by portal | Fixed |
| 34 | Bot Profile lookup had no Chappy, and no Hub-Bud user existed | Bot Profile references Live Profiles (live_profile), not Users | Insert and Stay copy of Hub-Bud's live profile, renamed Chappy with his avatar | Check a reference field's table before creating data for it | Fixed |
| 35 | Every chat opened with "Hi, I'm Hub-Bud" | NeighborHub overrode the global UI message that vaSystem.getGreetingMessage() reads; the Greetings topic is read-only | Edited that sys_ui_message (Global scope) to a neutral greeting for both apps | Global changes don't travel with a scoped app | Fixed |
| 36 | After Report an AI issue, the user landed on an old request's ticket page | Record producer default redirect | producer.portal_redirect = '?id=ps_index' in the producer script | Producers can choose where the portal goes after submit | Fixed |
| 37 | Imported Approved and Next review dates came in blank | Date field maps default to yyyy-MM-dd HH:mm:ss, but the CSV had no time | Date format yyyy-MM-dd on both maps, then loaded the file again (a processed import set can't be transformed again) | Import set columns are strings; date maps need the right format | Fixed |
| 38 | Owner had to match users by email, not name | Reference field maps match on display value by default | Referenced value field name = email; Choice action = ignore so no junk users are created | Choice action: create, ignore or reject when no match | Fixed |
| 39 | Closing stuck requests changed their approvals to No longer required on their own | Built-in Task behavior | Nothing needed | Extending Task brings approval cleanup for free | Fixed |
| 40 | Rejecting on the portal Approvals page gave no message and no place for a comment | The out-of-box Approvals widget removes acted-on items and doesn't prompt for a reason | Confirmed the reject via My Slips (Closed Incomplete); reason posted as a comment on the approval record itself (sysapproval_approver) | Approval state lives on sysapproval_approver; keep the why on your own decision record | Fixed (custom widget ps-approvals on ps_approvals: note required to reject, saved to approval Comments; tested by Delores) |

## Dashboard, testing and publish (sessions 15 to 16)

| # | Challenge | Cause | Fix | CAD lesson | Status |
|---|---|---|---|---|---|
| 41 | Workspace "Pending by Risk Tier" chart showed 2 pending while the score cards showed 0 | The chart filtered on Approval = Requested; closing a request cancels its approval records but leaves the request's Approval field as Requested | Added Active = true to the chart's data source filter | Filter "open work" on Active or State, not on a field that never resets | Fixed |
| 42 | Couldn't find the workspace chart in UI Builder | The workspace Home page is a Dashboard component that shows a Platform Analytics dashboard | Edited the chart through the dashboard's Edit mode | Know which layer owns the content before editing | Fixed |
| 43 | A Platform Analytics dashboard can't be placed inside a portal page | Dashboards live in Next Experience, not Service Portal | Portal menu items (URL type, _blank) with role conditions: Review Workspace = reviewer, Dashboard = reviewer or auditor | Menu item conditions are server-side scripts like gs.hasRole() | Fixed |
| 44 | sn_atf.runner.enabled couldn't be saved from the Permission Slip scope | It's a Global property | Switched to Global, set true, switched back before creating the test | Check the record's scope before editing; create app files in the app scope | Fixed |
| 45 | No obvious ATF wait step for the background flow | Step names vary by release | Record Validation with a 60-second timeout retries until State is Closed Complete | A step's timeout can act as the wait | Fixed |
| 46 | Record Query step defaulted to AI Tool Request | The step inherits the last table used | Changed Table to Review Decision before adding conditions | Read every field on a step before submitting | Fixed |
| 47 | Filtering ACLs by "Role contains requester" found nothing useful | Roles on an ACL live in a related table | Used sys_security_acl_role filtered by Role, then opened each ACL | Many-to-many tables answer "which records have X" | Fixed |
| 48 | Abel (no role) saw the AI Tool Registry link but couldn't read the Registry | Registry ACLs still require requester | Menu item condition gs.isLoggedIn() && gs.hasRole('x_2225490_permis_0.requester'); Roles on the home tile | Hide links to data a user can't read; ACLs still protect it | Fixed |
| 49 | Report an AI issue link shows for everyone, but users without a role can't create AI Incidents | Scope of s16C was "just request" | Left as is; noted as a known limit in the README | Scope decisions should be written down | Open (known limit) |

## Phone and tablet (session 16)

| # | Challenge | Cause | Fix | CAD lesson | Status |
|---|---|---|---|---|---|
| 50 | The hero banner couldn't adjust for phones (300px art with negative margins, 38px title) | All its styles were inline in the HTML widget, and inline styles can't use media queries | Gave the hero classes and moved its styles to ps_index Page Specific CSS with tablet (991px) and phone (767px) media queries | Keep styling in CSS (widget CSS or Page Specific CSS), not inline, so Bootstrap breakpoints can change it | Fixed (tested iPhone SE, iPad Air both ways) |
| 51 | The Approval Journey still wrapped 2 steps per row on a phone while the footer change worked | The phone CSS block never got saved in the widget's CSS field | Re-pasted the @media block at the end of the CSS and clicked Update, then Ctrl+F5 | When one change works and another doesn't, check the saved record before debugging the code | Fixed |
| 52 | On an upright iPad the 4 home tiles stacked one per row | Icon Link columns are col-md-3, which go full width below 992px | Page CSS: col-md-3 at 50% width between 480px and 991px | Page Specific CSS only affects that page, so it's a safe place for layout tweaks | Fixed |
