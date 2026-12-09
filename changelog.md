---
layout: default
lang: ja
title: 変更履歴
description: AmetrineVault の各バージョンの変更内容。
alt_lang: /en/changelog/
permalink: /changelog/
---

# 変更履歴

お使いのバージョンは、アプリの「設定」→「このアプリについて」で確認できます。

バージョンの番号はすべての OS で共通です。ただし、一部の OS だけに配信したバージョン（「対象」と書いてあるもの）もあり、ストアでの公開は OS ごとに日付が前後することがあります。

アプリの設定画面に出る「最新バージョン」は、お使いの OS に配信したバージョンの中で最新のものです。お使いのバージョンがそれと同じか新しいときは「最新です」と表示します。古いバージョンのアプリでは、すべての OS に配信したバージョンの中で最新のものを表示するため、お使いのバージョンより古い番号が出ることがあります。

{% for release in site.data.changelog %}
<article class="entry" id="v{{ release.version }}">
  <h2>{{ release.version }}</h2>
  <p class="entry-date"><time datetime="{{ release.date | date: '%Y-%m-%d' }}">{{ release.date | date: '%Y年%-m月%-d日' }}</time>{% if release.platforms %}{%- assign pn = '' -%}{%- for p in release.platforms -%}{%- case p -%}{%- when 'windows' -%}{%- assign n = 'Windows' -%}{%- when 'macos' -%}{%- assign n = 'macOS' -%}{%- when 'ios' -%}{%- assign n = 'iPad' -%}{%- when 'android' -%}{%- assign n = 'Android' -%}{%- else -%}{%- assign n = p -%}{%- endcase -%}{%- if forloop.first -%}{%- assign pn = n -%}{%- else -%}{%- assign pn = pn | append: '・' | append: n -%}{%- endif -%}{%- endfor -%}<span class="entry-platforms">（対象: {{ pn }}）</span>{% endif %}</p>
  <ul>
    {% for note in release.notes.ja %}<li>{{ note }}</li>
    {% endfor %}
  </ul>
</article>
{% endfor %}
