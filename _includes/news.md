{% assign labels = site.data.labels[page.lang] %}
{% assign news = site.data.news | sort: "date" | reverse %}
<ul>
{% for n in news %}
  {% assign content = n.content %}
  {% if page.lang == 'zh-CN' %}{% assign content = n.content_zh | default: n.content %}{% endif %}
  {% if forloop.index <= 5 %}
  <li><em>{{ n.date | replace: "-0", "." | replace: "-", "." }}</em>: &nbsp;{{ content | markdownify | remove: '<p>' | remove: '</p>' }}</li>
  {% else %}
  <li class='news-extra' style='display:none'><em>{{ n.date | replace: "-0", "." | replace: "-", "." }}</em>: &nbsp;{{ content | markdownify | remove: '<p>' | remove: '</p>' }}</li>
  {% endif %}
{% endfor %}
{% if news.size > 5 %}
  <li style="list-style:none;margin-top:-0.4em;"><button id="news-more-btn" onclick="var els=document.querySelectorAll('.news-extra'),expanded=els[0].style.display!=='none';els.forEach(el=>el.style.display=expanded?'none':'list-item');this.textContent=expanded?'{{ labels.more }} »':'{{ labels.less }} «';" style="background:none;border:none;color:#52adc8;cursor:pointer;padding:0;font-size:1em;">{{ labels.more }} &raquo;</button></li>
{% endif %}
</ul>
