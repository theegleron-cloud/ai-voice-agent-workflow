# AI Voice Agent Workflow (n8n)

By Muhammad Saad (theegleron-cloud). **Demo / showcase** — my workflow pattern; no client data, credentials, call recordings, or claimed results.

## Problem
Calls come in after hours or while the owner is busy, and missed calls become missed bookings/orders.

## Workflow
1. Inbound call is answered by a voice AI agent (e.g. Vapi / Retell / Twilio + AI) with a prompt grounded in the business's services, prices, hours and FAQs.
2. The agent answers common questions, and collects name, phone, service/order details and preferred time.
3. During/after the call, the voice platform sends a webhook to n8n with the transcript and extracted fields.
4. n8n validates the details, checks availability rules, and logs the lead/booking to a CRM or Google Sheet.
5. Owner gets an instant summary alert (WhatsApp/email); caller gets an SMS/WhatsApp confirmation.
6. If the caller asks for a human, is upset, or the request is outside the script, the call is transferred/escalated and flagged for callback.

## n8n nodes used
- Webhook (call-ended / tool-call events from the voice platform)
- Set / Edit Fields, Code (parse transcript fields, normalise phone)
- IF / Switch (booking vs enquiry vs human handoff)
- Google Sheets / Airtable / CRM node, Google Calendar node (booking, optional)
- HTTP Request (voice platform / SMS API), Gmail / WhatsApp-style messaging (alerts & confirmation)
- AI Agent / LLM node (optional transcript summarisation)

## Design principles
- Disclose it's an AI assistant; always offer a human.
- Answer only from provided business info; escalate when unsure.
- Confirm details back to the caller before booking.

## Setup notes
Requires your own voice-platform and phone-number accounts/credentials, plus compliance with call-recording and consent rules in your region.
