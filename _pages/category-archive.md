---
title: "Categorie"
layout: single
permalink: /categorie/
author_profile: false
classes: wide
---

<style>
.cg-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:1.25rem;margin:0 0 2rem}
.cg-grid:has(~ .cg-sec:target){display:none}
.cg-card{display:flex;flex-direction:column;background:#fff;border:1px solid #e6e6e6;border-radius:14px;overflow:hidden;text-decoration:none !important;color:inherit;transition:box-shadow .2s,transform .2s,border-color .2s}
.cg-card:hover{box-shadow:0 8px 24px rgba(0,0,0,.09);transform:translateY(-2px);border-color:#95d600}
.cg-img{aspect-ratio:16/9;background:#f2f2f2;overflow:hidden}
.cg-img img{width:100%;height:100%;object-fit:cover;display:block;transition:transform .5s}
.cg-card:hover .cg-img img{transform:scale(1.05)}
.cg-body{padding:1rem 1.1rem 1.15rem;display:flex;flex-direction:column;gap:.45rem;flex:1}
.cg-name{font-size:1.2rem;font-weight:700;line-height:1.3;color:#111;margin:0}
.cg-desc{font-size:.92rem;color:#666;line-height:1.55;margin:0;display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden}
.cg-count{margin-top:auto;padding-top:.4rem;font-size:.72rem;font-weight:700;letter-spacing:.12em;text-transform:uppercase;color:#3f6b00}
.cg-sec{display:none;margin:0 0 2.5rem}
.cg-sec:target{display:block}
.cg-back{display:inline-block;margin:0 0 1rem;font-size:.9rem;color:#3f6b00;text-decoration:none}
.cg-back:hover{text-decoration:underline}
.cg-title{margin:0 0 .25rem;font-size:1.6rem;font-weight:700;line-height:1.3;color:#111}
.cg-head p{margin:0 0 1.1rem !important;color:#666;max-width:46rem}
.cg-sec .exr{gap:.75rem;max-width:none}
.cg-sec .exr-i{grid-template-columns:minmax(0,240px) minmax(0,1fr);gap:1.25rem;padding:.6rem;box-shadow:none}
.cg-sec .exr-i:hover{box-shadow:0 4px 14px rgba(0,0,0,.07)}
.cg-sec .exr-t{font-size:1.15rem}
.cg-sec .exr-d{font-size:.95rem}
@media(max-width:760px){.cg-sec .exr-i{grid-template-columns:1fr;gap:.75rem}}
</style>

{% assign cats = site.categories | sort %}

<div class="cg-grid">
{% for cat in cats %}
{% assign cat_data = site.data.categorie | where: "nome", cat[0] | first %}
{% assign first_post = cat[1] | first %}
<a class="cg-card" href="#{{ cat[0] | slugify }}">
  <div class="cg-img">{% if first_post.header.teaser %}<img src="{{ first_post.header.teaser | relative_url }}" alt="{{ cat[0] }}" loading="lazy" decoding="async">{% endif %}</div>
  <div class="cg-body">
    <div class="cg-name">{{ cat[0] | capitalize }}</div>
    {% if cat_data.descrizione and cat_data.descrizione != "" %}<p class="cg-desc">{{ cat_data.descrizione | strip_html }}</p>{% endif %}
    <span class="cg-count">{{ cat[1].size }} {% if cat[1].size == 1 %}articolo{% else %}articoli{% endif %}</span>
  </div>
</a>
{% endfor %}
</div>

{% for cat in cats %}
{% assign cat_data = site.data.categorie | where: "nome", cat[0] | first %}
{% assign items = cat[1] | sort: "ordine" %}
<section class="cg-sec" id="{{ cat[0] | slugify }}">
  <a class="cg-back" href="{{ '/categorie/' | relative_url }}">&larr; Tutte le categorie</a>
  <div class="cg-head">
    <div class="cg-title">{{ cat[0] | capitalize }}</div>
    {% if cat_data.descrizione and cat_data.descrizione != "" %}<p>{{ cat_data.descrizione | strip_html }}</p>{% endif %}
  </div>
  {% include ex-lista.html items=items vista="riga" thumb=true cta="Scopri" %}
</section>
{% endfor %}
