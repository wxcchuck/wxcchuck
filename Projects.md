---
layout: page
title: Projects
permalink: /projects
---

<ul class="project-cards">
  <li class="project-card">
    <h2><a href="{{ '/carbonnotes' | relative_url }}">Carbon Notes</a></h2>
    <div class="project-card-foot">
      <p>A module-by-module guide to Whole Life Carbon Assessment (WLCA), with practical tips from training and real-world practice.</p>
      <ul class="project-notes">
      {%- assign carbon_notes = site.categories['carbon-notes'] | sort: 'date' | reverse -%}
      {%- for post in carbon_notes limit: 3 %}
        <li><a href="{{ post.url | relative_url }}">{{ post.title | remove: 'Carbon Notes ' | escape }}</a></li>
      {%- endfor %}
      </ul>
    </div>
  </li>
  <li class="project-card">
    <h2><a href="{{ '/projects/wlca-scope-matrix' | relative_url }}">WLCA Scope Matrix</a></h2>
    <p>Fifteen UK carbon frameworks compared on the dimensions that decide whether two numbers can be compared at all.</p>
  </li>
  <li class="project-card">
    <h2><a href="{{ '/projects/wlca-modules' | relative_url }}">WLCA modules and RIBA Plan of Work</a></h2>
    <p>The life cycle modules drawn against the RIBA stages that describe them, and the end-of-life modules left uncovered.</p>
  </li>
  <li class="project-card">
    <h2><a href="{{ '/projects/wlca-timeline' | relative_url }}">Whole life carbon policy timeline</a></h2>
    <p>UK standards, guidance and policy from 2011 to 2026, showing which version was in force in any given year.</p>
  </li>
  <li class="project-card">
    <h2><a href="{{ '/projects/2x-iphone-photos' | relative_url }}">2X iPhone Photos</a></h2>
    <p>The ordinary and extraordinary, the strange and the familiar, captioned by where and when.</p>
  </li>
</ul>

<script>
(function () {
  // Give the cards new sizes on every visit. The order stays the same, and
  // without JavaScript the stylesheet's default layout is used.
  var cards = document.querySelectorAll('.project-card');
  function pick(list) { return list[Math.floor(Math.random() * list.length)]; }

  // Split the cards into blocks: 1 = full width, 2 = side by side, 3 = one tall beside two stacked
  var blocks = [], left = cards.length;
  while (left > 0) {
    var last = blocks[blocks.length - 1];
    var size = pick([1, 2, 2, 3, 3].filter(function (n) {
      return n <= left && !(n === 1 && last === 1) && !(left - n === 1 && n === 1);
    }).concat(left === 1 ? [1] : []));
    blocks.push(size);
    left -= size;
  }

  var i = 0, row = 1;
  function place(column, rows) {
    var card = cards[i++];
    card.style.setProperty('--column', column);
    card.style.setProperty('--row', rows);
    card.style.setProperty('--height', 190 + Math.floor(Math.random() * 170) + 'px');
  }
  blocks.forEach(function (size) {
    var split = pick([5, 6, 7, 8, 9]); // grid line where the two sides meet
    var one = '1 / ' + split, two = split + ' / 13';
    if (size === 1) place('1 / 13', row);
    if (size === 2) { place(one, row); place(two, row); }
    if (size === 3) {
      if (Math.random() < 0.5) { place(one, row + ' / span 2'); place(two, row); place(two, row + 1); }
      else { place(one, row); place(one, row + 1); place(two, row + ' / span 2'); }
    }
    row += size === 3 ? 2 : 1;
  });
})();
</script>
