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

<sub>Captured from a local run with fictional demo data (invented business, clients and amounts). The product interface is in French for the Quebec market.</sub>

### Landing
<p align="center"><img src="assets/screens/mr-landing-desktop.webp" width="88%" alt="MaRéceptionniste landing page on desktop"></p>

### Business dashboard
<p align="center"><img src="assets/screens/mr-dashboard-desktop.webp" width="88%" alt="Dashboard with requests, confirmed appointments and plan usage"></p>
<p align="center"><img src="assets/screens/mr-detail-desktop.webp" width="88%" alt="Service request detail with the customer conversation and appointment"></p>
<p align="center"><img src="assets/screens/mr-calendar-desktop.webp" width="88%" alt="Appointment calendar"></p>

### On mobile
<p align="center">
  <img src="assets/screens/mr-landing-mobile.webp" width="30%" alt="Landing page on mobile">
  <img src="assets/screens/mr-dashboard-mobile.webp" width="30%" alt="Dashboard on mobile">
  <img src="assets/screens/mr-detail-mobile.webp" width="30%" alt="Request detail on mobile">
</p>
<p align="center">
  <img src="assets/screens/mr-calendar-mobile.webp" width="30%" alt="Calendar on mobile">
  <img src="assets/screens/mr-analytics-mobile-v2.webp" width="30%" alt="Analytics on mobile">
  <img src="assets/screens/mr-notif-mobile.webp" width="30%" alt="Notifications on mobile">
</p>
