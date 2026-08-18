---
title: Home
---
{% assign home = site.data.home %}
<section class="v4-hero">
  <div class="v4-hero-media"><img src="{{ home.hero.image | relative_url }}" alt="{{ home.hero.image_alt }}"></div>
  <div class="v4-hero-shade"></div>
  <div class="container v4-hero-inner">
    <div class="v4-hero-copy"><h1>{{ home.hero.title }}</h1><p>{{ home.hero.description }}</p><a class="v4-orange-btn" href="{{ home.hero.button_url | relative_url }}">{{ home.hero.button_label }} <span>→</span></a></div>
  </div>
</section>

<section class="v4-focus-wrap"><div class="container v4-focus-strip">
  {% for item in home.focus_areas %}<article><span class="v4-focus-icon">{{ item.icon }}</span><h3>{{ item.title }}</h3><p>{{ item.description }}</p></article>{% endfor %}
</div></section>

<section class="v4-home-panel v4-research-panel"><div class="container">
  <div class="v4-panel-title"><h2>Featured Research</h2></div>
  <div class="v4-research-grid">
    {% for item in home.featured_research %}<article class="v4-research-card"><img src="{{ item.image | relative_url }}" alt="{{ item.alt }}"><div><h3>{{ item.title }}</h3><p>{{ item.summary }}</p><a href="{{ item.link | relative_url }}">Learn more →</a></div></article>{% endfor %}
  </div>
</div></section>

<section class="v4-home-panel v4-news-panel"><div class="container">
  <div class="v4-panel-title v4-news-title"><h2>News</h2><a href="{{ '/news/' | relative_url }}">View all news →</a></div>
  <div class="v4-news-grid">
    {% for item in site.data.news limit:home.news_limit %}<article class="v4-news-card">
      <div class="v4-news-thumb">{% if forloop.first %}<img src="{{ '/images/layout-v4/news-data-quality.jpg' | relative_url }}" alt="Generated data quality illustration">{% elsif forloop.index == 2 %}<img src="{{ '/images/generated/domain-adaptation-project.svg' | relative_url }}" alt="Generated domain adaptation illustration">{% else %}<img src="{{ '/images/people/aditta-chowdhury.svg' | relative_url }}" alt="Neutral profile placeholder">{% endif %}</div>
      <div><time>{{ item.date | date: "%b %d, %Y" }}</time><h3><a href="{{ item.link | relative_url }}">{{ item.title }}</a></h3><p>{{ item.summary }}</p><a class="v4-read-more" href="{{ item.link | relative_url }}">Read more →</a></div>
    </article>{% endfor %}
  </div>
</div></section>
