# Configuration

You can customise Queue Monitor’s settings using a PHP configuration file. This is optional: each setting has a default, so you only need to include the values you want to change.

To override a setting, create `queue-monitor.php` in your Craft project’s `/config` directory and return an array of setting names and values. For example, the following will allow up to five attempts for each job:

```php
<?php

return [
    'restartMaxTries' => 5,
];
```

All other settings keep their defaults. Add any further settings you want to change to the same array. The options below explain the available settings and their defaults. You can also manage these settings in the control panel under **Settings → Queue Monitor**.

## Configuration Options

::: reference
### `restartFailedJobs`

**Type:** `bool` · **Default:** `false`

Whether to automatically restart a failed queue job.
:::

::: reference
### `restartMaxTries`

**Type:** `int` · **Default:** `3`

The maximum number of times to attempt a job when [`restartFailedJobs`](#restartfailedjobs) is on, including the first attempt. For example, `3` allows two retries after the first failure.

Jobs that define their own retry rules aren't affected by this setting or [`restartInterval`](#restartinterval).
:::

::: reference
### `restartInterval`

**Type:** `int` · **Default:** `10`

The number of seconds to wait before a failed job can be retried. The retry starts the next time the queue runs after that.
:::

::: reference
### `sendFailedJobEmail`

**Type:** `bool` · **Default:** `false`

Whether to send an email to notify users the first time a queue job fails. No further email is sent if its automatic retries fail too.
:::

::: reference
### `failedJobUserGroup`

**Type:** `string|null` · **Default:** `null`

The user group (UID) to receive failed queue job notifications. Each user in this group will receive an emails.
:::

::: reference
### `failedJobEmails`

**Type:** `array` · **Default:** `[]`

Additional email addresses to receive failed queue job notifications. These recipients do not need to be Craft users.
:::

::: reference
### `monitorStalledQueue`

**Type:** `bool` · **Default:** `false`

Whether to monitor the queue for jobs that are waiting but not being processed. The check runs from a console command, so schedule it with cron as described in [Stalled Queue Monitoring](../feature-tour/usage.md#stalled-queue-monitoring).
:::

::: reference
### `stalledQueueThreshold`

**Type:** `int` · **Default:** `30`

The number of minutes a queue job can wait before the queue is considered stalled.
:::

::: reference
### `stalledQueueCheckInterval`

**Type:** `int` · **Default:** `30`

The minimum number of minutes between stalled queue notifications.
:::

::: reference
### `sendStalledQueueEmail`

**Type:** `bool` · **Default:** `false`

Whether to send an email when the queue appears stalled.
:::

::: reference
### `stalledQueueUserGroup`

**Type:** `string|null` · **Default:** `null`

The user group (UID) to receive stalled queue notifications. Each user in this group will receive an email.
:::

::: reference
### `stalledQueueEmails`

**Type:** `array` · **Default:** `[]`

Additional email addresses to receive stalled queue notifications. These recipients do not need to be Craft users.
:::

::: reference
### `stalledQueueWebhook`

**Type:** `string|null` · **Default:** `null`

A public HTTPS webhook URL to send stalled queue notifications. The endpoint must resolve only to publicly routable addresses and must not redirect.
:::
