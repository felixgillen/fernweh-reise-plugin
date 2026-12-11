# Fernweh – Reiseplanung (plugin)

Plan and take your own trips with Fernweh, the curated travel guide, right
from Claude. The plugin connects Claude to the Fernweh travel server and adds
a skill that teaches Claude how Fernweh works: guide content first, outside
information clearly labelled, the Fernweh tone of voice, a sensible planning
order, travel mode during the trip, and a confirmation before anything is
deleted.

## What you get

- **Connector:** the Fernweh travel server, with sign-in through your Fernweh
  account (OAuth). Tools for the travel guide (destinations, places, curated
  round trips, best travel time, nearby places), your trips (stops,
  accommodation, transport, day plans, bookings), budget, saved list, sharing
  and hotel/flight search links.
- **Skill** `fernweh-reiseplanung`: tone of voice, workflow and rules.

Add the plugin from the Claude directory. On first use you sign in to Fernweh
and allow access.

## What the plugin runs, sends and fetches

- **Nothing runs on your computer.** The plugin is a connector address and a
  skill (text instructions); it has no scripts or local servers.
- **One server:** every tool call goes to the Fernweh travel server over
  HTTPS, signed in with your Fernweh account. It sends what the tool needs: a
  search term, a trip id, the stop or expense you add.
- **No other destinations.** The plugin sends nothing to anyone else and reads
  nothing from your computer.

## Affiliate links

Some tools return hotel, holiday-rental, flight and rental-car search links
(Booking, Agoda, Airbnb, Expedia) and route links (Rome2Rio). Hotel, flight
and rental-car links are affiliate links through Stay22: if you book through
them, Fernweh receives a small commission; your price stays the same. They
are always marked as such. Nothing is sent to those sites unless you open a
link yourself.

## Privacy

The assistant only sees what it asks the tools for: the public guide, your
trips and your saved list. Disconnect at any time in your Fernweh profile.
Read the [privacy policy](https://www.fernweh.guide/de/datenschutz#ki-assistent-konnektor);
help and contact are on the [Fernweh assistant page](https://www.fernweh.guide/de/ki-assistent).

This repository is a mirror of the plugin folder in the Fernweh repository;
changes are made there and copied over.
