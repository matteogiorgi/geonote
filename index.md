# Geonote

Una collezione di [Appunti](#teoria-linguaggi) e [Problemi](#programmazione-dinamica)
{: .colophon}

Raccolta work in progress di note teoriche pensate come riferimento rapido e materiale di ripasso. Gli appunti spaziano dai fondamenti dei linguaggi di programmazione (sistemi di tipi, OOP, closure) alla teoria della computazione (riduzioni, classi di complessità, costo algoritmico) e qualche richiamo di matematica e statistica.

Chiude la raccolta una sezione di problemi tipici da colloquio tecnico e competizioni, risolti con più approcci (ricorsione diretta, programmazione dinamica, forme chiuse).

{% comment %}
Le schede vengono da _data/notes.yml, con le stesse classi di geoteo.net
(il suo style.css è già caricato dal layout). Sono div e non ul/li: sulle
Geopage il CSS condiviso rimette i pallini agli elenchi (.markdown-body ul).
{% endcomment %}
<style>
  /* Titolo e sottotitolo come su geoteo.net: sulle Geopage l'h1 ha un
     margine ampio (.markdown-body h1) che staccherebbe il sottotitolo. */
  .markdown-body h1 { margin-bottom: .2rem; }
  /* Le schede delle note non hanno la riga del linguaggio sotto la descrizione. */
  .repo-card .repo-desc { margin: 0; }
  /* Titoli delle sezioni e delle schede come su geoteo.net: monospazio
     semplice, senza lo sfondo del codice inline delle Geopage. */
  .repo-group code,
  .repo-head code { background: none; padding: 0; border-radius: 0; font-size: .9rem; }
  /* Niente icona di anchor-js accanto ai titoli delle sezioni, come su
     geoteo.net: l'ancora (#<id>) resta e funziona. */
  .repo-group .anchorjs-link { display: none; }
</style>

{% for group in site.data.notes -%}
<h2 class="repo-group" id="{{ group.id }}"><code>{{ group.title }}</code></h2>
<div class="repos">
{%- for note in group.notes -%}
{%- assign page_ = site.pages | where: "path", note.path | first -%}
{%- assign title_ = note.title | markdownify | remove: "<p>" | remove: "</p>" | strip -%}
<div class="repo-card" id="{{ note.path | split: '/' | last | remove: '.md' }}">
<div class="repo-head">
{%- if page_ -%}<code><a href="{{ page_.url | relative_url }}">{{ title_ }}</a></code>{%- else -%}<code>{{ title_ }}</code>{%- endif -%}
{%- if note.wip -%}<span class="badge">WIP</span>{%- endif -%}
</div>
<p class="repo-desc">{{ note.description | markdownify | remove: "<p>" | remove: "</p>" | strip }}</p>
</div>
{%- endfor -%}
</div>
{% endfor %}
