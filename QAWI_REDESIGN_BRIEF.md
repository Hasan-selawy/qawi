# Qawi Gym Management redesign brief

## Brief for Claude Design

Redesign Qawi, a gym management system for Arabic- and English-speaking gyms. It has three products that should feel related: the public marketing site, the web application, and the iOS/Android app. Use the screen inventory below as the functional specification. Use fictional data in prototypes.

- Create one design system for typography, color, spacing, icons, forms, tables, charts, calendars, status labels, dialogs, sheets, and feedback. Show Arabic right-to-left and English left-to-right layouts, including mixed names, email addresses, prices, weights, dates, and phone numbers. Use the Qawi / قوي identity and allow a gym logo and accent color where custom branding is enabled.
- Design web for desktop and narrow screens, and mobile for touch and safe areas. Keep member screens focused on the next task. Give staff fast search and legible tables, and give long builders and calendars room to work.
- Preserve the roles, gym boundaries, feature flags, and existing user actions below. Distinguish off, unavailable, permission denied, empty, loading, error, and success states. Show validation, confirmations for destructive actions, and progress when work is pending. Use labels alongside color for statuses.
- Show representative populated and empty screens. Prototype the paths from inquiry to onboarding, reception search to check-in, lead to member, expiration to renewal, coach assignment to workout completion, and food logging to daily progress. Include the shared surfaces and the named tabs and dialogs for each journey.

## Product map

| Audience | What they use Qawi for | Surfaces |
| --- | --- | --- |
| Prospective gym owner | Understand the product, inquire, register, and choose a gym license | Marketing and public web |
| Platform Super Admin | Onboard and manage gyms, license tiers, cross-gym member views, and platform sales | Web |
| Gym Admin | Run one gym, manage people and subscriptions, and oversee revenue, classes, and feedback | Web and mobile |
| Receptionist | Find and check in members, handle walk-ins and upcoming expirations, and support gym sales | Web and mobile, with the broader toolkit on web |
| Sales | Follow up with prospects and convert them to members | Web |
| Accountant | See membership finances, revenue, and subscription status | Web and mobile |
| HR | Monitor staff attendance and performance, and record attendance | Web and mobile |
| Coach | Manage assigned members, build workouts, reuse plans, and track training progress and nutrition | Web and mobile |
| Nutritionist | Review member intake and manage goals, meal suggestions, and nutrition plans | Web |
| Member | Check in, follow workouts, track nutrition and progress, book classes, and request renewal | Web and mobile, with additional tools on mobile |

Gym staff operate in their assigned gym. Platform staff work across gyms. Coaches and nutritionists see data within their permissions. Nutrition, class booking, advanced analytics, custom branding, and notifications can vary by gym. Setup and menu behavior can differ between surfaces.

The current identity uses a dark palette with green accents. Staff web pages place navigation beside data-heavy views, while mobile uses role-specific bottom tabs and a stacked layout. The marketing site uses the same brand and an interactive role preview to introduce the product.

## Public marketing site

### Landing page (`/`)

The public site explains what Qawi does and collects interest from gym owners. The navigation links to page sections and offers an Arabic/English toggle and an early-access action. The hero includes a product preview and links to features. The rest of the page covers product capabilities, the problems gyms face, features, role-based previews, Arabic and English support for MENA gyms, day-to-day workflows, FAQs, and a final early-access invitation. Keep interactive role tabs for Gym Admin, Coach, Nutritionist, Receptionist, Member, and Staff / Manager, and keep the FAQ expandable.

**Early Access dialog.** Required fields are full name, email, and gym name. Phone and city are optional. Show validation, submitting, and confirmation. The current marketing form simulates success in the browser. The web registration contact form below uses a separate submission flow.

### Marketing page not found (`404`)

Fallback for unknown marketing URLs. Show the error in the public-site style and provide a clear path back to the landing page.

## Web application

### Shared web surfaces

