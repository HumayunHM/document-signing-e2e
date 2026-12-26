# Documenso flow map

What people can do in Documenso v2.23.1, what goes wrong for the business if it breaks, and how hard it is to test. It lists options only: nothing here is chosen, ranked or tested yet.

## How to read it

**Difficulty**

| Level | Meaning |
|---|---|
| Easy | One person, ordinary forms and lists |
| Medium | Several people, emails, files or a fair amount of setup |
| Hard | Fields drawn on the PDF, time passing, or proof inside a file |
| Blocked | Our copy lacks something it needs, named in the row |

**Checked**

| Mark | Meaning |
|---|---|
| Yes | I did it in a running copy of v2.23.1 and saw the result |
| Part | I saw some of it, as the row says |
| No | Taken from the user guide or the code, not tried |

**People**

| Name | Who they are |
|---|---|
| Sender | Has an account, prepares and sends documents |
| Recipient | Gets a link by email. Needs no account. Can be a signer, approver, viewer, assistant (fills in fields for later signers) or CC (gets a copy) |
| Visitor | Opens a public link without being invited |
| Team or organisation admin, manager, member | Share documents and settings, with different rights. An organisation contains teams |
| Developer | Connects another system through the API or webhooks |
| Instance admin | Runs the whole installation |

## 1. Account and sign-in

| ID | Flow | Who | If it breaks | Difficulty | Checked |
|---|---|---|---|---|---|
| A1 | Sign up and confirm the email address | New user | Nobody new can start | Medium: email, and a limit of 3 sign-ups per 3 hours | Yes |
| A2 | Sign in, including a wrong password and an unconfirmed account | Any user | Customers are locked out, or strangers get in | Easy | Yes |
| A3 | Forgot password: get the email, set a new one, old password, link and sessions stop working | Any user | People lose their account, or a thief stays signed in | Medium: email | Yes |
| A4 | Change password while signed in | Any user | A leaked password can't be replaced | Easy | No |
| A5 | Two-factor sign-in and recovery codes | Any user | The extra lock doesn't lock, or it locks out the owner | Medium: the test must generate codes | No |
| A6 | Passkeys: add, sign in, rename, delete | Any user | Same as A5 | Hard: needs a simulated security device | No |
| A7 | See and end other sessions, view security activity | Any user | A stolen session can't be stopped | Medium: two browsers | No |
| A8 | Edit name, avatar and saved signature | Any user | The wrong name or signature goes on documents | Easy, but the signature is drawn | No |
| A9 | Delete account | Any user | Signed records are lost, or personal data is kept | Medium: check what happens to documents and organisations | No |
| A10 | Create an account from the page shown after signing | Recipient | Lost sign-ups | Medium | Part: saw the form |
| A11 | Sign in with Google, Microsoft or another provider | Any user | Those customers are locked out | Blocked: needs an account with the provider | No |

## 2. Prepare and send a document

| ID | Flow | Who | If it breaks | Difficulty | Checked |
|---|---|---|---|---|---|
| B1 | Upload a PDF, and refuse bad, locked or oversized files | Sender | No work can start, or it fails later | Easy | Part: a good PDF only |
| B2 | Put several files in one document | Sender | A file is missing from the agreement | Medium | No |
| B3 | Add recipients and give each a role | Sender | The wrong person is asked to sign | Medium | Yes: signer, approver, CC |
| B4 | Place, move and assign fields | Sender | The wrong person signs, or in the wrong place | Hard: drawn on the PDF | Part: placed and assigned |
| B5 | Set field rules: required, read-only, limits, choices | Sender | Contracts come back incomplete or with wrong values | Hard: drawn on the PDF | No |
| B6 | Add text and images to the PDF (the Contents tab) | Sender | The signed text isn't what the sender wrote | Hard: drawn on the PDF | No |
| B7 | Fields created from `{{signature, r1}}` text in the PDF | Sender | Fields are missing or go to the wrong person | Medium: needs prepared PDFs | No |
| B8 | Send by email | Sender | Nobody knows there is something to sign | Medium: email | Yes |
| B9 | Send without email and copy the links | Sender | Same as B8, or a link goes to the wrong person | Medium | No |
| B10 | Sending is stopped when a signer has no signature field | Sender | People "complete" a document without signing it | Easy | Yes |
| B11 | Document settings: message, language, date format, redirect, allowed signature types | Sender | Wrong wording or dates on an agreement | Medium | No |
| B12 | Attach extra links to a document | Sender | Signers miss supporting material | Easy | No |
| B13 | Leave a draft and come back to it | Sender | Work is lost | Easy | No |
| B14 | Upload a Word file | Sender | Word users can't start | Blocked: needs the conversion service, left out of our copy | No |
| B15 | AI finds recipients and fields | Sender | Slower preparation | Blocked: needs a Google AI account, or a faked answer | No |

