---
title: Publications
permalink: /publications/
lead: "Also on [Google Scholar](https://scholar.google.com/citations?user=-kOZ8c0AAAAJ&hl=en)."
aside: publications
wide: true
---
{%- assign review = site.data.publications | where: "status", "review" -%}
<div class="pubs-layout">
{%- if review.size > 0 %}
<section class="pubs-review">
<h2 class="section">under review</h2>
<ul class="pubs">
  {%- for p in review %}{% include pub.html pub=p show_year=false %}{% endfor %}
</ul>
</section>
{%- endif %}

<section class="pubs-published">
{%- assign published = site.data.publications | where: "status", "published" -%}
{%- assign theses = published | where: "kind", "thesis" -%}
{%- assign reports = published | where: "kind", "report" -%}
{%- assign other = theses | concat: reports | sort: "year" | reverse -%}
{%- assign kinds = "conference,journal,workshop,other" | split: "," -%}
{%- for k in kinds %}
{%- if k == "other" -%}
  {%- assign items = other -%}{%- assign heading = "reports" -%}
{%- else -%}
  {%- assign items = published | where: "kind", k -%}{%- assign heading = k | append: "s" -%}
{%- endif -%}
{%- if items.size > 0 %}
<div class="pub-kind">
<h2 class="section">{{ heading }}</h2>
{%- assign groups = items | group_by: "year" -%}
{%- for g in groups %}
<details class="year-group"{% if forloop.first %} open data-first{% endif %}>
  <summary>{{ g.name }} <span class="count">· {{ g.size }} {% if g.size == 1 %}paper{% else %}papers{% endif %}</span></summary>
  <ul class="pubs">
    {%- for p in g.items %}{% include pub.html pub=p show_year=false %}{% endfor %}
  </ul>
</details>
{%- endfor %}
</div>
{%- endif %}
{%- endfor %}
</section>
</div>

<script>
  // topic filter: no tag selected = everything (latest year of each kind open); otherwise OR over selected tags
  (function () {
    var bar = document.getElementById('pub-filter');
    if (!bar) return;
    var groups = document.querySelectorAll('.pubs-published details.year-group');
    var kinds = document.querySelectorAll('.pubs-published .pub-kind');
    var selected = new Set();
    function apply() {
      bar.querySelectorAll('button').forEach(function (b) {
        b.setAttribute('aria-pressed', String(b.dataset.tag ? selected.has(b.dataset.tag) : selected.size === 0));
      });
      groups.forEach(function (g) {
        var hits = 0;
        g.querySelectorAll('li.pub').forEach(function (li) {
          var tags = li.dataset.tags.split(' ');
          var show = selected.size === 0 || tags.some(function (t) { return selected.has(t); });
          li.hidden = !show; hits += show;
        });
        g.hidden = hits === 0;
        g.querySelector('.count').textContent = '· ' + hits + (hits === 1 ? ' paper' : ' papers');
        g.open = selected.size ? hits > 0 : g.hasAttribute('data-first');
      });
      kinds.forEach(function (k) {
        k.hidden = !k.querySelector('details.year-group:not([hidden])');
      });
    }
    bar.addEventListener('click', function (e) {
      var b = e.target.closest('button');
      if (!b) return;
      var t = b.dataset.tag;
      if (!t) selected.clear();
      else if (selected.has(t)) selected.delete(t);
      else selected.add(t);
      apply();
    });
  })();

  document.addEventListener('click', function (e) {
    var b = e.target.closest('.bib-toggle');
    if (!b) return;
    var pre = b.closest('.pub').querySelector('.bibtex');
    pre.hidden = !pre.hidden;
    b.setAttribute('aria-expanded', String(!pre.hidden));
  });
</script>
