{% extends "base.html" %}

{% block title %}{{ section.title }} | {{ config.title }}{% endblock %}
{% block description %}{{ section.description | default(value=config.description) | default(value="") }}{% endblock %}

{% block extra_head %}
<link rel="alternate" type="application/rss+xml" title="Opinie – RSS" href="{{ get_url(path='opinie/rss.xml', trailing_slash=false) }}">
<style>
  .tiles {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 1.5rem;
    margin: 2rem 0;
  }
  .tile {
    display: flex;
    flex-direction: column;
    gap: .5rem;
    padding: 1.25rem;
    border: 1px solid rgba(128, 128, 128, .35);
    border-radius: 12px;
    color: inherit;
    text-decoration: none;
    overflow-wrap: anywhere;
    transition: transform .15s, box-shadow .15s;
  }
  .tile:hover, .tile:focus-visible {
    transform: translateY(-3px);
    box-shadow: 0 6px 18px rgba(0, 0, 0, .15);
  }
  .tile h2 { margin: 0; font-size: 1.2rem; }
  .tile p { margin: 0; }
  .tile time { font-size: .85rem; opacity: .7; }
</style>
{% endblock %}

{% block content %}
<div class="container">
  <h1>{{ section.title }}</h1>
  {{ section.content | safe }}

  <div class="tiles">
    {% for page in section.pages %}
    <a class="tile" href="{{ page.permalink | safe }}">
      {% if page.date %}<time datetime="{{ page.date }}">{{ page.date | date(format="%d.%m.%Y") }}</time>{% endif %}
      <h2>{{ page.title }}</h2>
      {% if page.description %}<p>{{ page.description }}</p>{% endif %}
    </a>
    {% endfor %}
  </div>

  <p><a href="{{ get_url(path='opinie/rss.xml', trailing_slash=false) }}">Subskrybuj przez RSS</a></p>
</div>
{% endblock %}
