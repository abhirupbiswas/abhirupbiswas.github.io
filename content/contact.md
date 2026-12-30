---
title: "Get in Touch"
hidemeta: true
description: "I am always open for discussions, exchanging ideas or just to chat."
---

*I am always open for discussions, exchanging ideas or just to chat.*

<div class="contact-grid">

  <div class="contact-col">
    <div class="contact-label">
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <rect x="2" y="4" width="20" height="16" rx="2"></rect>
        <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"></path>
      </svg>
      <span>Email</span>
    </div>
    <p class="contact-email">
      <a href="mailto:ab23ms103@iiserkol.ac.in">ab23ms103[at]iiserkol[dot]ac[dot]in</a>
    </p>
  </div>

  <div class="contact-col">
    <div class="contact-label">
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0Z"></path>
        <circle cx="12" cy="10" r="3"></circle>
      </svg>
      <span>Location</span>
    </div>
    <address class="contact-address">
      Room D208<br>
      Iswar Chandra Vidyasagar Hall<br>
      IISER Kolkata<br>
      Mohanpur, Nadia – 741246<br>
      West Bengal, India
    </address>
  </div>

</div>

<div class="contact-map">
  <iframe
    title="IISER Kolkata Campus Map"
    src="https://maps.google.com/maps?q=22.964487179868907,88.52360497939635&t=m&z=19&ie=UTF8&iwloc=&output=embed"
    loading="lazy"
    referrerpolicy="no-referrer-when-downgrade"
    allowfullscreen>
  </iframe>
</div>

<style>
.contact-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 28px 40px;
  margin: 28px 0 32px;
}

.contact-label {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 10px;
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  color: var(--darkcolor);
}

.contact-label svg {
  flex-shrink: 0;
}

.post-content .contact-email {
  margin: 0 0 12px 0;
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
  font-size: 0.92rem;
  word-break: break-word;
}

.post-content .contact-email a {
  text-decoration: none;
}

.post-content .contact-email a:hover {
  text-decoration: underline;
}

.post-content .contact-profiles {
  margin: 0;
  font-size: 0.95rem;
  color: var(--secondary);
}

.contact-address {
  font-style: normal;
  font-size: 1rem;
  line-height: 1.65;
  color: var(--content);
}

.contact-map {
  margin-top: 8px;
}

.contact-map iframe {
  display: block;
  width: 100%;
  height: 400px;
  border: 1px solid var(--border);
  border-radius: var(--radius);
}

/* Stack cleanly into one column on phones */
@media (max-width: 600px) {
  .contact-grid {
    grid-template-columns: 1fr;
    gap: 24px;
  }

  .contact-map iframe {
    height: 300px;
  }
}
</style>