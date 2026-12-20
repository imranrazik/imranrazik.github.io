---
layout: default
title: CV & Resume
---
# CV &amp; Resume

<div class="doc-viewer">
  <div class="doc-tabs" role="tablist" aria-label="Document selector">
    <button class="doc-tab active" role="tab" aria-selected="true" data-doc="cv">
      <span class="doc-meta">
        <span class="doc-label">Full Academic</span>
        <span class="doc-title">Curriculum Vitae</span>
        <span class="doc-pages">6 Pages · PDF</span>
      </span>
    </button>

    <button class="doc-tab" role="tab" aria-selected="false" data-doc="resume">
      <span class="doc-meta">
        <span class="doc-label">Concise Overview</span>
        <span class="doc-title">Resume</span>
        <span class="doc-pages">1 Page · PDF</span>
      </span>
    </button>
  </div>

  <div class="doc-toolbar">
    <span class="doc-status" id="doc-status">Viewing: Curriculum Vitae (6 Pages)</span>
    <div class="doc-actions">
      <a id="doc-open" href="/assets/docs/Razik_CV.pdf" target="_blank" rel="noopener">Open in New Tab ↗</a>
      <a id="doc-download" href="/assets/docs/Razik_CV.pdf" download="Razik_CV.pdf">Download PDF ↓</a>
    </div>
  </div>

  <div class="doc-frame-wrap">
    <iframe id="doc-iframe" title="Document Preview"></iframe>
  </div>

  <div class="doc-mobile-fallback">
    <p>Inline PDF previews are not supported on most mobile browsers.</p>
    <div class="doc-mobile-actions">
      <a id="doc-mobile-open" class="doc-btn-primary" href="/assets/docs/Razik_CV.pdf" target="_blank" rel="noopener">Open PDF ↗</a>
      <a id="doc-mobile-download" class="doc-btn-secondary" href="/assets/docs/Razik_CV.pdf" download="Razik_CV.pdf">Download PDF ↓</a>
    </div>
  </div>
</div>

<script>
  const docs = {
    cv: { label: "Viewing: Curriculum Vitae (6 Pages)", file: "/assets/docs/Razik_CV.pdf", filename: "Razik_CV.pdf" },
    resume: { label: "Viewing: Resume (1 Page)", file: "/assets/docs/Razik_Resume.pdf", filename: "Razik_Resume.pdf" }
  };

  const isDesktop = () => window.innerWidth > 768;
  const iframe = document.getElementById("doc-iframe");
  const statusEl = document.getElementById("doc-status");
  const openLinks = [document.getElementById("doc-open"), document.getElementById("doc-mobile-open")];
  const dlLinks = [document.getElementById("doc-download"), document.getElementById("doc-mobile-download")];
  const tabs = document.querySelectorAll(".doc-tab");

  function selectDoc(key) {
    const doc = docs[key];
    tabs.forEach(t => {
      const active = t.dataset.doc === key;
      t.classList.toggle("active", active);
      t.setAttribute("aria-selected", active);
    });
    statusEl.textContent = doc.label;
    openLinks.forEach(a => a.href = doc.file);
    dlLinks.forEach(a => { a.href = doc.file; a.setAttribute("download", doc.filename); });
    if (isDesktop()) iframe.src = doc.file;
  }

  tabs.forEach(t => t.addEventListener("click", () => selectDoc(t.dataset.doc)));
  selectDoc("cv");
</script>
