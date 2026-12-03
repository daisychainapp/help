---
description: Match each person in a Campaign to the upcoming Mobilize or Solidarity Tech event nearest to them
icon: location-dot
---

# Inviting People to Their Closest Event

When you're recruiting for many events at once, such as a weekend of canvasses across a state, you don't need a separate Campaign for each one. Daisychain can match each person in your audience to the upcoming event nearest to them and send each of them a link to their own event.

This works with the **Recruit Mobilize Attendees** and **Recruit Solidarity Tech Attendees** goals. Choose the goal in the Basics step, then choose **Automatically match each person to their closest upcoming event.** The Mobilize version doesn't need a Mobilize API key.

### Choosing which events can be matched

The lookup settings decide which events a person can be invited to:

* **Max distance:** how far an in-person event can be from the person's address. People farther than this from every matching in-person event are skipped, unless there's a matching virtual event to invite them to instead.
* **When:** choose **Upcoming events** with a **Minimum days away** to only invite people to events at least that many days after the Campaign sends, or **On specific dates** to only match events starting on those dates. Dates are each event's local date.
* **Event types and tags:** narrow the events to certain kinds (for example, only canvasses or only virtual events) or tags.
* **Mobilize only:** an **Event campaign**, and **UTM source, medium and campaign** values added to the event link.
* **Solidarity Tech only:** a **Chapter**. Only Solidarity Tech events with a public event page can be matched.

### Writing the message

When you choose the closest event option, the message starts with text that fills in each person's event:

```
We're holding {{ closest.title }} near you on {{ closest.start_at | date: "%b %d at %-I%P" }}. Can you make it? RSVP here: {{ closest.url }}
```

You can edit it like any other message. The `closest` fields you'll use most are:

* `{{ closest.title }}`: the event's name
* `{{ closest.start_at }}`: when it starts. Use the `date` filter to format it, as above.
* `{{ closest.url }}`: the link to RSVP, tracked so RSVPs from it are credited to this Campaign
* `{{ closest.location.street_address }}` and `{{ closest.location.locality }}`: the address and city, for in-person events
* `{{ closest.is_virtual }}`: whether the event is virtual

Use the message preview to cycle through people in your audience and check that each one's event looks right. See [Personalized Content](../personalized-content/) for more on variables and filters.

### Checking who will be invited

The **Event Matches** panel shows how many people will be invited, to how many events, and who will be skipped and why:

* **No usable address:** the person has no address Daisychain can place, so they can't be matched to an event. Add an address, or filter them out of the audience.
* **Too far away:** they're farther than the max distance from every matching in-person event, and there's no virtual event to fall back to.
* **No matching events:** if no upcoming events match the lookup settings, no one can be invited, and the Campaign can't be sent until events match.

The panel also tells you if a matching event won't get any invites because nobody in the audience is closer to it than to another event. If many people are skipped, change the lookup settings on the Basics step, such as raising the max distance or allowing more dates.

{% hint style="info" %}
Matching uses each person's most recent location, so the numbers in the Event Matches panel are an estimate until the Campaign sends.
{% endhint %}
