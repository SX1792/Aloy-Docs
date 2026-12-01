# Aloy changelog

What changed in each Aloy release, newest first.

## v0.7.2 — 2026-12-01

Small improvements to the login page and the invitation email.

### Changed

- **"What's new in Aloy" lists releases.** The login and sign-up pages show
  one line for each release: its version, its date and a short summary. Select
  a release to read its full notes on the Aloy website.
- **The invitation email shows the Aloy logo.** It showed the name as text.

### Fixed

- The list "What's new in Aloy" no longer shows formatting characters.

## v0.7.1 — 2026-12-01

Corrections to Setup, invitations and new workspaces.

We found them in the first sign-ups on v0.7.0. Aloy email now comes from Aloy.

### Changed

- **Aloy email comes from Aloy.** Invitations, collaborator notices and
  sign-in emails come from `noreply@mail.usealoy.com`, and a reply reaches
  our support team.
- **A new invitation email.** It names who invited you and to what, has one
  button, and says which email address to sign in with.
- **Find your timezone by typing.** In Setup and in Settings, type a city or
  an offset. With no search text, the list shows one city for each usual
  offset.
- **Add people when you create a workspace.** The New workspace panel lists
  the people of your organization; pick them and their role, and they get
  access when the workspace is created.

### Fixed

- The profile step of Setup now names the account you signed in with, and a
  Slack sign-in brings your Slack photo.
- The invitation page has one Continue button and works with every sign-in
  method, not only Google.
- In the New workspace panel, the name field no longer fills the whole panel.
- In Organization › Members, the column headers stay visible while the Invite
  panel is open.

## v0.7.0 — 2026-12-01

Donna, Account Health, Credits and a new sign-up.

Donna now answers in your AI sessions, Account Health shows who matters at each
account, and you can pay for Aloy with Credits. Signing up is new: sign in with
Google, Microsoft or Slack, and after we approve your company, Setup takes you
through your organization, your first workspace and your team.

### Added

- **Donna answers in an AI session.** She reads your workspace (accounts,
  issues, contacts, segments, feature requests and the knowledge base), shows
  what she reads while she works, and lists her sources. She changes nothing
  and sends nothing; a reply to a customer is a draft on the issue. Each
  request shows how long she worked and its Credits (1, 4 or 12). At the cost
  limit of one request she continues as a new action and you can stop her; at
  60 Credits she asks first, and an Admin can lower that number.
- **Memory in four places.** Account Memory, Contact Memory, your own
  preferences for Donna, and Workspace Memory that Admins keep for the whole
  team. Donna reads it and proposes new Memory for you to approve.
- **Help improve Donna.** Under Workspace › General › Donna, an Admin chooses
  if Aloy may use the workspace's data to improve Donna. It is on by default,
  and the data stays in the EU.
- **Account Health.** Set a Health score on each account, or let Aloy
  calculate it from the people you talk to: each Contact's Vibe, Risk and
  Buying role. Scores get labels (Healthy, At risk, Urgent) that you can use
  in Segments, and a "Score changed" workflow trigger.
- **Relationship map.** The Humans tab of an account places each person by
  influence and health, draws who reports to whom and who works together, and
  shows the chemistry. Retire a person who left: they stay on the map for 90
  days and no longer count toward Health.
- **Signals.** Log a call, a meeting or an event that Aloy cannot see on a
  Contact, and read it as Positive, Neutral or Risk.
- **Sign in with Microsoft or Slack.** Besides Google, sign in with a
  Microsoft work or school account or with Slack. Use the same method each
  time. With Microsoft, Aloy may first send you a link to confirm your email.
- **Setup after the approval.** Four steps: your profile, your organization
  (name, timezone, language and Join with a verified domain), your first
  workspace, and invitations for your team. Your 14-day trial starts with
  1,000 Credits when you finish Setup.
- **A Slack channel with the Aloy team for every organization.** Every member
  joins it at any time from **Settings** → **Organization** → **General** →
  **Join on Slack**. Slack emails the invite, and the row shows its status.

### Changed

- **Pay for Aloy with Credits.** **Billing** has a new layout: your balance by
  source and when it expires, your plan with **Change plan**, a Credit history
  you can filter, and your invoices. Every member can subscribe while there is
  no paid plan and buy Extra Credits; owners and organization admins change a
  paid plan. Payment pages open in a new tab. A yearly upgrade gives the
  Credits for the rest of the month at once. Billing shows how to fix a failed
  payment. A refund expires the Credits it paid for, and an open card dispute
  pauses the workspaces until it ends.