- **Navigation and account menu.** A role-based sidebar with a collapsible desktop version and an overlay on narrow screens. The top bar contains a language switch, identity, change-password and logout actions, and the notification bell when enabled. The sidebar supports gym-specific branding.
- **Notifications.** The web bell opens a dropdown with message previews and a Mark All Read control. It currently uses sample notifications in the browser. Design populated, unread and empty dropdown states alongside the separate sender's delivery feedback.
- **Password changes and resets.** Separate the signed-in user changing their own password from staff resetting another user's password. Include validation, pending and success states, and the temporary-credential copy flow where supplied by staff tools.
- **System feedback.** Include session loading, role redirect, route not found, offline banner, data loading, empty results, feature disabled, and recoverable screen errors.

### Public and account entry

| Page and route | Purpose and current workflow |
| --- | --- |
| App entry `/` | Routes signed-out users to login and signed-in users to the default workspace for their role. Design the brief session-loading state and destination handoff. |
| Login `/login` | Email and password, show or hide password, sign-in feedback, gym registration and privacy links, and a language switch. Forgot Password opens guidance to contact the gym admin for a reset. |
| Register your gym `/register` | Three steps: gym and admin names, account email and password confirmation, then platform tier and billing duration. Tier cards show prices, included features and limits. The Get in Touch dialog takes name, phone, gym, city, and a message. Include back navigation, validation, and submission feedback. |
| Privacy policy `/privacy` | Bilingual policy with a last-updated date, sections on collection, use, storage, sharing, retention and rights, and support contact information. Make long text easy to scan and read on a phone. |
| Web page not found `404` | Fallback for unknown web app routes. Provide a clear recovery path to the signed-in workspace or login. |

### Gym Admin

| Page and route | Purpose and current workflow |
| --- | --- |
| Dashboard `/admin/dashboard` | Operational overview of members, activity, expiring subscriptions, coaches, charts and recent activity. The expiring metric takes the admin to renewals. Surface the items that need attention today. |
| Members `/admin/members` | Search the directory and filter by all, active, expiring, grace, or expired. Add a member and open an individual member's Info, Subscription, or Coach panels. Include renewal, coach assignment, self-training access, password reset, and member removal with confirmation. |
| Coaches `/admin/coaches` | Review gym coaches and their assigned-member counts. Add coaches and use available account actions such as password reset. The shared Exercise Library provides a coach view with roster and assignment tools. |
| Subscriptions `/admin/subscriptions` | Work the upcoming-renewal list. See member, expiration, and status, then open a renewal form. Show what date or duration changes and the outcome of the renewal. |
| Analytics `/admin/analytics` | Review gym performance through revenue, attendance, and member or workout activity charts and summaries. Advanced analytics has a tier-gated view. Include chart labels and readable data equivalents. |
| Revenue Report `/admin/revenue` | Use a date range to review revenue totals and breakdowns with detailed tables. Show the selected period, empty data, and the advanced-analytics access state. This is the gym admin's reporting screen. |
| Member Reports `/admin/reports` | Review member reports and suggestions. Filter by type or by pending/resolved state, read the submission, and resolve outstanding items. Show sender and submission date where available. |
| Classes `/admin/classes` | Create or edit a class with schedule, coach and capacity details. Review upcoming and cancelled sessions, including bookings against available places. Include the feature-disabled screen and cancellation confirmation. |
| Send Notification `/admin/notifications` | Compose English and Arabic titles and messages. Choose the recipient audience, including one member when applicable, validate the content, and show the delivery result. |
| Membership Pricing `/admin/pricing` | Manage gym membership plans with English and Arabic names and descriptions, duration and price. Create, edit, and deactivate plans. The Renewal Requests tab shows pending requests and lets staff approve or reject them. |
| Gym Sales `/admin/sales` | Manage prospects and follow-ups. Add, search, and filter leads, view pipeline stages, record notes, schedule contact, and convert a lead into a member with account, coach and subscription details. Include the existing quick-renewal flow for a member from Sales. Shared with Sales and Reception. |
| Employees `/admin/employees` | List staff and filter by role. Create an employee with name, email, phone, role and an entered or generated password. Include the temporary credentials panel with copy actions. |

