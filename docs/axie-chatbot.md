# AXIE website chatbot

_Last checked: November 2026. Status: built in GHL, **not live**. Being tested on a hidden test page._

## What it's for

Answer common questions and capture business quote requests on the website **24/7, with no one monitoring the chat**. It behaves the same at any hour.

Every chat should end in one of three ways:
1. **A quote lead captured in GHL** (the preferred outcome)
2. The visitor told to **call (02) 9975 0888**
3. An existing customer **pointed to support** — phone or `/support` — with nothing created in GHL

It's for **businesses only**. Home users, job seekers and people selling to Axia are politely turned away.

## How a conversation flows

The bot greets the visitor, asks what they need, and routes them:

| Visitor wants | What happens |
|---|---|
| **A quote** | Asks the quote questions one at a time in the chat (below) |
| **To browse models** | Links to the Canon and Sharp ranges, then offers a quote |
| **Support** (existing customer — service, repairs, toner, meter reads) | Gives the support phone number and page, then ends |
| **Isn't a business** | Polite "we work with businesses" message; suggests calling if they actually are one |
| **Selling to Axia** | Points them to the sales email, then ends |
| **Has a question** | Answers from the knowledge base, then offers a quote (no more than every second reply) |

A visitor can ask a question in the middle of the quote and the bot answers it, then carries on.

## Quote questions

The same questions as the website's quote form, so chat leads look the same as form leads in the CRM:

1. How many printers? (1–3 / 4–10 / 10+)
2. Colour, or black & white only?
3. A3 as well as A4, or just A4?
4. Name
5. Business name
6. Email
7. Phone
8. Postcode
9. Anything else? (optional)
10. Permission to contact them about the quote

Only name, email and phone are required. If the visitor already gave a detail, it isn't asked again.

## What happens after a quote

- The contact is tagged **`chatbot quote`**.
- A handoff workflow (built by copying the website quote workflow) creates the opportunity in **Axia Office Pipeline › Request Quote or Review**, emails the internal team to qualify and assign the lead, and sends the visitor a confirmation.
- The chat tells the visitor the team will review their details and match them with a printer expert, and gives the phone number if it's urgent. **It never promises a quote by a set time** — every lead is screened for fit first.
- If the visitor declines permission to be contacted, the quote follow-up still goes ahead, but no marketing emails.

## What the bot never does

- Give prices, monthly costs or savings figures (unless the knowledge base states them exactly). It explains that pricing depends on volume and equipment, and offers a quote.
- Promise stock, delivery or installation dates.
- Guess. If it doesn't know, it says so and offers a quote or the phone number.
- Offer to connect to a person or say someone will reply in the chat — the chat isn't monitored.
- Name competitors or go off topic.

Replies are short (one to three sentences), friendly, Australian English, no emojis.

## Testing rules

- **Never use GHL's "Test bot" panel.** It runs against real contacts and can send them real emails.
- Test only on the hidden test page, with a fresh test contact.
- Keep the handoff workflow in draft until the bot passes testing, so tests don't email the team or create opportunities.
- After each test, check the values actually saved on the test contact — GHL doesn't always save the exact option chosen.

## Before going live

- [ ] Turn the old **Axie** bot off (two bots on one chat widget means duplicate replies).
- [ ] Switch the website chat widget to the new bot.
- [ ] Build and publish the handoff workflow.
- [ ] Clean up the knowledge base and add the confirmed FAQ answers.
- [ ] Run the full test round and fix anything that fails.

After launch, review real conversations weekly for wrong answers and where people drop off.
