---
layout: single
title: "HubSpot Buying Roles: How to Use Them on Deals"
categories: blog
tags:
  - buying roles
  - HubSpot
  - buying committee
classes: wide
date: 2026-12-22 09:00:00 +0100
excerpt: "HubSpot's Buying role is a contact property, not a deal property. How to fill it in, what to do when a role changes per deal, and how to spot gaps."
header:
  overlay_image: /assets/images/posts/2026-12-22_hubspot-buying-roles-on-deals.webp
  teaser: /assets/images/posts/2026-12-22_hubspot-buying-roles-on-deals.webp
  caption:
---

In HubSpot, **Buying role** is a property on the contact, not on the deal. To use it on a deal, associate every stakeholder with that deal, set a buying role on each contact, and check which roles are still missing. If the same person plays different parts in different deals, add a contact-to-deal association label, because the property value stays with the contact wherever they appear.

That is the short version. Below is how to set it up so reps keep it up to date, and what it can't tell you.

## What the Buying role property is

HubSpot describes it as [the role a contact plays during the sales process](https://knowledge.hubspot.com/properties/hubspots-default-contact-properties). Three details matter in practice:

- **A contact can have more than one role.** A VP can be both Decision Maker and Budget Holder.
- **Several contacts can share a role.** Two champions is good news, not a data error.
- **You can add roles, but you can't delete the default ones.**

These are the default options:

| Buying role | What to ask yourself before you pick it |
|---|---|
| Decision Maker | Can this person say yes when others say no? |
| Budget Holder | Does the money come out of their budget? |
| Champion | Do they sell for us when we are not in the room? |
| Executive Sponsor | Is there a senior person who wants this project to happen? |
| Influencer | Does the decision maker ask for their opinion? |
| End User | Will they use it every week? |
| Legal & Compliance | Can they stop the contract over terms or risk? |
| Blocker | Do they gain something if this deal dies? |
| Other | Is there a role we don't have a name for yet? |

If your team uses MEDDICC, note that "Economic Buyer" is not on that list. You can add it as a new option, or agree that Decision Maker plus Budget Holder means the same thing. Choose one and write it down, or half the team will do each.

## How to use buying roles on a deal, step by step

### 1. Associate the people first

A role on a contact who isn't linked to the deal won't help anyone reviewing that deal. Go through the last few calendar invites and email threads and associate everyone who took part, including the person who only joined once and asked about security.

### 2. Set the role from evidence, not from the job title

A CFO isn't always the budget holder, and a friendly contact isn't always a champion. Ask for one piece of evidence per role:

- **Champion:** they got you a meeting you couldn't get yourself, or shared something about the internal process.
- **Decision Maker:** someone else at the account told you this person decides.
- **Blocker:** they raised the same objection twice, or they own the tool you would replace.

If you have no evidence, leave the role empty. An empty field is a question to ask on the next call. A wrong one hides the question.

### 3. Look for the gaps

Read the deal by role instead of by name. Three gaps come up often:

- **No Decision Maker.** You may be selling to someone who has to sell it again without you.
- **A Champion and nobody else.** The deal is single-threaded. If that person changes jobs, it stops.
- **No Blocker.** In a deal with many stakeholders, this usually means you haven't found them yet.

### 4. Tie roles to stages

Agree on the minimum for each stage. For example: a Champion before a deal leaves discovery, and a Decision Maker you have actually spoken to before it goes into the commit forecast. Start with one or two rules. Ten rules get ignored.

### 5. Review roles when something changes

A reorganisation, a new procurement contact or a champion on leave can all change the picture. Two minutes in the pipeline review is enough: "Has anyone's role changed since last week?"

## What if someone has a different role on each deal?

This is the main limitation. Because Buying role lives on the contact, a person who is the Decision Maker on a small renewal still shows as Decision Maker on a large new project where they only advise.

The native way around it is **association labels**, which describe the relationship between two specific records. You can label a contact as "Economic Buyer" on one deal and "Influencer" on another. According to [HubSpot's documentation](https://knowledge.hubspot.com/object-settings/create-and-use-association-labels) (updated December 3, 2026):

- Creating labels requires a Professional or Enterprise subscription and Super Admin permissions.
- You can create up to 50 labels per pair of objects, such as contact to deal.
- Labels work in segments, workflows and custom reports.

A simple rule: use the Buying role property for how the person usually behaves at the account, and labels only when a deal is an exception. Filling in both for everyone is double work, and reps will stop doing it.

## Where Buying Groups and org charts fit in

A list of roles tells you *who does what*. It doesn't tell you *who reports to whom*, and that is often how you find the way from your champion to the person who signs.

HubSpot has a native feature for this, [Buying Groups](https://knowledge.hubspot.com/prospecting/review-stakeholders-with-buying-groups). As documented on October 27, 2026, it lives on the company record, is available with Sales Hub or Service Hub Professional and Enterprise, and needs an assigned Sales or Service seat to edit. You can start from a template, auto-build with AI, or build the chart by hand, and set buying roles on the contacts in it. If you have those seats, try it first.

[Org Chart](https://orgchart.work/), our app, takes a similar idea to the deal, company and contact records. It proposes a chart from the contacts on the deal and their activity, and you correct it by dragging people around. It reads and writes HubSpot's own Buying role property, so there is no second list to maintain. Each reporting line is marked as Confirmed, Likely, Tentative or Grouped, so you can tell a fact from a guess. The AI's proposal is a starting point: check it before you rely on it in a deal.

It's free for up to 10 org charts. You can [install it here](https://app.orgchart.work/install), and the [setup guide](https://orgchart.work/blog/setup-guide/) covers the cards, the editor and buying roles.

## Frequently asked questions

### Is Buying role a deal property in HubSpot?

No. It is a contact property. To record a role that applies to one deal only, use a contact-to-deal association label.

### Can a contact have more than one buying role?

Yes. The property accepts several values, and several contacts can share the same role.

### Can I add my own buying roles?

Yes. Edit the property and add options such as Economic Buyer or Technical Evaluator. The default options can't be deleted.

### How many roles should be filled in before a deal is forecast?

There is no official number. A sensible minimum for a deal with several stakeholders is a Champion and a Decision Maker, both backed by evidence, plus a name for whoever could block it.