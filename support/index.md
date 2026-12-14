---
layout: page
title: Support
description: How to reach Duskfire Labs for help with our apps.
---

Need help with one of our apps, found a bug, or have an idea? Email us at [{{ site.support_email }}](mailto:{{ site.support_email }}).

To help us answer quickly, please include:

- the app's name and version (shown in the App Store or in the app's settings)
- your device model and iOS version
- what you expected to happen and what happened instead

We aim to reply within a few business days.

## App help and policies

{% for app in site.data.apps %}{% assign base = '/apps/' | append: app.slug | append: '/' %}
- **{{ app.name }}:** [about]({{ base | relative_url }}), [privacy policy]({{ base | append: 'privacy/' | relative_url }}), [terms of use]({{ base | append: 'terms/' | relative_url }})
{% endfor %}

## Privacy questions

For questions about your data or to make a privacy request, email [{{ site.privacy_email }}](mailto:{{ site.privacy_email }}).
