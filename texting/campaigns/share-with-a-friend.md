---
description: Ask supporters to forward a message to a friend from their own phone, and track who shares
icon: share-nodes
---

# Share with a Friend

A message from someone you know gets more attention than one from an organization. The **Share with a Friend** goal turns each person in your Campaign into a messenger: they get a link, tap it, and send a message you've written to their own friends from their own phone.

{% hint style="info" %}
Share with a Friend needs URL shortening turned on for your account, because each person gets their own tracked link.
{% endhint %}

### Setting it up

1. Create a Campaign and choose **Share with a Friend** as the goal in the Basics step.
2. Write the **Message for their friend**. This is what the friend receives. It can use [personalized content](../personalized-content/) about the person sharing it, such as their first name.
3. Optionally add a **Photo or video to share** with it, or a charm.
4. In the Content step, write the message your audience receives. It starts with a suggested message that includes `{{ share_url }}`, the person's share link:

```
Hi {{ person.first_name }}, can you remind a friend to vote? Tap here to send them a message from your phone: {{ share_url }}
```

Keep `{{ share_url }}` in the message so each person gets their link.

### What happens when someone shares

When a person taps their link, a page opens with the message for their friend, filled in for them, and a button that opens their phone's share options. They choose who to send it to and how, such as a text or a messaging app, and send it themselves. Daisychain never sees or texts the friend's number.

### Tracking shares

* The [Campaign Report](campaign-report.md) shows how many people opened their share link and how many shared.
* Each share appears on the person's timeline as **Shared with a Friend**.
* You can find people who shared with the **Shared Message With a Friend** activity filter, and start an [Automation](../../organizing/automations/) when someone shares with the **Shared with a Friend** trigger, for example to thank them or ask them to do more.
