# Geonote

A collection of [Notes](#language-theory) and [Problems](#dynamic-programming)
{: .colophon}

A work-in-progress collection of theory notes meant as a quick reference and review material. The notes range from the foundations of programming languages (type systems, OOP, closures) to the theory of computation (reductions, complexity classes, algorithmic cost), plus a few refreshers on mathematics and statistics.

The collection ends with a section of classic problems from technical interviews and programming competitions, each solved with several approaches (plain recursion, dynamic programming, closed forms).

{% comment %}
The cards come from _data/notes.yml and use the same classes as geoteo.net
(its style.css is already loaded by the layout). They are divs, not ul/li:
on Geopages the shared CSS puts the bullets back on lists (.markdown-body ul).
{% endcomment %}
<style>
  /* Title and subtitle as on geoteo.net: on Geopages the h1 has a wide
     margin (.markdown-body h1) that would push the subtitle away. */
  .markdown-body h1 { margin-bottom: .2rem; }
  /* Note cards have no language line under the description. */
  .repo-card .repo-desc { margin: 0; }
  /* Section and card titles as on geoteo.net: plain monospace, without
     the inline-code background of Geopages. */
  .repo-group code,
  .repo-head code { background: none; padding: 0; border-radius: 0; font-size: .9rem; }
  /* No anchor-js icon next to section titles, as on geoteo.net: the
     anchor (#<id>) is still there and works. */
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
