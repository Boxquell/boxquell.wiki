# Usage and Costs

See how many tokens your keys used at model APIs, what that cost about, and limit a key per day.

## How it is counted

Requests that carry one of your keys pass through Boxquell. It reads from the answer how many tokens the request used, as the answer passes. It understands the Anthropic and OpenAI formats, streams too.

The **Usage** page in the sidebar of the app shows:

- a chart of tokens per hour or day,
- sums per key, sandbox and model,
- an estimated cost.

> [!NOTE]
> Answers are read uncompressed, and only for requests that carry a key Boxquell keeps. An agent that signs in another way, for example with its own login, is not counted.

## Estimated cost

The estimate comes from a price list you can edit. It ships with the providers' list prices of 23 November 2026. Discounts, batch prices and long prompts are not in it, so treat the figure as an estimate.

## Limits per key and day

Set a limit per key, in dollars or tokens. Once it is reached, requests with that key are answered by Boxquell with "limit reached" until the next day (UTC). The answer says so.

Next: [[Secrets]] | [[Network]] | [[Desktop App and Web UI]]
