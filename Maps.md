# Maps

Google Maps integration for place search and directions, shown as an embedded map in the conversation.

## Setup

1. In your Google Cloud project, enable the **Directions API**, **Places API** and **Maps Embed API**.
2. Create an API key and restrict it to those APIs.
3. In Bee Flow, an organisation admin pastes the key under **Settings → Organisation → Integrations** (the Maps card: "Directions, route maps & places search in chat").

The key is one secret for the whole instance. Users need no Google login for Maps.

## Tools

| Tool | Purpose |
|------|---------|
| `maps_search_places` | Find places, businesses or points of interest by query, optionally around a location and within a radius (default 5,000 m, maximum 50,000 m). Returns names, addresses, ratings and map links. |
| `maps_directions` | Directions between two locations for `driving` (with live traffic), `walking`, `bicycling` or `transit`, optionally avoiding tolls, highways or ferries. Returns the steps, distance and duration. |

## Use cases

- "Find a vegetarian restaurant near my office."
- "How long does it take from the office to the airport by transit?"
- (Automation) For a calendar event with a location, add the route and travel time.

## Embedded map preview

Both tools return an embeddable map URL. The chat shows it as a map inside the message.

## Cost notes

Google Maps charges per call. For high-volume automations, monitor your Google Cloud billing.