## 3. Sign and respond

| ID | Flow | Who | If it breaks | Difficulty | Checked |
|---|---|---|---|---|---|
| C1 | Open the emailed link and sign | Signer | The product's main promise fails | Hard: drawn on the PDF | Yes |
| C2 | Fill in every field type, and be stopped when a required one is empty or invalid | Signer | Incomplete or wrong contracts | Hard: drawn on the PDF | Part: signature, and an optional text field left empty |
| C3 | Type, draw or upload a signature | Signer | The signature is missing or unreadable | Medium: drawing needs mouse movements | Part: typed |
| C4 | Everyone has signed: status becomes Completed and everyone gets the signed PDF | Everyone | No finished agreement, or no copy | Medium: finishes in the background | Yes |
| C5 | The signed PDF is right: signatures, values, digital seal, certificate and audit log | Everyone | It may not stand up in a dispute | Hard: open and check the PDF | Part: downloaded it and saw a digital signature marker |
| C6 | Signing in order: each person waits their turn | Signer, approver | Someone signs before approval | Medium: several people | Yes |
| C7 | Several people share one step in the order | Signer | The next person is asked too early or never | Medium | No |
| C8 | Approve | Approver | Unapproved agreements go out | Medium | Yes |
| C9 | Confirm as viewer | Viewer | No proof that they saw it | Medium | No |
| C10 | Assistant fills in fields for a later signer | Assistant | Wrong values, or an assistant signs for someone | Hard: drawn on the PDF, several people | No |
| C11 | CC gets a copy, only at the end | CC | Early disclosure, or no copy | Medium: email | Yes |
| C12 | Reject: the document stops for everyone and the sender is told | Recipient | A refused contract still goes through | Medium | Yes |
| C13 | Expired link is refused, and the sender is told | Recipient | An out-of-date offer gets accepted | Hard: shortest deadline is a day, and the email job runs every 15 minutes | Part: refused after I moved the deadline in the database |
| C14 | Each person can only fill in their own fields | Recipient | Someone signs for someone else | Hard: also needs direct requests | No |
| C15 | Must be signed in, or enter an emailed code, to open or finish | Recipient | A forwarded link is enough to sign | Medium | No |
| C16 | Must confirm with a passkey, code or password to sign | Signer | Weaker proof of who signed | Blocked: Enterprise licence | No |
| C17 | A signer names the next signer | Signer | The document stalls or goes to a stranger | Medium | No |
| C18 | Inbox of documents sent to me | Recipient with an account | Requests are missed | Easy | No |
| C19 | Report the sender of an unwanted email | Recipient | Abuse goes unseen | Easy | No |
| C20 | Sign with a certificate from an outside provider | Signer | No high-assurance signatures | Blocked: licence and provider | No |

## 4. Manage documents

