# Roam Alone 🐾

**Your freedom. Your privacy. Your peace of mind.**


**Live Application: https://roam-alone.cindy-swig26.workers.dev**

Roam Alone is a free independent South African safety and welfare-check application designed for people who enjoy travelling, exploring and living independently.

Whether you're heading out for a night on your own, visiting somewhere new, travelling solo or simply going about your everyday life, Roam Alone offers an additional layer of reassurance while allowing you to maintain your independence.

(Always remember that some activities, such as hiking or remote adventures, are safer with someone by your side).

There is **NO live location tracking, NO continuous GPS monitoring and NO routine reporting of your movements**.

You simply tell Sam, our four-legged mascot (one of the creator's own dogs), where you're going and when you expect to be back. If you don't confirm your safe return or miss a scheduled check-in, an automatic alert is triggered to someone in your chosen Safety Circle.

The original inspiration behind Roam Alone came from a very important question:

**What happens to the pets waiting at home if something unforeseen happens to the person caring for them?**

For people who live independently and have animals depending on them, this is an important consideration. If their return is unexpectedly delayed or they are unable to get home, someone should have a way of knowing that a welfare check or pet-care arrangement may be needed.

Roam Alone was created with that thought in mind, but its purpose extends well beyond pet ownership.

It is for independent travellers, solo adventurers, people living alone, holidaymakers, hikers, campers and anyone who values personal freedom while appreciating a sensible safety arrangement.

**You remain independent. You remain private. Your chosen contacts are alerted when a safety event requires their attention.**


---

## THE IDEA BEHIND ROAM ALONE

Independence is something worth protecting.

Some people love travelling alone. Others enjoy exploring nature, camping, hiking or discovering unfamiliar places. Many people live independently and appreciate having the freedom to make their own plans.

But independence also comes with practical considerations.

If something unexpected happens, would someone know if you hadn't returned? Could someone check on your wellbeing? Would they know that your pets might be waiting at home?

Roam Alone offers a simple way to establish that safety net.

It doesn't follow you, track your movements or require you to report your activities. It works around the plans and check-ins you choose to create.

**No tracking. No unnecessary reporting. No loss of independence. Just a safety net when it matters.**

---

## HOW IT WORKS

### 1. Build Your Safety Circle

Choose the people you trust to receive notifications if something goes wrong.

These could be:

- Friends or family.
- A trusted neighbour.
- Someone who could check on your home or pets.
- A person who could arrange assistance if you're away or unwell.

Your contacts receive an invitation and can accept their role without needing to create a Roam Alone account.

You can also arrange backup contacts for escalation.

### 2. Tell Sam Where You're Going

Create a trip with:

- Your destination.
- Your expected return time.
- A grace period before an alert is triggered.

That's it.

No live tracking. No continuous location sharing. No requirement to report every move.

Sam knows the plan. Nobody is watching your journey.

### 3. Personal Welfare Check-Ins

A little reassurance goes a long way.

Living alone, recovering from illness, or simply wanting an extra layer of reassurance? Set up scheduled daily check-ins to let someone know you're safe and doing okay.

If you miss a scheduled check-in, your nominated emergency contact can be notified so they can follow up.

Designed for:

- Elderly people living independently.
- People recovering from illness or surgery.
- Individuals managing ongoing health challenges.
- People living alone who want an additional safety net.
- Anyone who would appreciate regular welfare check-ins.

You can:

- Confirm that you're safe. 
- Use SOS if something goes wrong.

### 4. When Something Doesn't Go to Plan

If you don't confirm your safe return after your expected return time and grace period, or miss a scheduled check-in, an alert is triggered to your chosen Safety Circle.

If nobody responds, the escalation process can notify backup contacts.

Your contacts can then follow up, check on your wellbeing or arrange appropriate assistance.

When you're safe, an all-clear notification lets everyone know.

**You go about your life. Your chosen people are contacted when an alert is triggered, not while you're simply living it.**

---


## PRIVACY COMES FIRST

**Roam Alone is NOT a tracking app.**

Your independence and privacy are fundamental to the way it was designed.

- No live location tracking.
- No continuous GPS monitoring.
- No automatic reporting of your movements.
- No requirement to share your live location with your Safety Circle.
- No routine check-ins unless you choose to schedule them.
- No selling of personal data.
- No advertising.

You decide where you're going, who belongs in your Safety Circle and what information you choose to share.

The application uses the trip and check-in information you provide to determine when an alert should be triggered. It does not need to follow your physical movements to do this.

**Your privacy is respected. Your freedom stays yours.**

---

## PET CARE INFORMATION

Pets are not an afterthought in Roam Alone.

The original idea was inspired by people who have animals depending on them, particularly those who live independently.

If something unexpected happens and you cannot return home, your chosen contacts can be alerted. They may then be able to check on your wellbeing and, where necessary, arrange care for your pets.

Pet-care information can be shared with caregivers you choose, helping them understand what your animals may need.

The goal is simple:

**If something happens to you, there should be a way for someone to know that your pets may need attention too.**

---

## KEY FEATURES

- **Safety Circle:** Choose trusted people to receive safety notifications.
- **Contact Invitations:** Invite Safety Circle contacts without requiring them to create an account.
- **Trip Planning:** Record destinations, expected return times and grace periods.
- **Return Reminders:** Stay aware of upcoming return deadlines.
- **Trip Extensions:** Update your expected return time when plans change.
- **Daily Check-ins:** For the ill or elderly.
- **SOS Alerts:** Notify your chosen contacts when you need help.
- **Missed Check-in Alerts:** Trigger notifications when an expected check-in is missed.
- **Return-time Alerts:** Notify your Safety Circle when you don't confirm your safe return.
- **Escalating Notifications:** Alert backup contacts when required.
- **All-Clear Notifications:** Let your contacts know when you're safe.
- **Pet Care Information:** Share relevant care details with chosen caregivers.

---

## APPLICATION SCREENSHOTS

The following screenshots illustrate the Roam Alone application.

![Roam Alone Screenshot](./RA.png)

![Roam Alone Screenshot](./RA_2.png)

![Roam Alone Screenshot](./RA1.png)

![Roam Alone Screenshot](./RA2.png)

![Roam Alone Screenshot](./RA3.png)

![Roam Alone Screenshot](./RA4.png)

![Roam Alone Screenshot](./RA5.png)

![Roam Alone Screenshot](./RA6.png)

![Roam Alone Screenshot](./RA7.png)


---

## TECHNOLOGY STACK

Roam Alone is built using a lightweight JavaScript-based application architecture and serverless Cloudflare infrastructure.

| Technology | Purpose |
|---|---|
| HTML5 | Application structure and page content |
| CSS3 | Responsive styling and user interface design |
| Vanilla JavaScript (ES Modules) | Frontend functionality, application logic and interactions |
| JavaScript | Backend Worker logic and API processing |
| Cloudflare Workers | Serverless application hosting and backend execution |
| Cloudflare D1 | Persistent relational database using SQLite |
| Cloudflare Workers Assets | Hosting and delivery of static application files |
| Brevo API | Transactional email delivery |
| Web Push API | Browser push notification functionality |
| VAPID | Authentication for web push notifications |
| Wrangler CLI | Cloudflare configuration, development and deployment |
| Node.js / npm | Development tooling and dependency management |
| Git | Source code version control |
| GitHub | Repository hosting and project documentation |

The application uses native JavaScript modules rather than relying on a heavyweight frontend framework.

Its serverless architecture avoids the need to maintain a traditional always-on application server.

---

## APPLICATION ARCHITECTURE

Roam Alone is deployed as a **Cloudflare Worker with static assets**, rather than a standalone Cloudflare Pages project.

The main application components are:

- **Frontend:** HTML5, CSS3 and JavaScript modules.
- **Backend:** JavaScript executed by Cloudflare Workers.
- **Database:** Cloudflare D1, using SQLite.
- **Email notifications:** Brevo transactional email integration.
- **Browser notifications:** Web Push infrastructure using VAPID.
- **Deployment:** Wrangler CLI.
- **Source control:** Git and GitHub.

### Main Configuration

- Worker name: `roam-alone`
- Entry point: `src/worker.js`
- Static assets directory: `public`
- Database binding: `DB`
- Assets binding: `ASSETS`


---

## IMPORTANT SAFETY AND LIABILITY DISCLAIMER

**Roam Alone is an additional safety and welfare-check tool. It is NOT an emergency response service and must never be treated as a guaranteed means of obtaining assistance.**

Roam Alone is designed to provide an additional communication and safety arrangement. It cannot guarantee that a person will be located, contacted, assisted or reached in an emergency.


### Notification and Message Delivery

The application relies on third-party services and infrastructure, including Cloudflare, Brevo, internet connectivity, mobile networks, email services, browsers and individual device settings.

The creator and maintainer, Cindy Swigelaar, cannot guarantee that any email, automatic alert, invitation, reminder, push notification or other communication sent through Roam Alone will be:

- Successfully delivered.
- Received by the intended recipient.
- Delivered within a particular timeframe.
- Displayed or noticed by the recipient.
- Acknowledged or acted upon.

Messages and notifications may be delayed, blocked, rejected, filtered, lost or undelivered because of technical failures, service interruptions, network problems, incorrect contact details, device settings or circumstances outside the creator's control.

**Users acknowledge that a notification being sent does not guarantee that it will be received, seen or acted upon.**


### User Responsibility

Users are responsible for:

- Providing accurate information and contact details.
- Selecting appropriate and reliable Safety Circle contacts.
- Ensuring that their contacts understand their role.
- Keeping trip and check-in information up to date.
- Making independent arrangements for emergency assistance.
- Ensuring that pets and other dependants have appropriate alternative care arrangements.
- Not relying exclusively on Roam Alone for personal safety or emergency assistance.

Roam Alone must not replace direct contact with emergency services, medical professionals or other appropriate assistance providers. It is a secondary backup system. 


**Your Safety Comes First**

Roam Alone does not encourage, recommend or endorse undertaking potentially dangerous activities alone, including solo hiking, remote outdoor adventures, extreme sports or other activities where assistance may not be readily available.

We strongly encourage users to prioritise their personal safety, assess risks responsibly and have a trusted person accompany them whenever an activity presents a potential safety risk.

Check-ins, location sharing and emergency contacts are additional safety measures, not substitutes for having someone physically present when needed.

Roam Alone is designed to provide connection and reassurance, not to replace common-sense safety precautions, responsible planning or emergency assistance.

Your safety should always come first.


**Responsible Pet Ownership**

Roam Alone does not endorse leaving pets unattended at home for extended periods, particularly overnight or for multiple days, without appropriate care and supervision.

Pets depend on people for food, fresh water, companionship, exercise, hygiene and attention. Automated check-ins, cameras or remote monitoring are not substitutes for responsible pet care.

If you need to travel or spend time away from home, please arrange for a trusted person or qualified pet sitter to care for your animals.

Our pets rely on us. Their safety and wellbeing should never be left to chance.


### Limitation of Liability

To the fullest extent permitted by applicable law, Cindy Swigelaar accepts no liability for any loss, damage, injury, expense or other consequences arising directly or indirectly from:

- Notifications or messages that fail to deliver.
- Delayed, missed, blocked or undelivered communications.
- A recipient failing to receive, notice, acknowledge or act on an alert.
- A Safety Circle contact being unavailable or unable to assist.
- Technical failures, service interruptions or third-party service outages.
- A user relying solely on Roam Alone instead of making alternative safety arrangements.
- Any failure of the application to provide assistance or produce the expected outcome.

Nothing in this disclaimer is intended to exclude or limit any liability that cannot lawfully be excluded or limited under applicable South African law.

**By using Roam Alone, users acknowledge that the application provides an additional safety arrangement and that no guarantee of notification delivery, response or assistance is made.**

---


## COPYRIGHT AND INTELLECTUAL PROPERTY

**© 2026 Cindy Swigelaar. All Rights Reserved.**

Roam Alone is an independently created project owned and maintained by Cindy Swigelaar.

The original concept, project name, branding, visual identity, application design, original documentation, original written content and original source code are protected by applicable copyright and intellectual property laws.


### Ownership and Permission

Unless expressly stated otherwise:

- The original Roam Alone concept and project identity belong to Cindy Swigelaar.
- Original application source code and original project materials are owned by Cindy Swigelaar.
- Project documentation, original designs, graphics and written content may not be reproduced or redistributed without permission.
- The project may not be copied, republished, modified for redistribution or commercially exploited without prior written permission from the copyright owner, except where permitted by applicable law.
- 

### Third-Party Technologies

Roam Alone uses third-party technologies, services and tools, including Cloudflare, Brevo, JavaScript and other associated technologies.

These products, services, libraries and their respective trademarks remain the property of their respective owners and are governed by their own licences, terms and conditions.

Nothing in this notice claims ownership of third-party software, services or trademarks.


### Permission and Enquiries

For permission to reproduce, use, distribute or commercially incorporate original Roam Alone materials, please contact the copyright owner through the project repository:

https://github.com/Cindy3885/Roam-Alone-Solo-Safety

**Unauthorised reproduction, redistribution or commercial use of original project materials is not permitted without prior written consent, except where permitted by applicable law.**

---

**ROAM ALONE**

*Travel informed. Explore confidently. Stay aware.*

**Created and maintained by Cindy Swigelaar | South Africa**

© 2026 Cindy Swigelaar. All Rights Reserved.
