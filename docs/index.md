---
layout: default
title: Bienvenido a mi blog de IAW
---
Soy Leandro Cruz Nina, estudiante de ASIR. En este blog recojo mi investigación sobre los gestores de contenidos y los generadores de sitios estáticos.

## Entradas

<div class="cards">
{% for post in site.posts %}
  <a class="card" href="{{ post.url | relative_url }}"><strong>{{ post.title | escape }}</strong><span>Publicado el {{ post.date | date: "%d/%m/%Y" }}</span></a>
{% endfor %}
</div>

Este sitio se ha preparado con Jekyll para su publicación en GitHub Pages.
