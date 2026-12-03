---
owner_slack: "#govuk-publishing"
title: Deploy an emergency banner
parent: "/manual.html"
layout: manual_layout
section: Publishing
important: true
---

In emergencies, GOV.UK can display important information in a banner at the top
of each page of the website.

> There is also [a non-emergency sitewide banner](/manual/global-banner.html),
> used to convey important information on GOV.UK which is not deemed
> emergency-level information.

## When to deploy an emergency banner

GOV.UK publishes an emergency banner when there is:

- a notable death
- a national emergency
- a local emergency

The [GOV.UK Programme Team on-call](https://governmentdigitalservice.pagerduty.com/schedules/PCK3XB2) (also known as the Senior Management Team escalations contact) make the decision as to whether to deploy an emergency banner.

This is expected to be actioned by a GDS content designer (from Content Operations if in office hours, or the on-call content person if out of hours).
The content designer must have GDS Admin permission in Whitehall Publisher in order to deploy the emergency banner.

## Deploy an emergency banner

### 1. Obtain the content for the banner

The GOV.UK Programme Team on-call will provide:

- the [type of emergency banner](#types-of-emergency-banners):
  notable death, national emergency or local emergency.
- text for the heading

They may optionally also provide:

- text for the 'short description' (a sentence displayed under the heading)
- a URL for users to find more information (a relative URL if it's on www.gov.uk)
- alternative link text for the "More information" link

### 2. Deploy the banner

Navigate to one of the following locations in Whitehall Publisher and enter the details as provided:

- [Integration](https://whitehall-admin.integration.publishing.service.gov.uk/government/admin/emergency_banner)
- [Staging](https://whitehall-admin.staging.publishing.service.gov.uk/government/admin/emergency_banner)
- [Production](https://whitehall-admin.publishing.service.gov.uk/government/admin/emergency_banner)

### 3. Check that the banner works

Most GOV.UK pages have a cache `max-age` of 5 minutes. After deploying the
emergency banner you should expect to see the banner on all GOV.UK pages within
10 minutes.

Once the banner deployment completes:

1. Wait 1 minute to allow frontend application caches to expire.
1. Visit a page and add a cache-bust query string (a question mark followed by
   some random string of your choice) to the URL.
1. Don't forget to change the URL to reflect the environment (staging,
   production) that you are checking.
1. Wait 10 minutes, then check that the emergency banner is visible without the
   cache-bust string.

You must check that:

- the banner displays as expected
- the header, short description and link text are correct
- the link (if applicable) works
- the banner is the right colour: black for notable death, red for national
  emergency, green for local emergency

If the banner doesn't show, see [Troubleshoot the emergency banner](#troubleshoot-the-emergency-banner).

#### Some example pages to check

- [https://www.gov.uk/](https://www.gov.uk/) ([staging](https://www-origin.staging.publishing.service.gov.uk/))
- [https://www.gov.uk/financial-help-disabled](https://www.gov.uk/financial-help-disabled) ([staging](https://www-origin.staging.publishing.service.gov.uk/financial-help-disabled))
- [https://www.gov.uk/government/organisations/hm-revenue-customs](https://www.gov.uk/government/organisations/hm-revenue-customs) ([staging](https://www-origin.staging.publishing.service.gov.uk/government/organisations/hm-revenue-customs))
- [https://www.gov.uk/search](https://www.gov.uk/search) ([staging](https://www-origin.staging.publishing.service.gov.uk/search))

## Remove an emergency banner

Navigate to one of the following locations in Whitehall Publisher and press the "Remove banner" button:

- [Integration](https://whitehall-admin.integration.publishing.service.gov.uk/government/admin/emergency_banner)
- [Staging](https://whitehall-admin.staging.publishing.service.gov.uk/government/admin/emergency_banner)
- [Production](https://whitehall-admin.publishing.service.gov.uk/government/admin/emergency_banner)

> You must have GDS Admin permission for Whitehall Publisher in order to remove the emergency banner.

---

## Troubleshoot the emergency banner

### Background

- The information for the emergency banner is stored in the ConfigMap `govuk-apps-emergency-banner` in the
  EKS Kubernetes cluster. This ConfigMap is automounted on frontend apps as a config file at
  `/etc/emergency-banner/configmap.yaml`
- A [controller in
  Whitehall](https://github.com/alphagov/whitehall/blob/main/app/controllers/admin/emergency_banner_controller.rb)
  updates the ConfigMap when a publisher deploys or removes the banner.
- A Reloader task in the Kubernetes cluster watches the ConfigMap. When it detects a change, it restarts
  all frontend apps with the configMap mounted.
- The [govuk_web_banner](https://github.com/alphagov/govuk_web_banners) gem, included in frontend
  apps, is responsible for reading the data from the mounted config file at application bootup and rendering
  the banner into all pages.

### The banner is not showing / not clearing

Usually this is because some cached content has not yet expired. This could be
in the frontend rendering apps or in your browser.

1. Double-check that you are looking at the right environment.
1. Use a fresh private/Incognito window so that your testing is not affected by
   browser state such as cookies or cache.
1. Check whether the banner appears on www-origin
   ([staging](https://www-origin.staging.publishing.service.gov.uk),
   [production](https://www-origin.production.publishing.service.gov.uk)). If
   the banner works on origin but not on www.gov.uk, wait 5 minutes then try
   again.
   - It is possible to [flush pages from the CDN
     cache](/manual/purge-cache). This
     should not be necessary unless there is a bug or misconfiguration in
     GOV.UK.
1. [Inspect the ConfigMap](#inspect-the-configmap) to check whether the banner
   data was stored successfully.
1. [Inspect the mounted config file](#inspect-the-mounted-config-file) to check whether the banner
   data was mounted correctly on the frontend apps.
1. Try forcing a redeploy of the app responsible for rendering the page you're looking at.
1. Try clearing the frontend memcache. Log into the AWS web console for the
   appropriate environment, find [frontend-memcached-govuk under Elasticache,
   Memcached
   clusters](https://eu-west-1.console.aws.amazon.com/elasticache/home?region=eu-west-1#/memcached/frontend-memcached-govuk)
   and press the Reboot button. The UI will ask you to confirm the request.

### Inspect the ConfigMap

You can query Kubernetes to check whether the banner data has been stored.

1. Describe the resource:

    ```bash
    kubectl -n apps describe configmap govuk-apps-emergency-banner
    ```

1. If an emergency banner is active, the Data section of the output should look similar to:

    ```bash
    Data
    ====
    config.yaml:
    ----
    ---
    deployed: true
    campaign_class: local-emergency
    heading: Test Emergency
    link:
    link_text:
    short_description:"
    ```

    If there is no banner, the Data section should look like this:

    ```
    Data
    ====
    config.yaml:
    ----
    ---
    deployed: false
    ```

### Inspect the mounted config file

You can query apps to ensure that the mounted config file matches the ConfigMap

1. View `/etc/emergency-banner/config.yaml` on an app

    ```bash
    kubectl -n apps exec -it deploy/frontend -- more /etc/emergency-banner/config.yaml
    ```

1. The output should resemble the Data section from the ConfigMap

---

## Types of emergency banners

### Death of a notable person

A large **black** banner is displayed on all GOV.UK pages, including the homepage.

The wording to use in the template will be the official title of the
deceased and the years of their life, for example 'His Royal Highness Henry VIII
1491 to 1547'. The text should link to their official biography.

#### GOV.UK Homepage

![Banner with large, bold, white heading text on a black background, above the the usual Welcome to GOV.UK heading](images/emergency_publishing/notable-death-homepage.jpg)

#### Other pages

![Banner with small, bold heading text on a black background, above the breadcrumb bar and ordinary page title](images/emergency_publishing/notable-death.jpg)

### National emergency (level 1 or category 2)

A large **red** banner is displayed on all GOV.UK pages, including the homepage.

#### GOV.UK Homepage

![Banner with large, bold, white heading text on a red background, above the usual Welcome to GOV.UK heading](images/emergency_publishing/national-emergency-homepage.jpg)

#### Other pages

![Banner with small, bold heading text on a red background, above the breadcrumb bar and ordinary page title](images/emergency_publishing/national-emergency.jpg)

### Localised large-scale emergency (level 2 or category 1)

A large **green** banner is displayed on all GOV.UK pages, including the homepage.

These incidents will not be processed outside of business hours.

#### GOV.UK Homepage

![Banner with large, bold, white heading text on a green background, above the the usual Welcome to GOV.UK heading](images/emergency_publishing/local-emergency-homepage.jpg)

#### Other pages

![Banner with small, bold heading text on a green background, above the breadcrumb bar and ordinary page title](images/emergency_publishing/local-emergency.jpg)
