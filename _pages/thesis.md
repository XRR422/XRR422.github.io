---
title: "Thesis"
permalink: /thesis/
author_profile: true
---

<section class="xr-home-hero">
  <span class="xr-home-kicker">PDF Library</span>
  <h2>Thesis and dissertation archive.</h2>
  <p class="xr-home-lead">This page supports both curated entries and an automatic PDF listing. If you later upload PDF files into <span class="xr-inline-code">files/theses/</span> in this public repository, the list below can refresh automatically without requiring a new publication markdown file for each upload.</p>
  <div class="xr-button-row">
    <a class="xr-button xr-button-primary" href="#pdf-library">Open PDF library</a>
    <a class="xr-button xr-button-secondary" href="{{ '/publications/' | relative_url }}">View citation-style entries</a>
  </div>
</section>

<section class="xr-section">
  <h2 class="xr-section-title">Featured Thesis Entries</h2>
  <div class="xr-card-grid">
    <div class="xr-card">
      <h3>PhD Thesis, University of Edinburgh</h3>
      <p>Research on multimodal behaviour recognition and cognitive state modelling using raw real-world human video data collected in educational settings.</p>
      <p><strong>Upload target:</strong> <span class="xr-inline-code">files/theses/phd-thesis.pdf</span></p>
    </div>
    <div class="xr-card">
      <h3>MPhil Thesis, University of Manchester</h3>
      <p>Research project on load balancing for parallel loop scheduling.</p>
      <p><a href="https://www.research.ed.ac.uk/files/534971113/RuanPhDLoadBalancingforParallelLoopScheduling.pdf">Open current PDF</a></p>
    </div>
  </div>
</section>

<section class="xr-section" id="pdf-library">
  <h2 class="xr-section-title">Automatic PDF Library</h2>
  <p class="xr-section-copy">The cards below are generated from the contents of <span class="xr-inline-code">files/theses/</span> in your GitHub repository. This means you can upload more PDFs later and the site can show them automatically.</p>
  <div id="xr-pdf-library" class="xr-pdf-loading">Loading PDF files from GitHub...</div>
</section>

<section class="xr-section">
  <h2 class="xr-section-title">How to add PDFs later</h2>
  <div class="xr-callout">
    Upload any new PDF into <span class="xr-inline-code">files/theses/</span>. After GitHub Pages deploys the change, this page can pick up those files automatically from the public repository contents. You only need manual <span class="xr-inline-code">.md</span> entries when you want full citation pages with abstracts and dedicated detail pages.
  </div>
</section>

<script>
  (function () {
    var target = document.getElementById("xr-pdf-library");
    if (!target) return;

    var owner = "XRR422";
    var repo = "Xingran-Ruan.github.io";
    var path = "files/theses";
    var apiUrl = "https://api.github.com/repos/" + owner + "/" + repo + "/contents/" + path;

    function prettyName(filename) {
      return filename
        .replace(/\.pdf$/i, "")
        .replace(/[-_]+/g, " ")
        .replace(/\b\w/g, function (char) { return char.toUpperCase(); });
    }

    function formatDate(value) {
      var date = new Date(value);
      if (Number.isNaN(date.getTime())) return "";
      return date.toLocaleDateString(undefined, { year: "numeric", month: "short", day: "numeric" });
    }

    fetch(apiUrl, { headers: { "Accept": "application/vnd.github+json" } })
      .then(function (response) {
        if (!response.ok) {
          throw new Error("GitHub API returned " + response.status);
        }
        return response.json();
      })
      .then(function (items) {
        var pdfs = Array.isArray(items) ? items.filter(function (item) {
          return item.type === "file" && /\.pdf$/i.test(item.name);
        }) : [];

        if (!pdfs.length) {
          target.className = "xr-pdf-empty";
          target.innerHTML = "No PDFs are in <span class=\"xr-inline-code\">files/theses/</span> yet. Upload one there and it will appear here.";
          return;
        }

        target.className = "xr-pdf-grid";
        target.innerHTML = pdfs.map(function (pdf) {
          return [
            "<article class=\"xr-pdf-card\">",
            "<h3>" + prettyName(pdf.name) + "</h3>",
            "<div class=\"xr-pdf-meta\">File: " + pdf.name + "</div>",
            "<p>Hosted from the repository folder and linked directly as a PDF document.</p>",
            "<a class=\"xr-button xr-button-primary\" href=\"" + pdf.download_url + "\">Open PDF</a>",
            "</article>"
          ].join("");
        }).join("");
      })
      .catch(function (error) {
        target.className = "xr-pdf-error";
        target.textContent = "The automatic GitHub PDF listing is not available right now. You can still link PDFs manually. Error: " + error.message;
      });
  }());
</script>
