---
title: Home
---
<section class="v4-hero">
  <div class="v4-hero-media"><img src="{{ '/images/layout-v4/hero-smart-manufacturing.jpg' | relative_url }}" alt="Generated industrial AI and smart manufacturing visualization"></div>
  <div class="v4-hero-shade"></div>
  <div class="container v4-hero-inner">
    <div class="v4-hero-copy"><h1>Data-Driven Intelligence for<br>Advanced Manufacturing</h1><p>We develop data analytics, modeling, visualization, and intelligent systems to monitor, optimize, and control manufacturing processes and networks in the era of Industrial Internet.</p><a class="v4-orange-btn" href="{{ '/research/' | relative_url }}">Explore Our Research <span>→</span></a></div>
  </div>
</section>

<section class="v4-focus-wrap"><div class="container v4-focus-strip">
  <article><span class="v4-focus-icon">⌁</span><h3>Data Analytics</h3><p>Statistical modeling,<br>machine learning,<br>and optimization</p></article>
  <article><span class="v4-focus-icon">⚙</span><h3>Smart Manufacturing</h3><p>Process monitoring,<br>quality control, and<br>predictive maintenance</p></article>
  <article><span class="v4-focus-icon">✣</span><h3>Industrial Internet</h3><p>Fog/edge computing<br>and cyber-physical<br>systems</p></article>
  <article><span class="v4-focus-icon">◉</span><h3>Human–Machine<br>Collaboration</h3><p>Cognitive visualization<br>and adaptive interfaces</p></article>
  <article><span class="v4-focus-icon">⌬</span><h3>Additive Manufacturing<br>Networks</h3><p>Cyber-physical<br>additive manufacturing<br>and digital twins</p></article>
</div></section>

<section class="v4-home-panel v4-research-panel"><div class="container">
  <div class="v4-panel-title"><h2>Featured Research</h2></div>
  <div class="v4-research-grid">
    <article class="v4-research-card"><img src="{{ '/images/layout-v4/research-data-analytics.jpg' | relative_url }}" alt="Generated connected manufacturing analytics visualization"><div><h3>Data Analytics in Manufacturing</h3><p>Modeling, monitoring and control across manufacturing design, processes, and networks.</p><a href="{{ '/research/' | relative_url }}">Learn more →</a></div></article>
    <article class="v4-research-card"><img src="{{ '/images/layout-v4/research-industrial-internet.jpg' | relative_url }}" alt="Generated Industrial Internet and fog computing visualization"><div><h3>Industrial Internet &amp; Fog Computing</h3><p>Computation services, data integration, and real-time decision making at the edge.</p><a href="{{ '/research/' | relative_url }}">Learn more →</a></div></article>
    <article class="v4-research-card"><img src="{{ '/images/layout-v4/research-additive.jpg' | relative_url }}" alt="Generated cyber additive manufacturing visualization"><div><h3>Cyber Additive Manufacturing</h3><p>Data-driven control and digital twins for additive manufacturing systems and networks.</p><a href="{{ '/research/' | relative_url }}">Learn more →</a></div></article>
    <article class="v4-research-card"><img src="{{ '/images/layout-v4/research-cognitive.jpg' | relative_url }}" alt="Generated cognitive visualization and human-machine collaboration visualization"><div><h3>Cognitive Visualization</h3><p>Human-machine collaboration and adaptive visualization for complex decision support.</p><a href="{{ '/research/' | relative_url }}">Learn more →</a></div></article>
  </div>
</div></section>

<section class="v4-home-panel v4-news-panel"><div class="container">
  <div class="v4-panel-title v4-news-title"><h2>News</h2><a href="{{ '/news/' | relative_url }}">View all news →</a></div>
  <div class="v4-news-grid">
    {% for item in site.data.news limit:3 %}<article class="v4-news-card">
      <div class="v4-news-thumb">{% if forloop.first %}<img src="{{ '/images/layout-v4/news-data-quality.jpg' | relative_url }}" alt="Generated data quality illustration">{% elsif forloop.index == 2 %}<img src="{{ '/images/generated/domain-adaptation-project.svg' | relative_url }}" alt="Generated domain adaptation illustration">{% else %}<img src="{{ '/images/people/aditta-chowdhury.svg' | relative_url }}" alt="Neutral profile placeholder">{% endif %}</div>
      <div><time>{{ item.date | date: "%b %d, %Y" }}</time><h3><a href="{{ item.link | relative_url }}">{{ item.title }}</a></h3><p>{{ item.summary }}</p><a class="v4-read-more" href="{{ item.link | relative_url }}">Read more →</a></div>
    </article>{% endfor %}
  </div>
</div></section>