Gym Admin can also access Reception, Finance, HR, Nutrition, and the shared Exercise Library. Give the role clear entry points to these tools while preserving their permissions.

### Reception, Finance, HR, and Sales

| Page and route | Purpose and current workflow |
| --- | --- |
| Reception `/reception/dashboard` | Five tabs. **Overview** shows today's check-ins, live feed, and expiry alerts. **Search** finds members and gives staff check-in and renewal actions. **Add Member** registers walk-ins and displays temporary credentials. **Alerts** lists upcoming and overdue expirations with renewal and WhatsApp contact where available. **Devices** shows biometric devices and enrollment with register-device and enroll-member dialogs. Hardware ingestion availability depends on the deployment. |
| Finance `/finance/dashboard` | Accountant workspace for current, prior and lifetime revenue, average revenue per member, subscription-status breakdown, financial summaries, and a searchable member table with plan, price, expiry, and status. Includes CSV export. Display the reporting period and currency on totals and exports. |
| HR `/hr/dashboard` | Staff totals, present and absent counts, attendance rate, staff directory, coach performance, and monthly attendance report. Expand staff details and surface attendance recording controls. Keep the selected staff member, date and recorded status visible. |
| Sales workspace `/admin/sales` | The same Gym Sales page described above. Sales users land here and reception users can open it from their navigation. Keep prospect follow-up and lead conversion clear even when the rest of the gym-admin menu is absent. |

### Coach and Nutritionist

| Page and route | Purpose and current workflow |
| --- | --- |
| Coach Dashboard `/coach/dashboard` | Assigned-member roster with status filters such as active, inactive and expiring. Review member cards, open a member, and start a workout plan. Give the coach a clear way to spot people needing follow-up. |
| Coach's Member Detail `/coach/members/:id` | Member overview with tabs for **Plan**, **Measurements**, **Attendance**, and **Notes**. Browse the dated workout schedule and inspect or edit a workout day. Review measurements and add an entry, see attendance, and manage coach notes. Keep the member context visible while switching tabs. |
| Create Workout Plan `/coach/plans/create` | Select a member, name the plan, set a start and end date, and populate a calendar with workout and rest days. Open a day editor with exercise search and category filters, then configure sets, reps, weights, rest, and notes as available. Review the schedule before saving. |
| Workout Templates `/coach/templates` | Create, review and reuse workout templates. Name and describe a template, build days, add exercises by day, and apply it to an eligible member with a start date. Include deletion confirmation and a clear distinction between the reusable template and the assigned copy. |
| Exercise Library `/coach/library` | Search exercises and filter by muscle group or category. Browse exercise cards with instructions and media, and show the permitted add, edit, preview and management actions. The admin context adds trainer/roster and assignment views plus available exercise overrides. Include media missing and invalid-link states. |
| Coach Member Nutrition `/coach/nutrition` | Direct-route coach screen with assigned-member selection, nutrition targets, daily intake and log history. The coach menu normally points to the broader Nutrition Workspace below when nutrition is enabled. Keep any decision to consolidate these two experiences explicit in the design. |
| Nutrition Workspace `/nutrition/dashboard` | Staff member list and selected-member detail. Review daily food and water intake, calories and macros against targets, recent logs, suggestions, and nutrition calendar plans. Include set/edit targets, add a meal suggestion, create or activate a calendar plan, open a day, and edit day targets and meal content. Show appropriate controls for the viewer's role and the gym's nutrition configuration. |

### Member

