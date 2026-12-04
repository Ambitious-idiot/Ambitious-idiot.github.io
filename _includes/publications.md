{% assign labels = site.data.labels[page.lang] %}
{% assign pubs = site.data.publications | sort: "date" | reverse %}

<details open><summary class="pub-section-summary" style="cursor: pointer; display: list-item; font-size: 1.25em; font-weight: bold; margin: 0.6em 0; color: #333;">✨ {{ labels.highlights }}</summary>
{% for p in pubs %}
{% if p.highlight %}
<div class='paper-box'><div class='paper-box-image'><div>{% if p.badge %}<div class="badge">{{ p.badge }}</div>{% endif %}{% if p.image %}<img src='{{ p.image }}' alt="{{ p.title | escape }}" width="100%">{% endif %}</div></div><div class='paper-box-text' markdown="1">
  [{{ p.title }}]({{ p.paper_url }})

  {{ p.authors | join: ", " }}

  [**PDF**]({{ p.pdf_url }}){% if p.project_url %} \| [**{{ labels.project }}**]({{ p.project_url }}){% endif %}{% if p.stars_badge and p.code_url %} \| [![]({{ p.stars_badge }})]({{ p.code_url }}){% endif %}
</div></div>
{% endif %}
{% endfor %}

</details>

<details>
  <summary class="pub-section-summary" style="cursor: pointer; display: list-item; font-size: 1.25em; font-weight: bold; margin: 0.6em 0; color: #333;">
    📄 {{ labels.all_publications }}
  </summary>
{% for p in pubs %}
<div class='paper-box-light'>
<div class='paper-box-text' markdown="1">
[{{ p.title }}]({{ p.paper_url }})

{{ p.authors | join: ", " }}

{% if p.venue and p.venue != "" %}**{{ p.venue }}** \| {% endif %}[**PDF**]({{ p.pdf_url }}){% if p.project_url %} \| [**{{ labels.project }}**]({{ p.project_url }}){% endif %}{% if p.stars_badge and p.code_url %} \| [![]({{ p.stars_badge }})]({{ p.code_url }}){% endif %}
</div>
</div>
{% endfor %}
</details>
