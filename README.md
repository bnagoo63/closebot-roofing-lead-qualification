# CloseBot roofing: can it qualify a storm lead, quote the job and verify the house? What each plan costs and which tier fits your volume

For a roofing company, CloseBot covers the three steps that decide whether a storm lead becomes an inspection: collect the full property address, send a Google Street View image for the homeowner to confirm, and give a price range inside the conversation before booking the slot. Those are built-in tools, not custom builds, and CloseBot's own documentation uses a roofing company as the worked example for the street-view flow.

Pricing is the messy part. CloseBot's plans page has shown different entry prices at different points in 2026, so treat every figure below as the published number at the time of writing and confirm it at checkout. What follows: the full plan table, the street-view flow step by step, the per-conversation math that decides your tier, and the cases where you shouldn't buy it.

> **Short version:** test on Free, which includes 100 AI replies a month. A roofing company running its own leads usually needs Business, last published at $97/month or $970/year. The $397/month Agency tier only pays off if you're reselling the bot to contractor clients.

👉 [Check the current CloseBot plans and start on the free tier](https://app.closebot.com/a?fpr=li87)

## All four plans, side by side

| Plan | What you get | Published price | Best for | Sign up |
| --- | --- | --- | --- | --- |
| **Free** | 100 AI replies/month, 1 seat, 1 agent, 1 MB knowledge storage, unlimited contact field updates; extra replies $0.08 each | $0 | Testing on real leads, one-truck shops | [Start free](https://app.closebot.com/a?fpr=li87) |
| **Business** | Message costs bundled into the base price, multiple agents, full channel set, 15+ templates (50+ more on annual), extra seats $5/month | $97/mo month-to-month; $970/yr (≈$81/mo) on the plans page. Earlier snapshots listed $64/mo and $640/yr | Roofing companies running their own leads | [See Business pricing](https://app.closebot.com/a?fpr=li87) |
| **Agency** | White-label client portal, resale through your own Stripe with your own markup, unlimited agents and connected sub-accounts, per-message usage billed on top | $397/mo plus usage, published at $0.006 and later restated at $0.012 per message | Agencies deploying for several roofing clients | [See Agency pricing](https://app.closebot.com/a?fpr=li87) |
| **Growth** | Custom terms: HIPAA, quarterly audits, priority uptime and support | Custom quote from sales | Multi-location operators with compliance requirements | [Request Growth pricing](https://app.closebot.com/a?fpr=li87) |

Two things drift. The Business entry price moved from $64/month in a June 2026 snapshot to $97/month in CloseBot's September 2026 post, with annual billing listed at $970. The included message allowance has been described both as 500 messages a month and, more recently, as no per-message fee up to a much higher ceiling. Neither shift changes the recommendation, but both change your bill, so open the plans page before you enter a card.

The one official discount is **CLOSEBOT100OFF**: $100 off your first payment on Business or Agency, entered at checkout. Paid plans carry a 7-day trial, and CloseBot's documentation states plainly that there are no refunds. That trial is your only risk-free window, so run it on live leads rather than the demo link.

## The three built-in tools that make roofing different from generic chat

Most AI setters can ask questions and drop a calendar link. CloseBot ships three tools aimed at the part of roofing that happens before an estimator gets on a ladder.

**Check Distance** measures the distance between two locations, so the agent can qualify on drive time or price by mileage. CloseBot's blog describes filtering inbound leads by acceptable drive time from your shop, with only in-range leads moving into the booking conversation.

**Aerial & Street View** sends property imagery to the contact. For roofing this does the job a phone call usually does: confirming the address is a house with the roof the homeowner thinks it has, before you send a crew.

**Property Data** pulls US property specs, including area, rooms, stories and value, so the agent can quote from real square footage instead of whatever the homeowner guesses.

Underneath, you pick the model per agent from OpenAI, Anthropic, Gemini, Grok or DeepSeek, with automatic fallback if a provider goes down. That matters on a hail day when forty forms land in six hours and your lead response can't afford an outage.

## The street-view flow, step by step

This is CloseBot's own documented example, and it's the piece most roofing setups get wrong.

1. **Collect name and full address together.** Use an Objective action, which lets the agent ask for both at once instead of two separate turns.
2. **Generate the image.** In the Generate Street View action, set Location to that Objective's result variable, or to `contact.full_address` if the address is already on the record. The action needs Address Line 1, City, State and Postal Code.
3. **Book the appointment.**
4. **Send the image with a Statement action.** Uncheck "Use AI to generate a response," leave the statement text blank, enable "Move on without response from contact," and put the `StreetView.StreetView` node variable into the image link field. The homeowner sees a photo with no chatter attached.
5. **Ask them to confirm.** A second Objective asks whether that's their house, then a True/False split routes the two answers.
6. **Write the result to the contact.** A Set Field action stores the image on the record so it rides along with the booking notification to your team. If the homeowner says the image is wrong, a different Set Field writes: "Check house numbers carefully, Google Street View is wrong." Your crew sees that flag before dispatch.
7. **Send a friendly closing message either way**, then stop responding.

If you build with the Agent Node instead of a flow, the same capability is available as the `@@Send Property Image` tool in the agent's toolkit.

## What the agent has to ask before it books anything

A roofing qualification is short if you script it right. The fields that change the outcome: address and roof size, roof age and covering type, whether there's visible interior damage or an active leak, whether an insurance claim is open or being considered, and how soon the homeowner wants someone on site.

Get those and the estimator arrives with a real picture. Skip them and your calendar fills with inspections that were never going to close.

Roughly five messages covers one qualification: greeting, address, roof details, damage description, scheduling and confirmation. That number matters later when you're counting message allowances.

## Quoting: ranges you configure, not numbers the AI invents

CloseBot's quoting is not hard-coded pricing. You define the ranges and rules, load them into the knowledge library, unlock the distance and property-data tools, and the agent quotes conversationally inside your guardrails.

The published example flow quotes a 2,400 sq ft architectural shingle replacement at roughly **$8,500 to $11,200** before an inspection is booked for the exact figure. On a storm lead that range is often enough to separate a real buyer from someone collecting four bids.

The agent can also read photos. A homeowner sending a picture of curling or missing shingles doesn't stall the conversation.

## The cost math that decides your tier

**Messages per conversation.** At five messages per qualification, a 500-message allowance is about 100 conversations a month, and the Free plan's 100 replies is about 20. If your published Business allowance is the higher figure, the ceiling moves up accordingly; divide whatever cap you see by five and you have your real conversation count.

**Annual vs monthly.** At the last published Business numbers, $970 a year against $1,164 month-to-month saves $194. The earlier snapshot showed the same pattern at a smaller scale, $640 against $768.

**Storage.** Every plan includes 1 MB of knowledge library text, which CloseBot notes is roughly 1,000 pages. Manufacturer spec sheets and warranty PDFs eat that quickly; add-on storage runs $0.10 to $3.00 per MB per month depending on volume.

**Agency is where costs get layered.** Base is $397/month. Message usage bills on top at a per-message rate, your clients' wallets top up through your own Stripe so you set the markup, and you bring your own model API keys, so OpenAI or Anthropic usage is billed to you by the provider. Storage on agency accounts has been listed at $0.006 per MB per day. There's also a billing quirk worth knowing: with the Agent Node, unlimited tools and long instruction sets, usage is charged by token rather than by message segment, so a single reply can generate more than one message charge.

CloseBot's own published comparison gives a sense of scale: 102 connected sub-accounts, about 24,720 messages a month and 50 MB of knowledge base came to roughly **$809/month** including OpenAI token costs, or about **$617** on DeepSeek. That's an agency-shaped account, not a single roofing company.

👉 [Compare the Business and Agency tiers before you commit](https://app.closebot.com/a?fpr=li87)

## Who shouldn't buy this

**Phone-first operations.** CloseBot works over SMS through HighLevel or HubSpot, a website chat widget and email. It is not a voice receptionist. If most of your storm leads call and hang up, this doesn't answer them.

**Anyone who wants the AI to discuss insurance coverage.** Claims handling, adjuster meetings and final scope decisions stay with a human. The safe configuration flags claim-related conversations for review rather than letting the agent imply what's covered.

**Very small volumes.** Under about 20 inbound leads a month, the setup time to write your service area, FAQ and quoting rules into the knowledge library costs more than the leads you'd recover. The Free plan exists for exactly this test.

**People who won't tune instructions.** Where the agent gets vague is where your instructions are vague. CloseBot's own advice is to watch the first two weeks of conversations before scaling ad spend.

Public reviews split along those lines. Trustpilot reviews collected in 2026 are mostly from agencies praising reliability and support; a 2025 Reddit thread has long-time users describing bugs and slow support resolution. Neither replaces running your own leads during the trial.

## CloseBot versus the AI already inside your CRM

HighLevel and HubSpot both ship their own conversation AI, and it's already paid for inside your CRM subscription. If all you need is answering inbound texts and dropping a booking link into a calendar, the native option is the cheaper default and one less login.

CloseBot's edge is the tool layer and the flow builder: street-view verification, property data, distance checks, configured quote ranges, multi-step objectives with true/false branching, and per-agent model choice with fallback. Building the street-view confirmation sequence inside a native CRM bot is the kind of workaround that never quite gets finished.

The trade is another subscription, another thing to configure, and a second place conversations can break. For a roofing operation where a verified address and a ballpark number are what separate a booked inspection from a dead lead, that trade usually makes sense. For a company that just wants texts answered, it doesn't.

## What to load in before the first lead

1. Connect the CRM you already run, HighLevel or HubSpot natively, a custom connection otherwise. No CRM yet? Start with the standalone website chat widget; connecting a CRM later is what unlocks pipelines and task management.
2. Put your service area, roofing FAQ and quoting guidance into the knowledge library. Keep it under 1 MB on Free.
3. Start from the Roofing Intake template and reorder the qualification questions to match how your estimators actually work.
4. Unlock the tools the flow needs: property data, distance check, street view, calendar booking.
5. Run real leads through the Free plan before paying. On paid tiers, the 7-day trial is the equivalent window, and with no refunds it's the only one you get.

## Picking your tier

Under about 20 leads a month, or you're still deciding whether the bot sounds like your company: **Free**. Twenty or more inbound leads a month that you're handling yourself: **Business**, billed annually if you're confident you'll stay past the first quarter. Running deployments for five or more roofing clients: **Agency**, and budget for the per-message rate, your own model API keys and storage on top of the $397 base. Multi-location with compliance requirements: ask sales for a **Growth** quote.

Two things to confirm before you pay. The current price on the plans page, because the entry price moved during 2026 and older posts still quote the previous number. And that you've run live leads through the trial, since there's no refund once the first payment clears.

👉 [Start with the free plan and confirm the current CloseBot price](https://app.closebot.com/a?fpr=li87)
