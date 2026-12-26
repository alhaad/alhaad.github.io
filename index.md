---
layout: default
---

<section class="home-bio">
  <div class="home-bio-text">
    <p class="home-role">Principal Engineer, Google DeepMind · Bengaluru</p>
    <p>
      I lead LLM inference and serving efficiency efforts across frontier models at Google DeepMind.
      Over 13+ years at Google across the Bay Area and Bengaluru, I have built low-latency, high-throughput
      distributed systems spanning web-scale Search serving infrastructure, the
      <a href="https://fuchsia.dev/">Fuchsia</a> operating system, and real-time Search verticals — where I led
      the Sports vertical and built the 30-engineer Local &amp; Travel verticals team in Bengaluru.
    </p>
    <p>
      I studied Computer Science and Engineering at
      <a href="https://en.wikipedia.org/wiki/Indian_Institute_of_Technology_Kharagpur">IIT Kharagpur</a>
      (B.Tech. Hons + M.Tech.). Here I write about LLM serving systems, hardware rooflines, and distributed
      systems from first principles.
    </p>
  </div>
  <img class="home-avatar" src="{{ '/assets/photo.jpg' | relative_url }}" alt="Alhaad Gokhale" />
</section>

<section class="home-section">
  <div class="section-header">
    <h2 class="section-heading">Talks</h2>
  </div>
  <div class="talk-card">
    <div class="talk-header">
      <span class="talk-title">Scaling Model Inference</span>
      <span class="talk-meta">Nov 2026 · Bengaluru</span>
    </div>
    <p class="talk-summary">
      Why the inference frontier has become the model frontier. Derives distributed LLM serving from hardware
      rooflines and Transformer math — covering prefill/decode disaggregation, chunked prefill, prefix caching,
      speculative decoding, and open co-design problems.
    </p>
    <div class="talk-links">
      {%- comment -%} Add <a href="{{ '/assets/scaling-model-inference-2026.pdf' | relative_url }}">Slides (PDF) ↗</a> once the deck PDF is exported. {%- endcomment -%}
      <a href="https://luma.com/jzlwudmg">Event page ↗</a>
    </div>
  </div>
</section>

<section class="home-section">
  <div class="section-header">
    <h2 class="section-heading">Publications &amp; Patents</h2>
    <a class="section-header-link" href="{{ site.scholar_url }}">Google Scholar ↗</a>
  </div>
  <ul class="pub-list">
    <li class="pub-item">
      <span>
        <a class="pub-title" href="https://arxiv.org/abs/2607.02770">Gemma 4 Technical Report</a>
        <span class="pub-venue"> · Gemma Team, Google DeepMind (<span class="pub-id">arXiv:2607.02770</span>)</span>
      </span>
      <span class="pub-year">2026</span>
    </li>
    <li class="pub-item">
      <span>
        <span class="pub-title">A budget-based policy for operating system scheduling of background tasks</span>
        <span class="pub-venue"> · Technical Disclosure Commons</span>
      </span>
      <span class="pub-year">2018</span>
    </li>
    <li class="pub-item">
      <span>
        <span class="pub-title">System and Method for Automatically Synchronizing Responses to Conditions on Devices</span>
        <span class="pub-venue"> · US Patent App. 15/808,153</span>
      </span>
      <span class="pub-year">2017</span>
    </li>
    <li class="pub-item">
      <span>
        <span class="pub-title">An ESOP-based reversible circuit synthesis flow using simulated annealing</span>
        <span class="pub-venue"> · Springer India</span>
      </span>
      <span class="pub-year">2015</span>
    </li>
    <li class="pub-item">
      <span>
        <span class="pub-title">Automated classification of quilt photographs into crazy and non-crazy</span>
        <span class="pub-venue"> · IS&amp;T/SPIE Electronic Imaging</span>
      </span>
      <span class="pub-year">2011</span>
    </li>
  </ul>
</section>