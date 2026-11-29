# MaRéceptionniste

MaRéceptionniste helps plumbers in Quebec capture service requests while they are on a job. Calls and website chats give customers a way to describe the problem, and the business can review the request and arrange follow-up.

[Product and interactive chat demo](https://mareceptionniste.fr/)

## What it does

- AI receptionist for incoming calls and website chat.
- Service request capture with conversation history.
- Business dashboard for requests, customer records and appointments.
- Google Calendar integration for managing availability and appointments.

## Architecture

Next.js, React and TypeScript power the web application and dashboard. Server-side application code receives call and chat events, records requests via Prisma and connects the intake workflow to appointment scheduling. The dashboard gives staff a view of the resulting requests and conversations.

Twilio Voice handles incoming calls. A WebSocket bridge connects Twilio Media Streams to the OpenAI Realtime API so the receptionist can listen and reply in real time.

## My role

I develop the SaaS across the customer-facing intake, business dashboard, AI and calendar integrations, and deployment.

## Demo

The public product page includes a sample service request, a dashboard illustration and an interactive chat.

## Screenshots

<img src="assets/showcase/desktop.jpg" alt="Public desktop demo with a sample business dashboard" width="720">

<img src="assets/showcase/mobile.jpg" alt="Public demo at a mobile width" width="250">
