# MaRéceptionniste

MaRéceptionniste answers the phone for building trades and home service businesses in Quebec (plumbing, heating and cooling, electrical, roofing, garage doors, locksmithing, appliance repair, renovation and other service trades) while they are on a job. The owner keeps the business number and forwards unanswered calls; an AI voice receptionist takes the call, records the request, can offer an appointment and texts a summary to the owner.

[Product page and demo phone line](https://mareceptionniste.fr/)

## What it does

- AI voice receptionist for incoming calls, with questions, request types and safety rules set by the trade chosen at sign-up.
- Service request capture with the call transcript, and a text summary sent to the owner after each call.
- Customer area with four entries: requests, calendar, settings and help.
- Google Calendar integration for managing availability and appointments.
- One plan: 79 CAD per month, 250 call minutes, 3 users, with a free trial of 25 calls without a card.

## Architecture

Next.js, React and TypeScript power the public site and the customer area. Server-side application code receives call events, records requests via Prisma and connects the intake workflow to appointment scheduling. The customer area gives staff a view of the resulting requests and conversations.

Twilio Voice handles incoming calls. A WebSocket bridge connects Twilio Media Streams to the OpenAI Realtime API so the receptionist can listen and reply in real time.

## My role

I develop the SaaS across the call intake, customer area, AI and calendar integrations, billing and deployment.

## Demo

The public product page plays a sample call and gives a demo phone number that the receptionist answers.

## Screenshots

<sub>Captured from a local run with fictional demo data (invented business, clients and amounts). The product interface is in French for the Quebec market.</sub>

### Landing
<p align="center"><img src="assets/screens/mr-landing-desktop-v4.webp" width="88%" alt="MaRéceptionniste landing page on desktop"></p>

### Customer area
<p align="center"><img src="assets/screens/mr-inbox-desktop-v3.webp" width="88%" alt="Requests taken by the receptionist, with calls this month and remaining minutes"></p>
<p align="center"><img src="assets/screens/mr-detail-desktop-v3.webp" width="88%" alt="Service request detail with the customer conversation and appointment"></p>
<p align="center"><img src="assets/screens/mr-calendar-desktop-v3.webp" width="88%" alt="Appointment calendar"></p>

### On mobile
<p align="center">
  <img src="assets/screens/mr-landing-mobile-v4.webp" width="30%" alt="Landing page on mobile">
  <img src="assets/screens/mr-inbox-mobile-v3.webp" width="30%" alt="Requests on mobile">
  <img src="assets/screens/mr-detail-mobile-v3.webp" width="30%" alt="Request detail on mobile">
</p>
<p align="center">
  <img src="assets/screens/mr-calendar-mobile-v3.webp" width="30%" alt="Calendar on mobile">
  <img src="assets/screens/mr-settings-mobile-v3.webp" width="30%" alt="Settings on mobile">
  <img src="assets/screens/mr-notif-mobile-v3.webp" width="30%" alt="Notifications on mobile">
</p>
