---
owner_slack: "#govuk-developers"
title: How we use GOV.UK Notify
section: Emails
type: learn
layout: manual_layout
parent: "/manual.html"
---

[GOV.UK Notify][notify] is a Government-as-a-Platform service that allows
clients of their API to send emails, text messages and letters. We use GOV.UK
Notify to send emails to users - both members of the public and publishers.
Historically, we've also used Amazon SES directly to send emails, but that's
being phased out in favour of GOV.UK Notify.

[notify]: https://www.notifications.service.gov.uk/

We have three main services on GOV.UK Notify (nine in total as we have a service
for each environment):

- **[GOV.UK Email]**

  This service is used by Email Alert API only. It's used to send public-facing
  email updates about pieces of content on GOV.UK. It's our biggest sender of
  emails generating millions of emails per day.

  The [Email Alert API Product dashboard] shows usage over time.

  **Note:** GOV.UK Notify limits this account (as a special case) to a daily
  limit of 8 million emails, at a maximum rate of roughly 400 messages per
  second (in fact they define this as 24,000 messages per rolling minute),
  meaning that we should adhere to these limits when using Notify to deliver
  emails for our applications. We set our rate slightly below that at 21,600
  requests per second in the [SendEmailJob][SendEmailJob]. If you wish to
  double check these figures you could ask in their slack channel #govuk-notify.

  - **[GOV.UK Email (Integration)]** and **[GOV.UK Email (Staging)]**

  These services are used to test emails sent by the Email Alert API in
  integration and staging. Access is typically only needed by the team that owns
  the Email Alert API.

- **[GOV.UK Publishing]**

  This service is used by our publishing applications. It's used to send
  publisher-facing emails. The type of email can vary a lot, but a typical
  example might be to receive an email when a scheduled document on GOV.UK has
  been automatically published.

- **[GOV.UK Publishing Integration]**

  The instance of GOV.UK Publishing used in the integration environment.

- **[GOV.UK Publishing Staging]**

  The instance of GOV.UK Publishing used in the staging environment.

- **[GOV.UK]**

  This service is reserved for public-facing applications that do not use the Email Alert Api
  to send emails. It is currently not used, and has no API Keys (which avoids the overhead
  of rotating them).

[Email Alert API Product dashboard]: https://grafana.blue.production.govuk.digital/dashboard/file/email_alert_api_product.json?refresh=1m&orgId=1
[SendEmailJob]: https://github.com/alphagov/email-alert-api/blob/main/app/jobs/send_email_job.rb#L4

## Accessing the dashboard

**[👉 Sign in to the GOV.UK Notify dashboard](https://www.notifications.service.gov.uk/sign-in)**

You'll need to use your own account, which should have been created as part of [getting production admin access](/manual/rules-for-getting-production-access.html#production-admin-access).

If you lack an account, ask your tech lead or a [GOV.UK Senior Tech member](/manual/ask-for-help.html#contact-senior-tech) to invite you to the relevant services or request to join the service via the [Notify website](https://www.notifications.service.gov.uk/join-a-service/choose).

For those with integration admin, give access to the following with 'See dashboard' permission only:

- [GOV.UK Publishing Integration]

For those with production deploy, give access to the following with 'See dashboard' permission only:

- [GOV.UK]
- [GOV.UK Email]
- [GOV.UK Publishing]
- [GOV.UK Publishing Integration]
- [GOV.UK Publishing Staging]

For those with production admin, give access to the following with all permissions except 'Manage settings, team and usage':

- [GOV.UK]
- [GOV.UK Email]
- [GOV.UK Publishing]
- [GOV.UK Publishing Integration]
- [GOV.UK Publishing Staging]

Members of Senior Tech and Technical Leads are also given the 'Manage settings, team and usage' permission.

## Rotating API Keys

GOV.UK Notify suggests that API keys should be rotated every 6 months, or when a member of the service team leaves. Create a new key in Notify's dashboard (give it a date name so that we know when it was created), and update the equivalent secret in Secrets Manager. The API Integration section on Notify's dashboard includes a message log, so you should be able to see when the new key is being used. Once it is, you can revoke the old key.

## Getting urgent support

GOV.UK Notify provides 24/7 support for emergencies. They commit to providing a response to emergencies within 30 minutes.

Request support here: <https://www.notifications.service.gov.uk/support>.

## Receiving emails from GOV.UK Notify

**Note:** we have [specific documentation][email-alert-api-receive-emails] for
receiving Email Alert API emails in the integration and staging.

[email-alert-api-receive-emails]: /repos/email-alert-api/receiving-emails-from-email-alert-api-in-integration-and-staging.html

GOV.UK Notify services have two modes: live and [trial][trial-mode]. Our
production services are all in live mode; most other services are in trial
mode. In this mode emails will only be sent to members of the service or email
address in the allow-list, any request to send an email to another email
address will fail.

[trial-mode]: https://www.notifications.service.gov.uk/using-notify/trial-mode

To receive emails in integration and staging through GOV.UK Notify, you should
add yourself to the service:

1. Choose the service in the appropriate environment and navigate to
   "Team members".

2. The members with the permission `Manage settings, team and usage` will be
   able to add you to this team.

The GOV.UK Publishing services are a special case: for these services,
integration and staging also run in production mode. This is because
[Signon](../apps/signon.html) needs to be able to send emails to all users,
even in integration and production. However, most of the apps using this
service use a team-only API key with the same restriction; only Signon has a
live key.

[GOV.UK]: https://www.notifications.service.gov.uk/services/ca5ec9d0-3074-4495-bb15-dd6cf176d7ce
[GOV.UK Email]: https://www.notifications.service.gov.uk/services/539d63a1-701d-400d-ab11-f3ee2319d4d4
[GOV.UK Email (Integration)]: https://www.notifications.service.gov.uk/services/a4b5303c-bea0-4aa7-b3bd-7e5f1d25ff65
[GOV.UK Email (Staging)]: https://www.notifications.service.gov.uk/services/ecfc7e2f-5145-45a6-9413-5d9b6e813ea9
[GOV.UK Publishing]: https://www.notifications.service.gov.uk/services/a4b5303c-bea0-4aa7-b3bd-7e5f1d25ff65
[GOV.UK Publishing Integration]: https://www.notifications.service.gov.uk/services/51c6b7b7-f7dc-421c-9105-7b73774cfb43
[GOV.UK Publishing Staging]: https://www.notifications.service.gov.uk/services/bc3f82d4-3125-40d2-9f33-1486e91c55ab