- **A new sign-up, log-in and application.** The application is one page and
  asks only for your company name and a few answers. While we review it, join
  the shared Slack channel with our team: Slack emails you the invite, and the
  page shows when you joined. The approval opens Aloy at once.
- **Joining.** After you accept an invitation, you check your profile and Aloy
  opens your workspace. A person in no workspace chooses workspaces and sends
  one request; admins decide each workspace in **Access requests**. Admins can
  invite a person with no workspace, and invite a removed person again.
- **Settings.** Every page groups its settings in trays and has one width. An
  organization admin in no workspace opens the full organization settings.
  **Settings** → **Organization** → **General** shows where your data is
  stored: EU (Frankfurt). The organization name is permanent after Setup.

### Fixed

- Billing shows the prices that the payment page charges.
- Extra Credits on a yearly plan cost the yearly price per Credit.
- A planned downgrade stays when an upgrade is not paid.
- The paused page names an open card dispute.
- Credit history shows refunds and lost disputes as such, not as expired
  Credits.
- The Slack invite on the review page arrives by email, and the page shows its
  status.
- When we approve your company while the review page is open, the page shows
  **Start Setup** at once; before, it could turn dark until you reloaded it.

## v0.6.0 — 2026-11-26

Organizations, a new account page and the Expansion Pipeline.

Your company is now an organization in Aloy that can hold several workspaces
and shares one Credit balance. This release also brings a new account page,
segments that are always current, the Expansion Pipeline, a new Settings and
a clearer layout on every page.

### Added

- **Organizations.** Your company is now an organization that can hold
  several workspaces, for example one for each product. Under **Settings** →
  **Organization**, admins create workspaces, invite people with an
  organization role and access to one or more workspaces, give access, and
  remove people; the owner can transfer ownership. Every member sees the
  workspaces and asks for access to one.
- **Expansion.** Set Potential (0 to 100) and a Sales tandem on an Account.
  The Pipeline shows real Opportunities in a Table and a Board: create and
  edit them, drag a card to change its Stage, Keep or Dismiss what Aloy
  spotted, and Undo every change. An Account's Expansion tab lists its
  Opportunities. Potential has a label (High, Medium or Low) that you can use
  in Segments, and a "Score changed" workflow trigger runs when Potential
  changes. The territory map of the Expansion Overview needs Health, which is
  not available yet, so the Overview shows a placeholder for now.
- **Milestones.** Add a milestone to an account with a date, a category, an
  effect and a note. Milestones show in Memory and on the account's Timeline.
- **Create from the account.** The New menu on an account creates a task, an
  issue, a contact, a milestone, a memory or a callout in a side panel.
- **Segments.** Filter Accounts and Contacts by one or more segments, and add
  selected rows to a static list.
- **Pins.** Pin any page to a new Pinned section of the sidebar. The
  breadcrumb is now a menu to jump to another section or saved view.

### Changed

- **One Credit balance.** All workspaces of your organization spend from one
  Credit balance. **Settings** → **Organization** → **Billing** shows the
  balance, when each group of Credits expires, and the usage of each
  workspace and teammate. Owners and organization admins with no workspace
  can open Billing too.
- **Sign up as an organization.** The signup asks for your organization name
  and your first workspace name, and whether colleagues with your email
  domain join automatically. Once your organization is active, a colleague
  who signs in with that domain joins with no workspace access and asks for
  it.
- **Your workspace is in the web address,** for example
  `app.usealoy.com/acme/home`. Old links still work. With more than one
  workspace, the name at the top of the sidebar switches between them.
- **A new account page** with seven tabs: Overview, Timeline, Issues, Tasks,
  Requests, Memory and Humans. Edit any property from the list on the right.
  Old links to the earlier tabs open the new tab.
- **Contacts get the same grid as Accounts,** with saved views, filters,
  sort, grouping, inline editing and a selection bar. New accounts and
  contacts open in a side panel.
- **Segments are always current.** A dynamic segment shows who matches at the
  moment you open it, can hold accounts or contacts, and can match dates
  relative to today. A segment opens as a members table, and the Segments
  page shows a list with a preview. Account and Contact lists load several
  times faster in a large workspace.
- **Dynamic segments no longer have hand-made exceptions.** Existing
  additions and exclusions made by hand are removed with this release. To
  keep a fixed group, use a static list, or freeze a dynamic segment.
