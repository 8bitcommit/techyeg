---
layout: single
title: "About Us"
permalink: /about/
---

Technical project management, systems design, and remote consulting for homeowners and small businesses—delivered locally in Edmonton. We bridge the gap between complex technology and practical execution, keeping your projects on track and your digital environments secure.

<style>
  .services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    margin-top: 2rem;
    text-align: center;
  }
  .service-card img {
    width: 100%;
    height: 180px; /* consistent height */
    object-fit: cover; /* crop neatly */
    border-radius: 8px;
  }
  .service-card {
    padding: 1rem;
    border-radius: 12px;
    box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    background: #fff;
  }
</style>

<div class="services-grid">

  <div class="service-card">
    <img src="{{ '/assets/images/Tv-mount.jpg' | relative_url }}" alt="Project Management & Oversight">
    <p><strong>Project Management</strong><br>Scoping, vendor/contractor coordination, and PMP-backed delivery for tech upgrades.</p>
  </div>

  <div class="service-card">
    <img src="{{ '/assets/images/Network.jpg' | relative_url }}" alt="Systems & Networking">
    <p><strong>Systems & Networking</strong><br>Network design, Wi-Fi optimization, and resilient backup strategies.</p>
  </div>

  <div class="service-card">
    <img src="{{ '/assets/images/Speakers.jpg' | relative_url }}" alt="Smart Home & AV Architecture">
    <p><strong>Smart Home & AV</strong><br>Vendor-neutral planning and architecture for audio, video, and automation.</p>
  </div>
  
  <div class="service-card">
    <img src="{{ '/assets/images/secure.jpg' | relative_url }}" alt="Security & Remote Support">
    <p><strong>Security & Support</strong><br>Privacy hardening, malware recovery, and remote OS troubleshooting.</p>
  </div>

</div>