| ID | Flow | Who | If it breaks | Difficulty | Checked |
|---|---|---|---|---|---|
| D1 | See status and who has signed | Sender | Senders chase the wrong people | Easy | Yes |
| D2 | Search (also with Ctrl+K), filter, sort and page through the list | Sender | Contracts can't be found | Easy | No |
| D3 | Resend, which also restarts the deadline | Sender | Deals stall | Medium: email | No |
| D4 | Automatic reminders | Sender | Deals stall, or people get spammed | Hard: first one is due after a day at the earliest | No |
| D5 | Change recipients after sending | Sender | A wrong address can't be fixed, or a removed person can still sign | Medium | Part: changed an address |
| D6 | Cancel: signing stops, the record stays | Sender | A withdrawn offer can still be signed | Medium | Yes |
| D7 | Delete, which acts differently for draft, pending and completed | Sender | Signed records disappear, or withdrawn ones stay open | Medium | Part: pending only |
| D8 | Download the original or signed PDF | Sender, recipient | No copy when it matters | Medium | Yes |
| D9 | Audit log and certificate pages | Sender | No evidence in a dispute | Medium | No |
| D10 | Duplicate, rename, save as template | Sender | Slower work | Easy | No |
| D11 | Folders: create, move, pin, delete | Sender | Documents seem lost, or go with a deleted folder | Easy | No |
| D12 | Move, cancel, delete or download many at once | Sender | One click damages many documents | Medium | No |
| D13 | Share a "signing card" on social media | Recipient | Small marketing loss | Easy | No |

## 5. Templates and public links

| ID | Flow | Who | If it breaks | Difficulty | Checked |
|---|---|---|---|---|---|
| E1 | Create and edit a template | Sender | Repeated work, repeated mistakes | Hard: drawn on the PDF | Part: created |
| E2 | Create a document from a template | Sender | The wrong person or terms go out | Medium | Part: opened the form |
| E3 | Send to many people from a CSV file | Sender | Hundreds of wrong contracts, or none | Medium: background job | No |
| E4 | Turn on a direct link, and a visitor signs through it | Sender, visitor | Public sign-ups stop | Hard: drawn on the PDF | Yes |
| E5 | Turn a direct link off | Sender | Old terms can still be signed | Easy | No |
| E6 | Share a template across the organisation | Team member | Teams use different terms, or edit each other's | Medium: two teams | No |
| E7 | Public profile page with templates | Visitor | Customers can't find agreements, or see private ones | Medium | No |

## 6. Teams, organisations and access

| ID | Flow | Who | If it breaks | Difficulty | Checked |
|---|---|---|---|---|---|
| F1 | Create, rename and delete an organisation | Owner | Can't set up, or everything is deleted | Easy | Part: created |
| F2 | Create, rename and delete a team, moving its documents first | Admin, manager | A team's contracts are lost | Medium | Part: created |
| F3 | Invite a person, who accepts or declines | Admin, manager, invitee | Colleagues can't join, or strangers do | Medium: email, two people | Yes: accepted |
| F4 | Change roles and remove members | Admin, manager | Leavers keep access | Medium: two people | No |
| F5 | Managers can't act on admins or the owner | Manager | Someone takes over the account | Medium: direct requests | No |
| F6 | Strangers can't see a team's documents | Outsider | A data breach | Medium: direct requests | Part: pages only |
| F7 | Members can't open settings, API tokens or webhooks | Member | Secrets leak | Medium: direct requests | Part: pages only |
| F8 | Documents visible to everyone, managers or admins only | All roles | Salaries or legal papers seen by the wrong staff | Medium: three roles | No |
| F9 | Groups: give many people access at once | Admin | Wrong access for many people | Medium | No |
| F10 | Defaults passed from organisation to team to document | Admin | Wrong rules on every new document | Medium | No |
| F11 | Branding on signing pages and emails | Admin | Looks unprofessional or like phishing | Easy | No |
| F12 | Email settings and a team email address | Admin | Replies go astray | Medium: email | No |
| F13 | Team and organisation analytics | Admin, manager | Decisions from wrong numbers | Medium: known data needed | No |
| F14 | Company single sign-on | Admin, member | The whole company is locked out | Blocked: licence and sign-in provider | No |
| F15 | Send from your own email domain | Admin | Emails land in spam | Blocked: licence and domain | No |
| F16 | Plans, payment and invoices | Owner | No income, or wrong charges | Blocked: licence and Stripe | No |

## 7. API, webhooks and embedding

