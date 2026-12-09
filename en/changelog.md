---
layout: default
lang: en
title: Release Notes
description: What changed in each version of AmetrineVault.
alt_lang: /changelog/
permalink: /en/changelog/
---

# Release Notes

You can check your version in the app under Settings → About this app.

Version numbers are shared across all platforms. Some versions are released only for some platforms (marked "For"), and release dates may differ slightly between app stores.

The "latest version" shown in the app's Settings is the newest version released for your platform. If your version is the same or newer, the app says you're using the latest version. Older versions of the app show the newest version released for all platforms, so they may show a number older than the one you're using.

{% for release in site.data.changelog %}
<article class="entry" id="v{{ release.version }}">
  <h2>{{ release.version }}</h2>
  <p class="entry-date"><time datetime="{{ release.date | date: '%Y-%m-%d' }}">{{ release.date | date: '%B %-d, %Y' }}</time>{% if release.platforms %}{%- assign pn = '' -%}{%- for p in release.platforms -%}{%- case p -%}{%- when 'windows' -%}{%- assign n = 'Windows' -%}{%- when 'macos' -%}{%- assign n = 'macOS' -%}{%- when 'ios' -%}{%- assign n = 'iPad' -%}{%- when 'android' -%}{%- assign n = 'Android' -%}{%- else -%}{%- assign n = p -%}{%- endcase -%}{%- if forloop.first -%}{%- assign pn = n -%}{%- else -%}{%- assign pn = pn | append: ', ' | append: n -%}{%- endif -%}{%- endfor -%}<span class="entry-platforms"> (For: {{ pn }})</span>{% endif %}</p>
  <ul>
    {% for note in release.notes.en %}<li>{{ note }}</li>
    {% endfor %}
  </ul>
</article>
{% endfor %}
