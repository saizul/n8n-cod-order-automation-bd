# E-commerce COD Order Automation — Verification, Courier Booking & Review Loop (Bangladesh)

Cash on Delivery orders cost Bangladeshi online shops a fortune in fake orders and returns. This four-workflow system scores each COD order for risk, sends a Bangla verification message, books the cheapest reliable courier only after the customer confirms, and closes the loop with a review request and sentiment-based reply.

**▶ Live demo:** https://n8n.saizul.com/form/demo-cod-order  
**📄 Case study:** https://saizul.com/project/?id=cod-order-automation

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

## The problem

In Bangladesh most online orders are Cash on Delivery. Fake orders, wrong addresses and refused parcels mean the shop pays the courier twice and earns nothing. Teams verify orders by phone one at a time, compare courier charges by hand and rarely ask for reviews.

## Architecture

```mermaid
flowchart LR
  S0["Order in<br/><small>website · Messenger · WhatsApp</small>"]
  S1["SW1 · COD risk<br/><small>rules + AI address clean-up</small>"]
  S2["Verification<br/><small>Bangla SMS / WhatsApp</small>"]
  S3["Customer confirms<br/><small>or cancels: no courier cost</small>"]
  S4["SW2 · Courier engine<br/><small>Pathao · Steadfast · RedX quotes</small>"]
  S5["Booked<br/><small>consignment + ETA</small>"]
  S6["SW3 · Review loop<br/><small>AI sentiment + reply</small>"]
  S7["Escalation<br/><small>unhappy → human</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
  S5 --> S6
  S6 --> S7
```

## Workflows (4)

| Workflow | What it does |
|---|---|
| Main · Order lifecycle (public form) | Takes the order, shows the verification page, waits for the customer answer, then books the courier and collects the review. Rate-limited. |
| SW1 · COD risk + verification | Rules check phone format, address completeness, order value and simulated return history; a free LLM normalises the address and writes the Bangla verification message and call script. |
| SW2 · Courier selection + booking | Compares demo rate cards for Pathao, Steadfast and RedX by zone, weight and COD charge, weights by success rate and books a simulated consignment. |
| SW3 · Delivery updates + review loop | Writes dispatch and delivered SMS in Bangla, analyses the review, drafts the public reply and escalates unhappy customers with a recovery offer. |

## Try the demo

1. Place a fake order with a Bangladeshi mobile number and district.
2. Play the customer: confirm or cancel the order.
3. After the simulated delivery, write a review in Bangla or English and see how it is handled.

## What it changes

- Courier is booked only after the customer confirms, so fake COD orders cost nothing
- Same verification wording for every order, in Bangla
- Cheapest reliable courier picked per parcel instead of one courier for everything
- Every customer is asked for a review, unhappy ones reach a human the same day

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `whisper-large-v3-turbo` on Groq and `:free` NVIDIA Nemotron models on OpenRouter as the fallback.
2. Import the JSON files from `workflows/` **in this order** (sub-workflows first, main last):
   - `workflows/sub-1-risk-score-verification-message.json` — CS2 · COD order · 1 Risk score + verification message
   - `workflows/sub-2-courier-selection-booking-simulated.json` — CS2 · COD order · 2 Courier selection + booking (simulated)
   - `workflows/sub-3-delivery-updates-review-loop.json` — CS2 · COD order · 3 Delivery updates + review loop
   - `workflows/main-cod-order-automation.json` — CASE 2 · E-commerce COD Order Automation (public demo · main)
3. Open every HTTP Request / AI node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow, point each *Execute Workflow* node to the imported sub-workflow (n8n gives imported workflows new ids).
5. Publish/activate the sub-workflows, then the main workflow, and open the form URL n8n shows on the trigger node.

Every public entry point keeps an hourly and daily rate limit (`$getWorkflowStaticData`) and validates input. All sample data is fake.

## FAQ

**Are the courier prices real?**  
No. The demo uses illustrative rate cards. In production the workflow calls each courier merchant API (Pathao, Steadfast, RedX, Paperfly) for live charges and booking.

**How does it verify the customer?**  
It sends a Bangla SMS or WhatsApp message and, if needed, prepares a call script. The order moves to courier booking only after a confirmation.

**Can it work with WooCommerce or Shopify?**  
Yes. New orders arrive by webhook from WooCommerce, Shopify or a custom store, and statuses are written back to the order.

**Does it handle bKash advance payment for outside Dhaka?**  
Yes. The risk step suggests when to ask for the delivery charge in advance, and the payment reconciliation project can confirm it automatically.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your real CRM, courier, payment or accounting systems? See https://saizul.com/ai-automation-services/ or get in touch at https://saizul.com/contact/.

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
