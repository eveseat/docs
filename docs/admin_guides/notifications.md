![SeAT](https://i.imgur.com/aPPOxSK.png)

# Notifications

## Introduction

SeAT can send alerts to Discord, Slack or email, for example when a structure is attacked or a character's token stops working.

There are two parts to set up:

* **Integrations** are the places alerts are sent to, such as a Discord channel or an email address.
* **Groups** decide which alerts are sent, about whom, and to which integrations.

Both are in the `Notifications` section of the sidebar. You need to be an administrator or have the `Notifications Setup` permission (see [Authorizations]).

## Integrations

Open `Notifications` > `Integrations` and pick the type you need:

| Type    | What to enter                                                                               |
|---------|---------------------------------------------------------------------------------------------|
| Discord | A webhook URL. In Discord, open the channel settings, then `Integrations` > `Webhooks`.     |
| Slack   | The URL of an incoming webhook.                                                             |
| Email   | The address to send to. SeAT must be able to send email first, see [GMail] or [Mailgun].    |

Use the `Test` button to send a test message. It is sent by the workers, so it can take a moment to arrive. If nothing arrives, see [Alerts not arriving](#alerts-not-arriving).

!!! warning
    Anyone who knows a webhook URL can post to that channel. Treat it like a password.

## Groups

Open `Notifications` > `Notifications Groups`, create a group, then click `Edit`.

![Editing a group](../img/notifications_group.png)

### Integrations

The places this group sends to. A group can use several.

### Alerts

The events you want to hear about. While you search for an alert, icons show where it can be sent. Not every alert supports all three. Token alerts, for example, can't be sent by email.

After an update, new alerts are not added to your existing groups. Add the ones you want by hand.

### Affiliations

The corporations and characters the group is about. An alert is sent if it concerns one of them. For killmails, that means the victim or any attacker.

A group without affiliations sends its alerts for every corporation and character SeAT knows about. Squad and user account alerts always ignore affiliations.

### Mentions

People to ping with every alert this group sends. This is only available for Discord, where you can ping `@everyone`, `@here`, a role or a user.

### Settings

`Suppress duplicate notifications` is explained [below](#duplicate-alerts).

## When alerts are sent

* **In-game notifications and killmails** are only sent if they are less than an hour old. This way, adding a character doesn't flood your channels with old news. Killmails are sent with a delay of about five minutes.
* **Contracts** are sent when a contract appears and each time it changes. The alert is called `Contract Created`, but covers both.
* **Inactive members** are reported once their last logoff is about a month ago. The alert is called `Inactive Corporation Member` and gives the member's name, last logoff and ship. Without duplicate suppression it is sent again on every member list update, so turn on [that setting](#duplicate-alerts) for groups with this alert.

### Tokens and accounts

| Alert              | Sent when                                                                                         |
|--------------------|---------------------------------------------------------------------------------------------------|
| Registered Token   | A character is added to SeAT for the first time.                                                  |
| Invalidated Token  | A token stops working, for example because the player revoked it. At most once an hour per character. |
| Restored Token     | A character whose token was removed logs in again.                                                |
| Unlinked Token     | A character is unlinked from an account in SeAT.                                                  |
| Created User       | A new SeAT account is created.                                                                    |
| Deleted User       | A SeAT account is deleted. Its characters don't send alerts of their own.                         |

## Duplicate alerts

In EVE, everyone with the right roles gets their own copy of a notification. If ten directors are registered in SeAT, one attack can give you ten alerts.

Turn on `Suppress duplicate notifications` in the group settings to get one per integration. It is off by default and set for each group.

What counts as a duplicate depends on the alert:

| Alert                 | With the setting on                                                                                      |
|-----------------------|----------------------------------------------------------------------------------------------------------|
| In-game notifications | Copies with the same type, sender and content, up to 5 minutes apart, are sent once.                     |
| Killmails             | One alert per killmail.                                                                                  |
| Contracts             | One alert each time the status, accepted date or completed date changes.                                 |
| Inactive members      | One alert per absence. With the setting off, you get one every time SeAT updates the member list.        |

Two identical in-game notifications 10 minutes or more apart are treated as separate events, so a second attack is still reported. Between 5 and 10 minutes, it can go either way.

Squad, token and user account alerts are never suppressed. Alerts from plugins are only suppressed if the plugin supports it.

If an alert can't be delivered, it doesn't count as sent, and the next copy goes through.

## Alerts not arriving

1. Use the `Test` button of the integration. If the test arrives, check the alerts and affiliations of the group.
2. If it doesn't, look in the [log files] for `An error occurred while processing notification`. The error names the integration and the group, and gives the reason.
3. If there is no error either, make sure the workers are running.

[Authorizations]: authorizations.md
[GMail]: ../configuration/email_setup/gmail.md
[Mailgun]: ../configuration/email_setup/mailgun.md
[log files]: ../troubleshooting.md#checking-log-files
