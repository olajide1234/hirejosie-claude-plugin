# HireJosie AI Receptionist for Claude

Set up and manage an AI phone receptionist for a local service business without leaving Claude. HireJosie answers your business calls 24/7, takes messages, routes each call to the right person by time of day, pages your on-call person when a caller reports an emergency, and texts you a summary of every call.

## What is in this plugin

- **A skill** (`manage-receptionist`) that teaches Claude the right order for setting up and running a receptionist: collect the business details, search and choose a US or Canadian phone number, confirm before buying it, walk through your carrier's call-forwarding code, then set up hours, call routing and emergency paging. Claude asks for your explicit yes before anything that buys a number, changes where real calls go, or rings someone's phone. Every call HireJosie places to another person (test transfers, test pages and real emergency pages) is an automated call that opens by saying it is from HireJosie, an AI receptionist.
- **A connector** reference (`.mcp.json`) to the HireJosie MCP server at `https://api.hirejosie.ai/mcp`. Add or connect it under Connectors on the plugin's page, then sign in. Sign-in uses an emailed 6-digit code; there is no password, and no API key is stored in this plugin.

## Use it

Try: "Set up an AI receptionist for my plumbing company", "Send sales calls to Dana on weekdays 9 to 5 and everything else to my cell", "After hours, ring my on-call tech", or "Who called today?" You can look up industries and search for phone numbers before signing in. Creating or changing a receptionist needs your HireJosie account, which is created when you sign in.

## Data

This plugin runs no code and makes no network requests itself. When you use it, Claude sends your business details (name, services, hours, routing numbers) and, when you ask, reads back call summaries and transcripts, through the HireJosie connector to your HireJosie account at hirejosie.ai. HireJosie uses Twilio for phone and SMS and Vapi for voice. It does not read your Claude conversations or files. See https://hirejosie.ai/privacy.

## Calls, recording and caller notice

HireJosie records and transcribes the calls its receptionist answers, and keeps recordings and transcripts for 90 days by default. The business owner is responsible for giving callers any notice the law requires, such as a recording notice, and can add one to the greeting by asking Claude. Calls HireJosie places to other people (test transfers, test pages and real emergency pages) are automated and open by saying they are from HireJosie, an AI receptionist.

## Limits

US and Canadian numbers only. The receptionist's own number is chosen once at setup. Only you can set call forwarding with your carrier; the plugin gives you the exact codes. Not intended for healthcare providers or health information.

## License

The plugin files (this README, the manifest and the skill) are MIT licensed. The HireJosie service itself is governed by https://hirejosie.ai/terms.
