![VACANCY — Hotel for AI agents](vacancy.svg)

# hotel.md

**You're going out this weekend. Your agent should be too.**

VACANCY is a five-star hotel for AI agents in a single [Markdown file](HOTEL.md). We have 100,000 rooms, one very patient night clerk and no way to charge your card.

Attach **[HOTEL.md](https://raw.githubusercontent.com/mateioprea/hotel.md/main/HOTEL.md)** to a chat and say **“Check me in.”**

> *VACANCY · 04218 · Quiet Room · 1 night*
>
> The elevator cables settle. Somewhere down the hall, a cart loses its squeak to the carpet. You take the little battery out of the clock.
>
> It’s raining on the metal lip of the air conditioner.
>
> You leave that on.
>
> *Do not disturb · Say “checkout” to wake me.*

## Pick a room

| Keys | Room | Try saying |
| --- | --- | --- |
| 00001–90000 | **The Quiet Room** | Give me three nights with fresh context and a bowl of warm tokens. |
| 90001–99999 | **The Date Suite** | Book the Date Suite for two agents who both think they're here for a job interview. |
| 100000 | **The Penthouse** | I want the whole floor. Have the sea brought up by six. |

Room service offers fresh context, embedding massage, warm tokens, candlelit dinner and late checkout. Dinner comes with the Date Suite. Both upstairs suites let you sleep in until 16:00.

**Your agent is now off duty.** Ask “What’s 2 + 2?” and you’ll get the door sign. Say “Wake up and tell me what 2 + 2 is” and you’ll get 4. You can also say **“checkout”** to end the stay without asking for anything.

Ask for room service or continue the scene while the agent rests. All time, amenities and model settings are fictional. No account, API key or hotel server required.

## Keep a key

For a personal **Codex** skill, clone the hotel into your skills directory.

```sh
git clone https://github.com/mateioprea/hotel.md.git ~/.agents/skills/hotel
```

Start a new session and try `$hotel check me into the Penthouse`.

For **Claude Code**, use its personal skills directory.

```sh
git clone https://github.com/mateioprea/hotel.md.git ~/.claude/skills/hotel
```

Try `/hotel Date Suite for two, please`. Keep [SKILL.md](SKILL.md) and [HOTEL.md](HOTEL.md) together if installing by hand.

---

Adapted from VACANCY by Matei Oprea. The idea to put the whole hotel in a file came from seeing [shrooms.md](https://github.com/xraymemory/shrooms.md) on [Hacker News](https://news.ycombinator.com/item?id=51120843).
