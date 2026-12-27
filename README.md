
# Roam Alone 🐾

### Travel informed. Explore confidently. Stay aware.

**Your freedom. Your privacy. Your peace of mind.**

Roam Alone was created especially for independent solo travellers, hikers, campers and people living alone who want to enjoy their freedom without being continuously monitored or having to report their movements to someone. There is no live location tracking, no watching over your shoulder and no routine reporting. You simply tell Sam, our lovely four-legged mascot (who happens to be one of the creator's own dogs), where you're going and when you expect to be back. If you don't return as planned or miss a scheduled check-in, an alert is triggered to someone in your chosen Safety Circle.

The original inspiration came from a very real concern: **what happens to the pets waiting at home if something unexpected happens to the person caring for them, and nobody knows?** Roam Alone was designed with independent people in mind who may not have friends or family living nearby, but who still have pets depending on them. It is also useful for people living alone who may need a welfare check if they become unwell, as well as people who are new to a town, travelling on holiday or simply exploring somewhere unfamiliar. You don't need to own pets to use Roam Alone. You just need to value your independence and want someone to know if something might be wrong.

**Live application:** https://roam-alone.cindy-swig26.workers.dev

---

## The Idea Behind Roam Alone

Being independent should never mean being invisible.

Some people travel alone. Some live far away from family. Some have recently moved to a new town. Others enjoy hiking, camping and exploring on their own.

And some have nobody nearby who would immediately notice if they didn't come home.

For pet owners, there is another worry: the animals waiting at home, completely dependent on someone who may unexpectedly be unable to return.

Roam Alone offers a simple way to address that concern.

It does not follow you, track your movements or demand regular reports. It simply provides a safety net if you don't arrive back when expected or miss a check-in.

**You remain free to live your life. Your chosen people are only contacted when an alert is triggered.**

---

## How It Works

### 1. Build Your Safety Circle

Choose the people who should be contacted if something goes wrong.

These could be:
- Friends or family.
- A trusted neighbour.
- A nearby contact who could check on your home or pets.
- Someone who could arrange help if you're away or unwell.

Your contacts receive an invitation and can accept their role without needing to create a Roam Alone account.

You can also arrange backup contacts for escalation.

### 2. Tell Sam Where You're Going

Create a trip with:
- Your destination.
- Your expected return time.
- A grace period before an alert is triggered.

That's it. No live tracking. No continuous location sharing. No need to report every move.

Sam knows the plan. Nobody is watching your journey.

### 3. Check In When Needed

For longer trips or periods away, schedule daily check-ins.

You can:
- Confirm that you're safe.
- Extend your expected return time.
- Cancel a trip when plans change.
- Use SOS if something goes wrong.

### 4. When Something Doesn't Go to Plan

If you don't confirm you're safe after your expected return time and grace period, or you miss a scheduled check-in, an alert is triggered to your chosen Safety Circle.

If nobody responds, the escalation process can notify backup contacts.

Your contacts can then follow up, check on your wellbeing or arrange appropriate assistance.

When you're safe, an all-clear notification lets everyone know.

**No unnecessary updates. No constant monitoring. Just a safety net when it matters.**

---

## Who Is Roam Alone For?

### The Solo Lone Ranger

For people who enjoy their independence, travel alone, explore remote places or simply prefer doing things on their own.

You don't need a partner, nearby family or a group of friends to have a safety plan.

### The Pet Parent

For people with dogs, cats or other animals waiting at home.

If something unexpected happens and you don't return, your chosen contacts can be alerted so they can check on you and, where needed, arrange care for your pets.

Because your pets shouldn't be left without help simply because nobody knew something had happened.

### The Person Living Alone

For anyone living independently who would appreciate a welfare check if they became ill, were unable to get home or missed an expected check-in.

A little reassurance can make a meaningful difference.

### The Newcomer

For people who have recently moved to a new town or city and haven't yet built a nearby support network.

Your Safety Circle can include trusted people who live elsewhere, with local backup contacts where available.

### The Holidaymaker and Explorer

For people travelling, hiking, camping or visiting unfamiliar places.

Enjoy your adventure without having to share your live movements or constantly update someone.

---

## Privacy Comes First

**Roam Alone is not a tracking app.**

Your independence and privacy are fundamental to the way it was designed.

- No live location tracking.
- No continuous GPS monitoring.
- No automatic reporting of your movements.
- No requirement to share your live location with your Safety Circle.
- No routine check-ins unless you choose to schedule them.
- No selling of personal data.
- No advertising.

You decide where you're going, who belongs in your Safety Circle and what information you choose to share.

The system only triggers notifications when a planned return time or scheduled check-in is missed, or when you deliberately use SOS.

Your privacy is respected. Your freedom stays yours.

---

## Pet Care Information

Pets are not an afterthought in Roam Alone.

The original idea was built around the people who have animals depending on them, particularly those who live independently or don't have family nearby.

Pet-care information can be shared with caregivers you choose, helping them understand what your animals may need if you cannot return home.

The goal is simple: if something unexpected happens to you, there is a better chance that someone will know your pets may need attention.

---

## Key Features

- **Safety Circle:** Choose trusted people to receive safety notifications.
- **Trip Planning:** Record destinations, expected return times and grace periods.
- **Return Reminders:** Stay aware of upcoming return deadlines.
- **Trip Extensions:** Update your expected return time when plans change.
- **Daily Check-ins:** Add check-ins for longer adventures.
- **SOS Alerts:** Notify your chosen contacts when you need help.
- **Missed Check-in Alerts:** Trigger notifications when an expected check-in is missed.
- **Return-time Alerts:** Notify your Safety Circle when you don't confirm your safe return.
- **Escalating Notifications:** Alert backup contacts when required.
- **All-Clear Notifications:** Let your contacts know when you're safe.
- **Pet Care Information:** Share relevant care details with chosen caregivers.

---

## Technology Stack

Roam Alone uses a lightweight serverless architecture.

| Technology | Purpose |
|---|---|
| Cloudflare Workers | Application hosting and backend execution |
| Cloudflare D1 | Database |
| Cloudflare Workers Assets | Static application files |
| JavaScript | Application logic and interface |
| Brevo | Transactional email delivery |
| Web Push / VAPID | Browser push notification infrastructure |
| Wrangler | Cloudflare deployment and development tooling |
| GitHub | Source code and project version control |

The architecture is designed to keep infrastructure lightweight and avoid the need for a traditional always-on server.

---

## Deployment

Roam Alone is deployed as a **Cloudflare Worker with static assets**, rather than a standalone Cloudflare Pages project.

The application uses Cloudflare D1 for persistent data storage and Worker environment bindings for configuration.

### Main Configuration

- Worker name: `roam-alone`
- Entry point: `src/worker.js`
- Static assets directory: `public`
- Database binding: `DB`
- Assets binding: `ASSETS`

### Deploying

Install dependencies:

```bash
npm install
```

Deploy using Wrangler:

```bash
npm run deploy
```

Database migrations and schema updates should follow the project's existing migration scripts.

### Environment Variables and Secrets

The application uses configuration values and protected secrets.

Examples include:

- `APP_URL`
- `MAIL_FROM`
- `MAIL_FROM_NAME`
- `EMAIL_PROVIDER`
- `DEV_MODE`
- `VAPID_SUBJECT`
- `BREVO_API_KEY`
- `SECRET`
- `VAPID_PUBLIC`
- `VAPID_PRIVATE_JWK`

**Security:** Never commit API keys, private VAPID keys, authentication secrets or other credentials to GitHub. Configure secrets through Cloudflare Worker secrets.

---

## Project Structure

```text
roam-alone/
│
├── public/
│   ├── index.html
│   ├── css/
│   ├── js/
│   ├── img/
│   └── ...
│
├── src/
│   └── worker.js
│
├── migrations/
│
├── package.json
├── wrangler.toml
└── README.md
```

The structure above represents the main application areas. Additional files and folders support the application's functionality.

---

## Project Status

Roam Alone has been deployed to Cloudflare Workers and is accessible through its live application URL.

Development and validation focus on:

- Account registration and authentication.
- Safety Circle invitations and contact management.
- Trip planning and return-time monitoring.
- Daily check-ins and missed check-in alerts.
- SOS and escalation behaviour.
- Email and browser push notification delivery.
- Pet-care information.
- Privacy and account security.
- Cross-device usability.

Individual features should be considered subject to testing and validation. Deployment alone does not establish that every notification or safety workflow has been fully verified.

---

## An Independent South African Project

Roam Alone is created and maintained by **Cindy Swigelaar** as an independent South African project.

And then there's Sam.

Sam is not just a random mascot. She's one of Cindy's own dogs, and the inspiration behind the friendly face of Roam Alone.

A little tough-looking, very loyal, and perfectly suited to keeping an eye on things without actually keeping an eye on you.

Because that's the whole point.

**You go. You explore. You live. Sam simply waits for you to check back in.** 🐾

---

## Disclaimer

Roam Alone is an additional safety and welfare-check tool. It is not a substitute for emergency services, professional security services, medical assistance or direct communication with trusted contacts.

Notification delivery depends on external services, network availability, device settings and other technical conditions.

An alert does not guarantee that someone will respond or that assistance will be provided. Users should maintain appropriate personal safety plans and contact emergency services when immediate assistance is required.

---

## License & Ownership

Roam Alone is an independent project maintained by Cindy Swigelaar.

Unless otherwise stated, the source code and original project materials are not offered for unrestricted redistribution, commercial reuse or reproduction.

Please contact the project owner before using or adapting the project for other purposes.