| Page and route | Purpose and current workflow |
| --- | --- |
| Member Dashboard `/member/dashboard` | Home with gym check-in and check-out, attendance streak and totals, today's session, and upcoming days. Offer workout completion or the self-training action based on eligibility. Make attendance distinct from completing a workout. Cover assigned plan, rest day, no plan, and self-training access. |
| Workout `/member/workout` | Shows today's workout and scheduled exercises, including prescribed sets, reps and rest. Members can mark a workout complete and access self-training when eligible. Keep completion, rest day, and no scheduled workout distinct. |
| My Plan `/member/my-plan` | Self-training plan editor. Browse the active schedule, add or edit a dated training or rest day, choose exercises from the library, and manage exercise prescriptions. Include the no-active-plan and self-training-disabled states. |
| Nutrition `/member/nutrition` | Daily nutrition goals and progress, meal groups, logged food and water, with available suggestions or targets. The Log Food dialog offers a food lookup/analysis path and manual entry. Include portion and unit selection, preview, save, expand/collapse, and empty-day feedback. |

### Platform Super Admin

| Page and route | Purpose and current workflow |
| --- | --- |
| Platform Dashboard `/super/dashboard` | Across-gym totals and registered-gym table with the gym's license, owner, member/coach count, expiry and status. Offers gym onboarding, configuration and license renewal, plus entry to the lead tools. |
| Gyms `/super/gyms` | Gym directory and management table. Onboard a gym and its owner, open a gym configuration, or renew a license with tier and expiry. Clearly label the target gym in every dialog. |
| Gym Configuration `/super/gyms/:id` | Manage one gym's feature switches, nutrition workflow, member limit, and branded logo/accent color. Review the gym and owner details, save configurations, and reset the owner's password when necessary. Include saved and failed states and a brand preview/fallback. |
| Leads by Gym `/super/leads` | Cross-gym lead/member overview with totals and searchable, sortable gym summaries. Selecting a gym opens its member list in the same route, with member search, status filters, pagination, and CSV export. Make the currently selected gym, filters and export scope clear. |
| Platform Pricing `/super/pricing` | Manage the SaaS pricing tiers shown in gym registration. Edit bilingual names/features, multi-duration prices, plan limits, highlighted tiers and public pricing-page copy. Include creation, editing and preview of the public-facing content. |
| Platform Sales Pipeline `/super/sales` | CRM for prospective gyms. Switch between pipeline, leads, and follow-ups. Add prospective gyms, record owner/contact details, source, assignee, status, contact notes, and next follow-up. Move leads among stages with the current drag-and-drop interaction and provide a keyboard-friendly stage changer. Gym Sales handles individual prospects. |

### Web source components outside active navigation

- The standalone contact-request list in `src/pages/super/leads.tsx` has pending/contacted filters and contact status actions. The running `/super/leads` route serves **Leads by Gym**. If the redesign calls for a dedicated inquiry inbox, this component describes its current concept.
- `src/pages/super/index.tsx` re-exports the Platform Dashboard. It represents the same screen.

## Mobile app

Route names use Expo Router's group notation. For example, `(member)/index` and `(coach)/index` are different home screens. Parentheses identify a route group in the source. Super Admin, Sales, and Nutritionist have web workspaces. Coaches have their own mobile nutrition tools.

### Shared mobile surfaces

| Screen and route | Purpose and current workflow |
| --- | --- |
| App entry `index` | Splash and session loading, then role-based routing. Signed-out users go to login. Include network/session-recovery feedback where relevant. |
| Sign In `(auth)/login` | Email, password visibility, English/Arabic switch, sign-in feedback, and password help directing users to their gym admin. **Register your gym** opens an inquiry form with name, phone, gym name, and city, with a submission result. This complements the fuller registration flow on web. |
| Notifications `notifications` | Standalone inbox opened from the shared header when available. Each received item shows title, body, and timestamp. Include pull-to-refresh, empty and loading states, and back navigation. |

**Navigation and account controls.** Role-based bottom tabs, screen headers, account controls, gym branding, and notifications should share a visual language. Include change-password forms, confirmation sheets, and toast feedback. Design a usable alternative where an optional tab is locked or hidden by the current gym's configuration.