| ID | Flow | Who | If it breaks | Difficulty | Checked |
|---|---|---|---|---|---|
| G1 | Create an API token, use it, then delete it | Developer | Integrations stop, or a deleted token still works | Easy | Part: created, used, and saw a bad one refused |
| G2 | Create, send and track documents through the API | Developer | Customers' own systems stop sending | Medium | Part: listed documents |
| G3 | One team's token can't reach another team's data | Developer | A data breach | Medium | No |
| G4 | Webhooks: tell another system when something happens | Developer | Customers' systems miss a signed contract | Medium: needs a receiver, and one setting to allow a local address | Part: opened the form |
| G5 | Signing inside another website | Recipient | Customers' own sites can't take signatures | Hard: drawn on the PDF, inside a frame | No |
| G6 | Editing documents inside another website | Developer | Same, for senders | Blocked: licence | No |

## 8. Running the installation

| ID | Flow | Who | If it breaks | Difficulty | Checked |
|---|---|---|---|---|---|
| H1 | Only instance admins can open the admin area | Everyone else | Every customer's data is exposed | Medium: direct requests | Part: a normal user is sent away from the page |
| H2 | Find, edit, disable or delete users | Instance admin | Abuse can't be stopped | Medium | Part: opened the list |
| H3 | Manage organisations, owners and limits | Instance admin | Customers can't be helped | Medium | No |
| H4 | Find and repair documents that never finished sealing | Instance admin | Signed contracts stay stuck | Hard: needs a document broken on purpose | No |
| H5 | Site banner, email servers, plans, tags and rules | Instance admin | Wrong limits, or email stops | Medium | Part: opened site settings |
| H6 | Health page reports problems, such as a missing certificate | Whoever runs it | Outages go unnoticed | Easy | Part: healthy only |

## What affects testing

- **Fields are a drawing.** Signature boxes and other fields are painted on the PDF page (a "canvas"). Playwright can't find them by role, label or text, so a test has to click a position on the page. This doesn't fit section 3 of the [standards](playwright-standards.md) and affects every row marked "drawn on the PDF".
- **Sign-ups are limited to 3 per 3 hours** from one computer, and other sign-in actions have limits too. The app has a setting that turns limits off.
- **Some things take real time.** Expiry emails and reminders come from a job that runs every 15 minutes, on deadlines of at least a day.
- **"Not found" pages still answer 200 (success).** When someone without access opened a team page, the page said "404 Team not found" but the response code was 200. Access tests must check the data and direct requests, not the page's code.
- **Documenso's own tests** cover most areas (216 test files). The biggest groups are the API (53 files), the document editor (31), and sending, signing and the finished PDF (21). I used them to spot risks, not to copy.

## Odd things to look at

I saw all of these in the running app. I haven't decided whether any is a bug.

1. **The wrong person is told they rejected.** Two signers, the first rejects. When the second opens their link, it says "You have rejected this document".
2. **A cancelled document still looks open.** The signer's old link still shows the full signing page. The server refuses the signature, and nothing is saved.
3. **The "⋯" menu closes itself.** In the documents list, the first click after loading the page opened the menu and it closed at once. The second click worked. It happened on all 4 fresh loads, clicking with Playwright. Worth trying by hand.
4. **A rejected document says "Document completed"** in its recent activity.
5. **The user guide says recipients can't be changed after sending.** The app let me change one who hadn't signed.
6. **The text version of the invitation email** runs the accept link straight into the word "Decline", so a copied link can fail. The normal version is fine.

## Where this came from

All for v2.23.1, commit `24f5841`:

