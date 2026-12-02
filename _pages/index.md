---
layout: default
permalink: /
title: "Home"
---
<div class="hero">
  <img src="{{ '/assets/images/hero_collage.jpg' | relative_url }}" alt="Photos from the group's socials">
  <div class="hero-overlay"></div>
  <div class="hero-text">
    <h1>{{ site.title }}</h1>
    <p>{{ site.tagline }}</p>
  </div>
</div>

<section id="research">
  <div class="about-grid">

    <div class="about-text">
      <h2 class="section-title">About Us</h2>
      <p>Our main focus is on paleoclimate modelling across multiple timescales of Earth's history. Broadly speaking, our aims are twofold - (1) to better understand Earth's climate history, with a focus on the mechanisms and feedbacks that translate climate forcings into a climate response, and (2) to evaluate and improve climate models through paleo model-data comparisons, with the aim of improving future climate projections. In this regard, we work closely with the paleo data community in order to rigorously evaluate our climate models.</p>
      <p>The Bristol Paleo modelling group was founded in 2002, and is a part of the wider BRIDGE research group within the School of Geographical Sciences at the University of Bristol.</p>
      <p>We are a very international group, and we welcome visiting scientists from across the world, including visiting PhD and Masters students.</p>
    </div>

    <div class="cards-stack">

      <div class="card-icon">
        <div class="card-icon-badge"><i class="ti ti-users"></i></div>
        <div class="card-body">
          <h3>People</h3>
          <p>Meet our team of researchers.</p>
          <a class="card-link" href="{{ '/people/' | relative_url }}">View People <i class="ti ti-arrow-right"></i></a>
        </div>
      </div>

      <div class="card-icon">
        <div class="card-icon-badge"><i class="ti ti-books"></i></div>
        <div class="card-body">
          <h3>Publications</h3>
          <p>Browse our recent publications.</p>
          <a class="card-link" href="{{ '/publications/' | relative_url }}">View Publications <i class="ti ti-arrow-right"></i></a>
        </div>
      </div>

      <div class="card-icon">
        <div class="card-icon-badge"><i class="ti ti-door-enter"></i></div>
        <div class="card-body">
          <h3>Join Us</h3>
          <p>Open positions in the group.</p>
          <a class="card-link" href="{{ '/join/' | relative_url }}">View Positions <i class="ti ti-arrow-right"></i></a>
        </div>
      </div>

    </div>

  </div>
</section>

<section id="news">
  <h2 class="section-title">Latest News</h2>
  <div class="news-list">
    {% for item in site.data.news %}
    <div class="news-item">
      <span class="news-date">{{ item.date }}</span>
      <div class="news-content">
        <h4>{{ item.title }}</h4>
        <p>{{ item.description }}</p>
        {% if item.link and item.link_text %}
        {% assign news_url = item.link %}
        {% assign first_character = news_url | slice: 0 %}
        {% if first_character == '/' %}
          {% assign news_url = news_url | relative_url %}
        {% endif %}
        <a class="card-link" href="{{ news_url | escape }}">{{ item.link_text | escape }} <i class="ti ti-arrow-right" aria-hidden="true"></i></a>
        {% endif %}
      </div>
    </div>
    {% endfor %}
  </div>
</section>