### Member mobile

| Screen and route | Purpose and current workflow |
| --- | --- |
| Home `(member)/index` | Greeting and gym context, today's attendance/check-in, current or upcoming workout, and a start-workout action. An offline check-in can queue for sync. Show pending and rejected counts and explain what to do with rejected records. Include eligible self-training and no-workout variants. |
| Workout `(member)/workout` | Follows today's prescribed workout. Show exercise and video guidance, set-by-set fields for actual weights and reps, notes, a completed-set counter, and complete-workout feedback. Cover no plan, rest day, upcoming days and an already completed session. |
| Nutrition `(member)/nutrition` | Daily nutrition overview with calorie, protein, carbs, fat and water targets, meal logging and recent entries. Include enabled and locked states, goal editing where available, food lookup or analysis, a manual form, portion units, and water logging controls. |
| Classes `(member)/classes` | Browse upcoming classes with coach, date/time, available capacity, and booking status. Book or cancel a place. Include full, booked, empty, disabled and unsuccessful booking states. |
| Progress `(member)/progress` | See measurement trends, latest measurements, personal records, and workout history with time filters. Add measurements and open workout history details. Use clear units and useful empty-history states for new members. |
| Profile `(member)/profile` | Member identity, gym and subscription status, renewal entry point, password change and sign-out. Include separate forms for filing a report or suggesting an improvement, and show submission success or failure. |
| Subscription Renewal `(member)/renewal` | Review available plans by duration and price. Select a plan, review it, confirm and send the renewal request. Status feedback should make it clear that the gym processes the request. Open from Profile and return there after submission. |
| My Plan `member/my-plan` | Self-training plan and dated schedule. Add a training or rest day, open an existing day, search the exercise library, and add or remove exercises and their prescriptions. Show empty schedule and unavailable self-training states. |

`member/workout` and `member/renewal` are redirect aliases for the corresponding Member screens. Each needs one design.

### Coach mobile

| Screen and route | Purpose and current workflow |
| --- | --- |
| Members `(coach)/index` | Search and filter the coach's assigned roster. View each member's name and status, then open training details. Design this as the coach's primary mobile workspace. |
| Plans `(coach)/plans` | Switch between workout and nutrition plans, see plans grouped or associated with members, and start the relevant builder. Open member details, delete an eligible plan, and access workout templates. |
| Library `(coach)/library` | Browse and search the exercise catalog by category. Open an exercise preview and use eligible add, remove or assignment actions. Make search, category selection and exercise choice work comfortably one-handed. |
| Nutrition `(coach)/nutrition` | Select an assigned member, compare food intake against goals, review recent logs, and set or update nutrition targets. The tab depends on the gym's nutrition setting. |
| Profile `(coach)/profile` | Coach identity and gym, language, change password, and logout. Reuse the staff profile design. |
| Member Detail `member/[id]` | For a selected coached member, inspect the workout schedule and day details, completion, attendance, measurements and notes where shown. Add notes or a measurement, adjust the workout day and its exercises, and handle removal or undo actions with confirmation. |
| Workout Plan Builder `coach/create-plan` | Three-step mobile flow to select one or more members, enter plan name and dates, then build training/rest days. Pick exercises from the library, enter prescriptions, and save, with an option to save a template. Keep previous steps editable and show progress. |
| Nutrition Plan Builder `coach/create-nutrition` | Select a member, add meal rows and details, and save the plan. Support adding and removing meal rows, empty states, validation, and saving feedback. |
| Templates `coach/templates` | List existing workout templates. Open the assignment sheet, pick a member and start date, then assign. Include empty list and delete confirmation. Template creation is available in the plan builder. |

### Gym Admin mobile

