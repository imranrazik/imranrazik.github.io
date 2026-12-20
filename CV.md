---
layout: default
title: CV & Resume
---
# Curriculum Vitae

<div class="doc-viewer">
  <!-- Swiss-style Tab Bar -->
  <div class="doc-tabs" role="tablist" aria-label="Document selector">
    <button
      class="doc-tab active"
      role="tab"
      aria-selected="true"
      data-doc="cv">
      <span class="doc-index">01</span>
      <span class="doc-meta">
        <span class="doc-label">Full Academic</span>
        <span class="doc-title">Curriculum Vitae</span>
        <span class="doc-pages">6 Pages · PDF</span>
      </span>
    </button>

    <button
      class="doc-tab"
      role="tab"
      aria-selected="false"
      data-doc="resume">
      <span class="doc-index">02</span>
      <span class="doc-meta">
        <span class="doc-label">Concise Overview</span>
        <span class="doc-title">Resume</span>
        <span class="doc-pages">1 Page · PDF</span>
      </span>
    </button>
  </div>

  <!-- Action Toolbar -->
  <div class="doc-toolbar">
    <span class="doc-status" id="doc-status">Viewing: Curriculum Vitae (6 Pages)</span>
    <div class="doc-actions">
      <a id="doc-open" href="/assets/docs/Razik_CV.pdf" target="_blank" rel="noopener">Open in New Tab ↗</a>
      <a id="doc-download" href="/assets/docs/Razik_CV.pdf" download="Razik_CV.pdf">Download PDF ↓</a>
    </div>
  </div>

  <!-- PDF Viewer Frame -->
  <div class="doc-frame-wrap">
    <iframe
      id="doc-iframe"
      src="/assets/docs/Razik_CV.pdf"
      title="Document Preview"
      loading="lazy">
    </iframe>
  </div>
</div>

<script>
  const docs = {
    cv: {
      label: "Viewing: Curriculum Vitae (6 Pages)",
      file: "/assets/docs/Razik_CV.pdf",
      filename: "Razik_CV.pdf"
    },
    resume: {
      label: "Viewing: Resume (1 Page)",
      file: "/assets/docs/Razik_Resume.pdf",
      filename: "Razik_Resume.pdf"
    }
  };

  const tabs = document.querySelectorAll(".doc-tab");
  const iframe = document.getElementById("doc-iframe");
  const statusEl = document.getElementById("doc-status");
  const openEl = document.getElementById("doc-open");
  const downloadEl = document.getElementById("doc-download");

  tabs.forEach((tab) => {
    tab.addEventListener("click", () => {
      const key = tab.dataset.doc;
      const doc = docs[key];

      tabs.forEach((t) => {
        const isActive = t === tab;
        t.classList.toggle("active", isActive);
        t.setAttribute("aria-selected", isActive);
      });

      if (iframe.getAttribute("src") !== doc.file) {
        iframe.src = doc.file;
      }
      statusEl.textContent = doc.label;
      openEl.href = doc.file;
      downloadEl.href = doc.file;
      downloadEl.setAttribute("download", doc.filename);
    });
  });
</script>
