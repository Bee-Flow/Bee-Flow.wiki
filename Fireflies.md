# Fireflies

[Fireflies.ai](https://fireflies.ai) joins meetings as a bot and produces transcripts. Bee Flow reads them so the assistant can answer "what did we agree on Tuesday's call?"-style questions.

## Setup

1. Get an API key from your Fireflies account at `app.fireflies.ai/integrations/custom/fireflies`.
2. In Bee Flow, go to **Settings → Connections → Fireflies.ai**, paste the key and save.

The key is stored per user and encrypted at rest. Each user connects their own Fireflies account, or uses a connection that someone lent to them (see **Named connections** on the same page).

## Tools

| Tool | Purpose |
|------|---------|
| `fireflies_list_transcripts` | Recent meetings with title, date, duration, organiser and participants. Filter by title, host email, participant email or date range. |
| `fireflies_get_summary` | The AI summary, action items and analytics of one meeting. |
| `fireflies_get_transcript` | The full sentence-by-sentence transcript of one meeting, optionally limited to one speaker. |

Start with `fireflies_list_transcripts` to find the transcript ID the other two tools need.

## Use cases

- "Find action items assigned to me in last week's calls."
- "Summarise yesterday's design review."
- (Automation) On a schedule, list the meetings of the day and post each summary to a Talk channel.

## Privacy

Transcripts contain people's names and verbatim utterances. They are tool results like any other, so the [Privacy Shield](Privacy-shield) scans them before they reach the model.

## Bee Flow's own Meeting Notes

Bee Flow has no meeting bot of its own. Its Meeting Notes (Pro and above) imports the recordings of Nextcloud Talk, Google Meet and Microsoft Teams meetings and transcribes them itself ([API](REST-reference)). The Fireflies integration complements rather than replaces it — use whichever matches your existing workflow.
