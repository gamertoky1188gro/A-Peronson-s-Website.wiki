# HOLD — Buyer Business/Settings Restructure (waiting on buyer reply)

## Status
CORRECTED 2026-09-25 ~21:33 — buyer voice notes: we 100% misunderstood. Awaiting buyer OK on corrected understanding below. No code.

## Buyer correction (voice, paraphrased)
- The settings/cards under discussion are NOT "business card" contents. Do NOT put them under any Business tab.
- Business = partner network, owner dashboard, rating etc. Current arrangement acceptable — DO NOT TOUCH. Future updates = later discussion.
- Container name: "Account Hub" (more professional/scalable for B2B than "Personal Hub").
- Stay where we are; don't drift toward restructuring the business side.

## Video-audit batch DONE 2026-10-05 (uncommitted; vite build passes)
- Own-profile action buttons hidden on FactoryProfile + BuyerProfile (visitors still see Contact/Follow/Connect; owner sees Edit profile).
- OrgSettings tab bar: touch-action pan-x + momentum scroll.
- Feed KPI → 3-col compact grid on mobile; OwnerDashboard KPI → 2-col grid + tightened cards.
- FeedManagement split into Create a Post / Your Posts tabs (form+preview vs list).
- Vanity "N days left" badge now shows only when expiring/expired.
- Upload failure diagnosed (not fixed): avatars/covers stored on local disk (`server/uploads`, express.static) — Render's filesystem is ephemeral, files vanish on restart/redeploy. Real fix = object storage (S3/R2/Cloudinary) + credentials; needs buyer decision.
- Deferred: cold-start timeouts (infra/keep-alive), full profile re-architecture (conflicts with Sept 26 locked tab decisions — needs buyer call).
Plan: `docs/plans/2026-10-03-buyer-final-directives.md`. All frontend + chatbot-guard work complete:
1. Settings entry at menu bottom (Support group + mobile footer) → `/org-settings`.
2. Standalone `/org-settings` trimmed to profile/theme/security/notifications/verification; embeds keep all tabs via new `initialTabProp`.
3. OwnerDashboard: Automation/Assistant/Branding tabs (embedded OrgSettings), "Subscription & Billing" rename, billing link fixed (`/owner?tab=subscription`).
4. Boosts tab removed; per-post Boost button → new `/boosts/:id` Boost Details page (create + list).
5. Org name policy: 90-day lock + verified→re-upload CTA (client-side; server enforcement = follow-up).
6. My Profile → public profile URL by role; public Factory/Buyer pages got Edit-profile link back (single destination loop).
7. Profile tab: Privacy strip on top, Contact trimmed, Password moved to security tab.
8. Guards: `/chatbot/settings` GET+POST now owner/admin/buying_house/factory only (was any-authenticated-user). Members/permissions/assistant-rules already guarded; agent Sub-IDs per-user scoped by design.
9. Video batch: homepage hero items clickable (/feed//search//agent); HelpCenter sidebar search now live-filters FAQ + jumps to FAQ; support email → gartexhubsupport@gmail.com; light-mode buttons verified OK.
- Blocked/follow-up: logo apply (no asset files received), server-side name-lock enforcement, slow-scroll perf pass, full test suite (pre-existing Redis/DB env failures, identical on clean tree).
- Buyer: Account/Profile restructure has no completion update since Sept 27 plan-confirm (~106h), only filter-fix reported. Feels work is faked/stalled; AI-analyzed chats; tone personal/abusive at times (also admits his tone kills motivation — two-sided).
- Fair core: filter restore DONE (verified build); Account Hub NOT built — genuinely blocked on his shifting OKs (concept revised 3-4x, last ask "OK bolen" never answered, then new directives). Our fault: no proactive status ("blocked on your OK") in the gap.
- New inputs: GartexHub logo selected (2 variants, "Every Thread Connected") — apply; gartexhubsupport@gmail.com created — use; slow scroll/perf complaints — investigate; Google shows no Gartexhub brand — SEO gap; FactoryProfile (Premier Textile Mills) design praised — preserve.
- Response strategy: no defensiveness, own the comms gap, state facts briefly, commit build start + daily updates, rejoin group.
- Buyer: feed Filter option with sub-options was gone; asked to bring it back.
- Root cause: commit 40000a5 (Sep 16) removed Filters button + "Filter by Category" panel, claiming tabs suffice (tabs filter entity type, panel filters garment category — different axes).
- Restored in `src/pages/MainFeed.jsx`: Filters button (Filter icon) + panel with 9 sub-options (All categories, T-Shirt, Polo, Denim, Hoodie, Sportswear, Knitwear, Woven, Outerwear) + click-outside close. Biome errors pre-existing (baseline fails too). `vite build` passes (59.5s).
1. Settings option at very bottom of menu: Theme, notification on/off, security. Nothing else.
2. My Profile stays at top where it is; restyle LinkedIn-inspired (idea only), mobile friendly; keep rating/about/gallery video; public profile per screen record.
3. Org name policy: normal accounts 90-day rename lock; verified accounts must re-upload documents (trade license etc. must match).
4. General Info concept is 100% wrong — kill it. Chatbot enable/disable out of it (chatbot control = owner console).
5. Owner dashboard subscription entry renames to "Subscription & Billing".
6. Renamed General Info lives in owner dashboard as Branding (placement follows function).
7. Profile page cleanup: remove random unnecessary items; privacy policy already exists elsewhere — no duplicate.
8. Video bug list queued (search icon/suggestions, inactive homepage items, light-mode button text, dead toggles) — the held "search subject".
9. Buyer frustrated, indecisive ("all concepts 100% wrong") — confirm each point back, no new invention.
1. My Profile = LinkedIn-style (idea only, not copy), mobile friendly. Keep rating, about, gallery video. Public profile per his screen record.
2. Billing / verification / contact = separate options, separate places. Privacy sits directly atop profile; remove from settings.
3. Agent mgmt, new-agent creation, permissions, chatbot, auto-reply = owner-console-only. Audit whether clients can reach these externally.
4. Settings keeps ONLY: password, 2FA, account lock etc.
5. Hamburger My Profile + sidebar public profile = ONE destination.
6. Restore FactoryProfile Page beauty; bottom texts are important.
7. Asked buyer for text instead of audio (or keyboard STT).
- Asked for the planned card list; he will organize step one after eating.
- STT direction: verification OUT, billing OUT, contract possibly under Communication menu (hamburger > communication > notification/chat area), team management → owner dash/console (why would team be in settings?). 5-7 fitting cards may stay inside something named settings; rest go outside/elsewhere. Renaming profile→account-hub alone is no solution; return to the real problem (profile holding general-info-to-billing is illogical; settings holding everything is illogical).
- 13-card flat list sent to WhatsApp input (unsent at time of writing); awaiting his grouping.

## Buyer reply (2026-09-25 20:58)
- Privacy: "privacy এর জন্য একটা কার্ড থাকবে" — Privacy gets its own card (no deletion).
- Assistant Knowledge + Theme: "এই দুইটার জন্য আপনি যেমন ইচ্ছা সুন্দর করে করেন" — our discretion, do nicely.

## Buyer reply 2 (2026-09-25 21:04-21:07, paraphrased)
- Grouping idea is good, BUT stuffing 9 features inside one Business box is madness — Business must hold only business-related things.
- Keeping cards where they currently sit will get huge and ugly.
- Supports our design thinking — asks us to invent a container/layout where cards sit separately and cleanly.

## Design direction (to propose)
- Top-level segmented nav: Business | Personal Settings (tabs, not one giant box).
- Business tab holds ONLY business cards (8 buyer cards + Privacy if scoped to business-profile privacy).
- Personal tab holds Security, Notifications (personal), Appearance/Theme.
- Assistant Knowledge as admin-only section inside Automation and messaging.
- Card grid (2-col) per tab; one card focus at a time — no giant scroll wall.

## Buyer instruction (summary)
- Concept image defines 10 cards; implement buttons + inner features exactly as shown.
- Current profile-option content on website is wrong; replace with this structure.
- Concept is placement guidance, NOT a deletion list — delete no features.
- Where knowledge was zero, buyer explained where each thing should live.

## Buyer concept (10 cards)
Business (company-wide, shared) — 8 cards:
1. Profile and branding — Display name, logo, bio, cover
2. Company info — Years, processes, export ports
3. Automation and messaging — Chatbot, auto-reply, rate limits
4. Team and permissions — Agent IDs and access levels
5. Verification — Documents and credibility
6. Contracts — Signed contract PDF files
7. Billing — Subscription, wallet, boosts
8. Notifications — Business alerts and preferences

Settings (Personal, per login) — 2 cards:
1. Security — Password, 2FA
2. Notifications — My alert preferences

## Current OrgSettings (12 tabs, `src/pages/OrgSettings.jsx:223`)
general, profile, theme, privacy, verification, branding, security, members, subscription, boosts, notifications, assistant_knowledge.

## Known mapping questions (pending buyer reply)
Q1 (sent, Banglish): Theme / Privacy / Assistant Knowledge not in buyer's 10 cards — merge into closest match (A), keep as extra cards (B), or buyer specifies placement (C)? Awaiting A/B/C.

Likely follow-ups (not yet sent):
- Contracts card: embed/link ContractVault (`src/pages/ContractVault.jsx`) vs new list of signed PDFs?
- Notifications split: existing single notifications tab → Business alerts vs My alert preferences — confirm division rule?
- General/Profile/Branding → Profile and branding + Company info split rule?
- Members tab → Team and permissions (Agent IDs + access levels) — confirm same data?
- Security tab scope: currently has Password, WebAuthn keys, Active Sessions, Account Lock, Data & Account Control — all stay under Settings>Security or split?

## Rule
No code changes on this task until buyer replies + design approved (brainstorming HARD-GATE).
