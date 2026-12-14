---
title: "Tripeptide Studio (2026)"
year: 2026
collection: projects
permalink: /projects/project10
---

Tripeptide Studio is a Windows desktop prototype that turns a three-amino-acid sequence into an interactive 3D structure. It lets users preview a single molecule, compare candidate conformations, and pack copies of a selected structure into a box for export.

The app uses Python and RDKit for structure generation and integrates xTB, CREST, and PACKMOL through WSL. It saves calculation settings, structures, and logs in separate job folders so users can revisit and compare runs.

<figure>
  <img src="{{ '/images/tripeptide-studio-1.webp' | relative_url }}" alt="Tripeptide Studio structure generation and 3D preview" loading="lazy">
</figure>

<figure>
  <img src="{{ '/images/tripeptide-studio-2.webp' | relative_url }}" alt="Tripeptide Studio PACKMOL setup and packed molecule preview" loading="lazy">
</figure>
