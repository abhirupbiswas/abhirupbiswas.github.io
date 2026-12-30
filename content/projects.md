---
title: "Projects"
hidemeta: true
description: "A chronological timeline of my projects and research experiences."
---

<!-- *A chronological timeline of my projects and research experiences.* -->

---

<div class="year-group">
<div class="year-label">2026</div>

### Spectral Line Broadening and its dependence on stellar atmospheric factors

Studied about spectral lines and line broadening and which factors play a dominant role in shaping, producing the corresponding line profile. Later, used HERMES observational dataset on Kepler stars to evaluate the radial velocity, effective temperature, surface gravity of some of the stars.

### Estimation of Shock Pressure from meteorite impact

Explored the techniques of estimating shock pressure from mineral grains in the meteorite or impact site. It involved experimental analysis of the samples such as micro-Raman and micro-FTIR.

</div>

---

<div class="year-group">
<div class="year-label">2025</div>

### Protoplanetary Disk Modeling Code

Learned about protoplanetary disks and its physical and chemical evolution, and how such a setup can be modelled computationally.

### 21cm Cosmology & Morphological Analysis

Analyzed ionized and neutral hydrogen bubbles using simulated radio array data tailored to the future Square Kilometre Array (SKA) telescope to study cosmic reionization morphology.

</div>

<style>
.year-group {
  position: relative;
}

/* Floats the year into the left whitespace without shifting the main column */
.year-label {
  position: absolute;
  top: -4px;
  right: calc(100% + 36px);
  text-align: right;
  white-space: nowrap;
  font-size: 2.5rem;
  font-weight: 300;
  line-height: 1.2;
  color: var(--secondary);
}

/* Extra breathing room when a single year has multiple projects */
.post-content .year-group h5 ~ h5 {
  margin-top: 2.25rem;
}

/* On narrower screens, move the year inline above the projects so it won't clip */
@media (max-width: 1060px) {
  .year-label {
    position: static;
    text-align: left;
    margin-bottom: 14px;
    font-size: 1.35rem;
  }
}
</style>


