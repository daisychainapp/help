---
description: Bring your Solidarity Tech users into Daisychain and recruit for your Solidarity Tech events
icon: people-group
---

# Solidarity Tech

The Solidarity Tech integration brings your Solidarity Tech users into Daisychain as people, keeps texting and email permissions in step between the two, and lets you recruit people for events hosted on Solidarity Tech.

### Setup

1. In Solidarity Tech, create an API key under **Settings > API Keys**.
2. In Daisychain, go to **Settings > Integrations > Solidarity Tech** and add the API key.
3. Choose how opt-outs move between the two tools (see below).
4. Start the initial import. It reads all of your Solidarity Tech users and can take a while for a large organization. You can leave the page while it runs.

After the first import, Daisychain checks Solidarity Tech for new and updated users every hour. You can also sync the latest users by hand from the integration's Status tab.

If Solidarity Tech rejects the API key, for example because it was deleted, the integration is turned off until you enter a current key.

### Texting and email permissions

Solidarity Tech keeps one text permission and one email permission per person, so they apply to the whole person in Daisychain.

**From Solidarity Tech to Daisychain:**

* People Solidarity Tech can text or email are subscribed to that channel in Daisychain, unless they already subscribed or opted out in Daisychain.
* When Solidarity Tech can't email someone, they're opted out of email on every address Daisychain has for them.
* **Import SMS opt-outs:** when Solidarity Tech can't text someone, opt them out of texts on every number Daisychain has for them, including ones that subscribed through Daisychain. Turn this off to keep texting them from Daisychain.

**From Daisychain to Solidarity Tech** (off unless you turn them on):

* **Sync SMS opt-outs:** when someone opts out of texts in Daisychain, also remove their permission to be texted in Solidarity Tech.
* **Sync email unsubscribes:** when someone unsubscribes from email in Daisychain, also remove their permission to be emailed in Solidarity Tech.

See [Subscription Statuses](../managing-data/subscription-statuses.md) for what subscribed and opted out mean in Daisychain.

### Events and RSVPs

Solidarity Tech event RSVPs appear on each person's timeline, showing their response and whether it was confirmed. You can find people by RSVP with the **Solidarity Tech Event RSVP** activity filter.

### Recruiting for events

Choose **Recruit Solidarity Tech Attendees** as a [Campaign](../texting/campaigns/) goal to invite people to your events and track the RSVPs the Campaign brings in. You can:

* **Invite your audience to one event:** paste the event's page address, on your Solidarity Tech domain or your own, and put `{{ solidarity_tech_event_url }}` in your message where the link should go.
* **Match each person to their closest upcoming event:** filter by event type, tags and chapter. See [Inviting People to Their Closest Event](../texting/campaigns/inviting-people-to-their-closest-event.md).

### Removing the integration

Removing the integration stops syncing. People it already imported stay in Daisychain.