- [Page list](https://github.com/documenso/documenso/tree/v2.23.1/apps/remix/app/routes)
- [User guide](https://github.com/documenso/documenso/tree/v2.23.1/apps/docs/content/docs/users)
- [Documenso's own tests](https://github.com/documenso/documenso/tree/v2.23.1/packages/app-tests/e2e)
- A throwaway copy of the app, run on 2026-12-26 from the setup in [pull request 1](https://github.com/HumayunHM/document-signing-e2e/pull/1)

## Every page and its flow

Paths are as they appear in the browser. `*` stands for an ID, name or code, and `/**` for everything below that page. Three flows have no page of their own: C11 arrives by email, and G2 and G3 use the API.

| Page | Flow |
|---|---|
| `/admin`, `/admin/stats`, `/admin/organisation-insights/**`, `/admin/organisation-stats` | H1, F13 |
| `/admin/claims`, `/admin/email-domains/**`, `/admin/email-transports`, `/admin/rules/**`, `/admin/site-settings`, `/admin/tags` | H5 |
| `/admin/documents/**`, `/admin/unsealed-documents` | H4 |
| `/admin/organisations/**`, `/admin/teams/*` | H3 |
| `/admin/users/**` | H2 |
| `/`, `/dashboard` (send you to your documents or to sign-in) | A2 |
| `/inbox` | C18 |
| `/o/*`, `/o/*/settings/general`, `/o/*/settings/teams` | F1, F2 |
| `/o/*/analytics`, `/t/*/analytics` | F13 |
| `/o/*/settings/billing`, `/settings/billing` | F16 |
| `/o/*/settings/branding`, `/t/*/settings/branding` | F11 |
| `/o/*/settings/` and `/t/*/settings/`: document, certificates, reminders | F10, D4 |
| `/o/*/settings/email-domains/**` | F15 |
| `/o/*/settings/email`, `/t/*/settings/email` | F12 |
| `/o/*/settings/groups/**`, `/t/*/settings/groups` | F9 |
| `/o/*/settings/members`, `/t/*/settings/members` | F3, F4, F5 |
| `/o/*/settings/sso`, `/o/*/signin`, `/organisation/sso/confirmation/*` | F14 |
| `/o/*/support` | Not a flow here: contacts Documenso support |
| `/settings/profile` | A8, A9 |
| `/settings/organisations` | F1 |
| `/settings/security` | A4, A5 |
| `/settings/security/activity`, `/settings/security/sessions` | A7 |
| `/settings/security/linked-accounts` | A11 |
| `/settings/security/passkeys` | A6 |
| `/t/*`, `/t/*/settings/general` | F2, F6, F7 |
| `/t/*/settings/public-profile`, `/p/*` | E7 |
| `/t/*/settings/tokens` | G1, F7 |
| `/t/*/settings/webhooks/**` | G4, F7 |
| `/t/*/documents/*/edit`, `/t/*/documents/*/legacy_editor` | B1 to B15, D5 |
| `/t/*/documents/*`, `/t/*/documents/*/logs` | D1, D3, D6 to D10 |
| `/t/*/documents`, `/t/*/documents/f/*`, `/t/*/documents/folders` | D1, D2, D11, D12, F8 |
| `/t/*/templates/*`, `/t/*/templates/*/edit`, `/t/*/templates/*/legacy_editor` | E1 to E6 |
| `/t/*/templates`, `/t/*/templates/f/*`, `/t/*/templates/folders` | E1, E2, E3, E6, D11 |
| `/d/*` | E4, E5 |
| `/report/*` | C19 |
| `/sign/*` | C1 to C3, C7 to C10, C14 to C17, C20 |
| `/sign/*/complete` | C4, A10 |
| `/sign/*/expired` | C13 |
| `/sign/*/rejected` | C12 |
| `/sign/*/waiting` | C6 |
| `/share/*` | D13 |
| `/signin` | A2, A6, A11 |
| `/signup`, `/verify-email/**`, `/unverified-account`, `/check-email` | A1, A3 |
| `/forgot-password`, `/reset-password/**` | A3 |
| `/organisation/invite/*`, `/organisation/decline/*` | F3 |
| `/team/verify/email/*` | F12 |
| `/articles/signature-disclosure` | Not a flow: legal text |
| `/embed/sign/*`, `/embed/direct/*`, `/embed/auth/**`, `/embed/v1/multisign` | G5 |
| `/embed/v1/authoring/**`, `/embed/v2/authoring/**`, `/embed/playground` | G6 |
| `/__htmltopdf/**` (builds the certificate and audit log) | C5, D9 |
| `/api/health`, `/api/certificate-status` | H6 |
| `/api/stripe/webhook` | F16 |
| `/api/webhook/trigger` | G4 |
| `/api/branding/logo/**` | F11 |
| `/api/avatar/*`, `/api/limits`, `/api/locale`, `/api/preferred-team`, `/api/theme`, `/api/user-preferences`, `/ingest/**`, unknown pages | Support other pages, not flows of their own |