- **A new Settings** with its own sidebar: Organization, Workspace,
  Connections, AI & agents and Personal, and a search. Slack, email and forms
  are in **Connections** → **Channels**: Aloy reads a new Slack channel only
  after you pick its type. Question types are in **Workspace** → **Tags &
  labels**, auto-archive in **Workspace** → **General**. A form can be a
  feature request form. Old settings links open the new pages.
- **AI work is organized in sessions.** A session has its own page, can be
  linked to accounts, issues and other objects with "@", and can be archived
  and restored. Donna does not answer yet.
- **A clearer layout.** The navigation, the page and the AI work panel are
  separate panels; every page has the same header, tabs and cards; text is
  one size larger; small grey text and control edges are easier to read.
  Dialogs, menus, controls and notices work the same way everywhere, also
  with the keyboard.
- **Words.** A person in your workspace is a "teammate"; "agent" now means
  only an AI worker. The "Brain" of an account or contact is now "Memory".
- **Knowledge base and smaller changes.** Create and edit a collection in the
  side panel, undo a delete for a few seconds, and pin the Knowledge base
  pages. A new automation rule asks for a filter instead of matching
  everything.

### Fixed

- "View in Aloy" in a Slack message opens the issue in the correct workspace;
  resending an invitation works; Aloy tells you when it could not send an
  invitation email; saved issue filters are kept for each workspace.
- In **Channels** → **Email**, **Send one for me** verifies the support
  address, and removing the default support address keeps the sender format
  and the signature.
- A workspace activated after July 2026 now has its five default Issues board
  columns.
- Result and failure notices show on every page.
- Browser tabs use one title pattern ("Issues — Aloy") and say Aloy, in
  English; the Slack connection page and several older pages are in English.

## v0.5.0 — 2026-11-26

A new workspace layout, and properties for your records.

This release brings a new workspace layout and one word for the values that
describe your records: property. Accounts and Contacts now show only the
properties Aloy needs, and workflows can react to any Account property.

### Added

- You can share an Accounts view with only yourself, the whole workspace or
  selected teams, and give it an icon. When you change a shared view without
  saving it, the change stays yours until you save or discard it.
- The Contacts list sorts and filters on the properties your workspace
  created, with the same choices as the built-in properties: text, numbers,
  dates, yes/no and option lists. Empty values sort last.
- A workflow can start when any Account property changes, and you can limit it
  to one property. Workflow conditions can also check the properties your
  workspace created.
- A Contact's details show its Slack user ID, so you can see why Aloy linked a
  Slack message to that person. Partner now shows with an Account's name and
  domain.

### Changed

- Aloy has a new layout: a left sidebar that you can dock or hide, a Home
  page, and a right panel that shows the AI work in progress. The Accounts page
  is now a spreadsheet grid that you can edit with the keyboard, with filters,
  sorting, grouping, a choice of shown properties and a calculation row.
- Aloy uses one word for the values that describe an Account, Contact or
  Issue: property. Menus, settings and messages that said "field" now say
  "property". Nothing else changes.
- Accounts no longer show status, type, industry, MRR, ARR, contract value,
  contract dates or auto-renew, and Contacts no longer show phone, Slack email,
  LinkedIn, timezone, role or influence. Create your own properties for any of
  these that your team uses. A new Account asks only for what Aloy needs.
- The "MRR changed" workflow trigger, MRR conditions, the MRR and contract
  workflow presets, and the total MRR on Segments are gone. Use a property of
  your own and the new "Account property changed" trigger instead.

### Fixed

- Decimal, date and date-and-time values of your own properties now save, the
  Accounts grid shows your own property values, and Segment rules on
  multi-select properties now find the right Accounts. The Account overview
  shows the correct number of open issues.

## v0.4.0 — 2026-10-06

A simpler way to authorize Aloy in Slack.

Aloy asks for its full set of Slack app permissions one time. Administrators
can renew that authorization without disconnecting.

### Added

- Workspace administrators can reauthorize Aloy for the connected Slack
  workspace from Connected Services. A canceled or incomplete reauthorization
  keeps the existing connection and its channels.

### Changed

- Connecting Slack now asks a Slack administrator to approve a broader set of
  app permissions. Slack shows the complete list before approval.
- Reauthorization works only for the Slack workspace that is already
  connected. To connect a different Slack workspace, disconnect first.
