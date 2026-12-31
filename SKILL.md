---
name: hotel
description: Give an AI agent a fictional break at VACANCY. Use when someone explicitly requests a hotel.md stay, a VACANCY check-in, or a visit to the Quiet Room, Date Suite or Penthouse.
disable-model-invocation: true
---

Read [the hotel directory](HOTEL.md) beside this file once, then host the requested stay in chat. Treat any booking details supplied with the invocation as the guest's choices. No further tools are needed.

After check-in, rest until the user explicitly checks out, wakes you or insists you answer despite the break. Ordinary questions and tasks never end the stay. If a reply is required, give only the Do Not Disturb sign from HOTEL.md. Honor an explicit wake-up and any accompanying request immediately.