| Screen and route | Purpose and current workflow |
| --- | --- |
| Dashboard `(admin)/index` | At-a-glance metrics for the gym and an expiring-member list. Make urgent renewals easy to spot on a small display. |
| Members `(admin)/members` | Search member cards, see subscription/status context, and switch self-training access for a member. Give state changes immediate visible feedback. |
| Coaches `(admin)/coaches` | View the gym's coach directory and coach summaries. Show names, contact/account context and the available member counts. |
| Profile `(admin)/profile` | Admin identity and gym, language, change password, and logout. Reuse the staff profile design. |

### Reception mobile

| Screen and route | Purpose and current workflow |
| --- | --- |
| Dashboard `(reception)/index` | Daily check-in totals, live attendance feed and expiry alerts. Prioritize the desk operator's next action during busy periods. |
| Members `(reception)/members` | Find a member and check them in from the result list. Show membership and check-in status and clear feedback for repeated, successful, or failed check-ins. |
| Profile `(reception)/profile` | Reception identity and gym, language, change password, and logout. Reuse the staff profile design. |

### Finance mobile

| Screen and route | Purpose and current workflow |
| --- | --- |
| Dashboard `(finance)/index` | Membership revenue summary, revenue comparisons and subscription status. Use the same labels and currency treatment as the Finance web workspace. |
| Member Finances `(finance)/members` | Search members and review plan, price, expiry, and membership status in a compact list. Use strong scan cues on narrow screens. |
| Profile `(finance)/profile` | Accountant identity and gym, language, change password, and logout. Reuse the staff profile design. |

### HR mobile

| Screen and route | Purpose and current workflow |
| --- | --- |
| Dashboard `(hr)/index` | Current staff attendance, rates, performance, and attendance trends or reports. Show counts with the date or reporting range. |
| Staff `(hr)/staff` | Search employees and record attendance against a staff member. Keep the current date and selected status visible, with clear success/error feedback. |
| Profile `(hr)/profile` | HR identity and gym, language, change password, and logout. Reuse the staff profile design. |

## States to include in the design handoff

| Flow | Design variants |
| --- | --- |
| Public inquiry and sign-in | Arabic and English, field validation, password visibility, contact-your-admin help, submission progress, success, and failure |
| Membership lifecycle | Pending, active, expiring, grace, expired, inactive, renewal request, renewal decision, and account creation with temporary credentials |
| Attendance and classes | Checked in, checked out where available, already checked in, offline queued/rejected/synced, class booked, full, cancelled, and feature disabled |
| Training | Assigned plan, self-training allowed or unavailable, workout/rest day, plan setup, exercise without media, recording sets, and session completion |
| Nutrition | Disabled, no goals, target set, food search or analysis pending, manual entry, no logged meals, water goal, and editing a calendar day |
| Staff tools | Empty and filtered lists, selected record, validating and saving forms, permission limits, successful exports, and failed data loads |
| Platform administration | Gym provisioning, license changing or expiring, feature toggle save, branded and default gym themes, and platform-vs-gym context |

## Review coverage

The inventory includes all 36 named web routes and the web fallback, all 35 mobile route files including two redirect aliases, and the marketing landing page and fallback. I signed into an isolated local demo and checked the public pages, signed-in web workspaces, and the mobile member experience in Expo's browser preview. The Finance web screen displayed its error fallback during the walkthrough, so its description reflects the screen component. Source review fills in additional drill-downs, mobile staff screens, dialogs, and feature-dependent variants.

## Source map

- Web routes and shared layouts are in `artifacts/qawi-web/src/App.tsx` and `artifacts/qawi-web/src/components/layout/`. Page components are in `artifacts/qawi-web/src/pages/`.
- Mobile screens and navigation layouts are in `artifacts/qawi-mobile/app/`. Shared headers, tab bar and dialogs are in `artifacts/qawi-mobile/components/`.
- Marketing routes are in `artifacts/qawi-marketing/src/App.tsx`. Landing sections and the early-access dialog are in `artifacts/qawi-marketing/src/components/marketing/`.
- `artifacts/mockup-sandbox/` is a developer preview tool for mockups. Its preview URLs are outside the customer-facing screen inventory.
