---
name: onboarding
description: Audit a new beehiiv publication, show what is set up and what is missing, and finish the setup the publisher picks. Use when someone has just signed up, has a new publication, or asks how to get started or set up their newsletter.
---

# Onboard a new publication

These are instructions for you to carry out now, in this conversation, using the beehiiv tools. Nothing runs in the background.

Take a new publication from sign-up to ready for its first send, doing only what the publisher chooses.

1. **Audit first, change nothing.** Find the publication (`list_publications`), and ask which one if there are several. Check the workspace's plan before anything else (`get_workspace`), because several write tools need a paid plan and knowing that up front beats finding out from a failed call. Then check what is set up and what is missing:
   - Name, description, tags, sender and email settings (`get_publication_settings`).
   - A first post, drafted or published (`list_posts`).
   - Logo, brand colours and site theme (`get_site`).
   - Welcome email automation (`list_automations`).
   - Opt-in confirmation email when double opt-in is on (`get_opt_in_email`).
   - Subscribe form (`list_subscribe_forms`).
   - Website pages (`list_pages`).
   - Subscriber count (`get_publication_stats`).
   - Author profile (`list_authors`).
   - Referral program and recommendations (`get_referral_program`, `list_recommendations`).
   - Paid tiers (`list_tiers`).

   If they already publish elsewhere, moving their existing posts in is an item too. A custom domain, a custom sending domain, and a subscriber import cannot be done through the tools, so mark them "do it in beehiiv" and link the step-by-step help article for each, found with the documentation search (`search_documentation`), with `?utm_source=mcp&utm_medium=skill` added to the link. Never pretend to do them.
2. **Show one checklist.** Give a single table grouped into "Should do now" (what a newsletter needs before its first send, in this order: settings, subscriber import if they are moving from another platform, logo, subscribe form, website, welcome email, opt-in confirmation email when double opt-in is on, first post) and "Can do later". The subscribe form and website come before the first post because they bring in the first readers. Columns: item, status (done, missing or partly), and who does it (I can do it here, needs a paid plan, or do it in beehiiv). Keep it short enough to scan.
3. **Let them choose.** Stop and ask which items they want done. Change nothing in the account until they pick.
4. **Do only what they picked.** Ask only for facts the account cannot supply, such as their niche, audience, send cadence, or a site URL to take branding from. Anything that emails readers stays a draft: automations stay inactive and posts stay as drafts. The opt-in confirmation email, publication settings and logo have no draft, so show the new values and save them only after they approve (`save_opt_in_email`, `save_publication_settings`). For the email theme, load `brand-newsletter`. For welcome email copy, load `newsletter-advisor` and follow its welcome email flow. Report what changed, with a link to where they can review each item. If you drafted a welcome email, state plainly that it stays off and sends nothing until they turn it on in the beehiiv automation editor.

Some failures are expected:

- A plan gate is correct behaviour. Mark that item "needs a paid plan" once and move on. Never retry it.
- Before you edit a post's content, read it again so the edit uses the current version. Stale content causes errors.
- On a site still on the legacy website builder, the site tools cannot read or change it. Say so, point the publisher to the migration option in the website section, and leave the website items for beehiiv.
