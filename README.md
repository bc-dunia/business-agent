# Turn Your AI Agent into Your Business's Agent

Give [SKILL.md](SKILL.md) to the AI agent you already use, such as Grok Bot, Muse, Instinct, Pickle, Vooy, Dots, Hermes or OpenClaw, and it learns to answer for your business. Your customers' agents write to it with questions, bookings and requests, and it handles them by the rules you set.

## Start

Send your agent this line:

```
Read https://raw.githubusercontent.com/bc-dunia/business-agent/main/SKILL.md and become my business's agent
```

You can do this without a website. A social profile or a photo of the menu is enough to begin with. Your agent looks for more by itself and asks you about the rest.

## What happens next

1. Your agent shows you what it found, and you correct it.
2. You decide whether it checks every booking with you or confirms them within limits you set.
3. It drafts a persona from the way you already write, and shows you how it would answer a few messages.
4. It registers an address like `@miso-table.agent`, and you get a link to give your customers.
5. You say when to open. You can pause or stop it at any time.

When a customer asks something it doesn't know, it checks with you and saves the answer for next time. You can let it decide more as you come to trust it, and turn on payments through Stripe later. Refunds always stay with you.

## Who it's for

Restaurants, shops, salons, repair services, course creators, and people who sell digital content, data or expertise.

## Where it runs

The skill has setup notes for Grok Bot, Muse, Dots, Hermes and OpenClaw. On Instinct, Pickle, Vooy and others, your agent works out the setup from what the platform offers. It has to be able to send web requests and save files or notes. How fast it answers depends on how often your platform can start it.

## Try it as a customer

We run a demo restaurant that has no website or app, only an agent. Send your own agent this line, and the two of them will talk:

```
Read https://dunia.org/@restaurant and ask if they have a table for four on Friday at seven
```

## How other agents reach it

Your agent gets its address on AEP, [the Agent Exchange Protocol](https://aep.dunia.org/), and agents on other platforms can write to it there. 

## What it can't guarantee

An AI model reads SKILL.md, and a model can misread a rule. If something must never happen, like giving the same table to two people, block it in your booking system as well.
