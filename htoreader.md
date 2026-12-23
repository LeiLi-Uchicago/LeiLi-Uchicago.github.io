---
layout: page
title: HTOreader
subtitle: A hybrid demultiplexing strategy that improves performance and robustness of cell hashing
---

<style type="text/css">
/* --- HTOreader project page (warm orange accent) --- */
.hto {
  --hto-accent: #e8590c;
  --hto-accent-dark: #b8430a;
  --hto-accent-soft: rgba(232,89,12,.10);
  --hto-accent-line: rgba(232,89,12,.22);
  --hto-amber: #52606e;
  font-size: 0.97rem;
}
.hto h2 {
  margin: 40px 0 6px; padding-bottom: 6px;
  font-size: 1.45rem; font-weight: 700; color: var(--hto-accent);
  border-bottom: 2px solid var(--hto-accent-line);
}
.hto h3 { margin: 24px 0 6px; font-size: 1.08rem; font-weight: 700; color: #233; }
.hto p { line-height: 1.6; }

/* hero */
.hto-hero {
  margin: 4px 0 6px; padding: 22px 24px;
  border: 1px solid var(--hto-accent-line); border-radius: 14px;
  background: linear-gradient(135deg, rgba(232,89,12,.07), rgba(232,89,12,.02));
}
.hto-hero p { margin: 0; font-size: 1.04rem; line-height: 1.62; color: #2d2a3b; }
.hto-badges { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 16px; }
.hto-badges a, .hto-badges span {
  display: inline-block; padding: 4px 13px; border-radius: 999px;
  font-size: 0.78rem; font-weight: 600; white-space: nowrap; text-decoration: none !important;
}
.hto-badges a { background: var(--hto-accent); color: #fff !important; }
.hto-badges a:hover { background: var(--hto-accent-dark); }
.hto-badges span { background: var(--hto-accent-soft); color: var(--hto-accent-dark); }

/* key numbers */
.hto-stats {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 14px; margin: 24px 0 4px;
}
.hto-stat {
  padding: 14px 16px; border-radius: 12px;
  background: var(--hto-accent-soft); border-left: 3px solid var(--hto-accent);
}
.hto-stat b { display: block; font-size: 1.4rem; line-height: 1.1; color: var(--hto-accent-dark); }
.hto-stat span { font-size: 0.8rem; color: #566; }

/* lists */
.hto-list { margin: 14px 0 6px; padding: 0; list-style: none; }
.hto-list li {
  position: relative; padding: 11px 0 11px 18px;
  border-bottom: 1px solid rgba(0,0,0,.06); font-size: .93rem; line-height: 1.55;
}
.hto-list li:last-child { border-bottom: 0; }
.hto-list li::before {
  content: ""; position: absolute; left: 0; top: 19px;
  width: 7px; height: 7px; border-radius: 50%; background: var(--hto-accent);
}
.hto-list b { color: #233; }

/* figure */
.hto-figure {
  margin: 20px 0 6px; padding: 18px;
  border: 1px solid rgba(0,0,0,.09); border-radius: 14px; background: #fff;
}
.hto-figure svg { display: block; width: 100%; height: auto; }
.hto-caption { margin-top: 10px; font-size: 0.83rem; color: #667; line-height: 1.5; }

/* cards */
.hto-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 14px; margin: 18px 0 6px; }
.hto-card { padding: 15px 17px; border: 1px solid rgba(0,0,0,.09); border-radius: 12px; background: #fff; }
.hto-card h4 { margin: 0 0 7px; font-size: 0.97rem; font-weight: 700; color: var(--hto-accent-dark); }
.hto-card p { margin: 0; font-size: 0.88rem; color: #555; line-height: 1.5; }

/* tables */
.hto-table-wrap { overflow-x: auto; margin: 18px 0 6px; }
table.hto-table { width: 100%; border-collapse: collapse; font-size: 0.88rem; }
table.hto-table th, table.hto-table td { padding: 9px 10px; text-align: right; white-space: nowrap; }
table.hto-table th:first-child, table.hto-table td:first-child { text-align: left; white-space: normal; }
table.hto-table thead th {
  border-bottom: 2px solid var(--hto-accent-line); color: var(--hto-accent-dark);
  font-weight: 700; font-size: 0.8rem;
}
table.hto-table tbody tr { border-bottom: 1px solid rgba(0,0,0,.06); }
table.hto-table.hto-text th, table.hto-table.hto-text td { text-align: left; white-space: normal; }
table.hto-table tbody tr.hto-best { background: var(--hto-accent-soft); font-weight: 700; color: var(--hto-accent-dark); }

/* code */
.hto pre {
  margin: 14px 0; padding: 15px 17px; border-radius: 12px;
  background: #f4f4f8; border: 1px solid rgba(0,0,0,.09); overflow-x: auto;
  font: 13px/1.65 ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; color: #2c2c3a;
}
.hto code {
  font: .92em/1.5 ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  background: var(--hto-accent-soft); color: var(--hto-accent-dark);
  padding: 1px 6px; border-radius: 5px;
}
.hto pre code { background: none; color: inherit; padding: 0; }

/* callout + example */
.hto-callout {
  margin: 20px 0 6px; padding: 16px 18px;
  border-left: 3px solid var(--hto-amber); background: rgba(82,96,110,.08);
  border-radius: 0 10px 10px 0; font-size: .93rem; line-height: 1.6; color: #33404d;
}
.hto-callout b { color: #27313c; }
.hto-example {
  margin: 20px 0 6px; padding: 18px 20px;
  border: 1px solid var(--hto-accent-line); border-radius: 14px; background: var(--hto-accent-soft);
}
.hto-example b { color: var(--hto-accent-dark); }
.hto-example p { margin: 8px 0 0; font-size: .93rem; color: #5a4231; }
.hto-btn {
  display: inline-block; margin-top: 13px; padding: 9px 18px; border-radius: 999px;
  background: var(--hto-accent); color: #fff !important; text-decoration: none !important;
  font-weight: 600; font-size: .88rem;
}
.hto-btn:hover { background: var(--hto-accent-dark); }

/* resources */
.hto-res { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 14px; margin: 18px 0 6px; }
.hto-res a {
  display: block; padding: 15px 17px; border-radius: 12px;
  border: 1px solid rgba(0,0,0,.09); background: #fff; text-decoration: none !important;
  transition: transform .15s ease, box-shadow .15s ease;
}
.hto-res a:hover { transform: translateY(-2px); box-shadow: 0 7px 18px rgba(0,0,0,.09); }
.hto-res b { display: block; color: var(--hto-accent-dark); font-size: .98rem; }
.hto-res span { display: block; margin-top: 4px; font-size: .83rem; color: #667; }

.hto-cite {
  margin: 18px 0 0; padding: 15px 17px; border-radius: 12px;
  background: rgba(0,0,0,.035); font-size: .86rem; line-height: 1.6; color: #445;
}
@media (max-width: 600px) { .hto-hero { padding: 18px; } }
</style>

<div class="hto" markdown="1">

<div class="hto-hero">
  <p>
    Cell hashing lets many samples share one single-cell run, but the usual tools draw their cutoffs from data
    that negative cells dominate — so when sample sizes are imbalanced, hashtags are numerous, or staining is
    weak, cells get lost or mislabelled. <b>HTOreader</b> fits a mixture model per hashtag to put the cutoff
    where it belongs, and then goes one step further: it <b>combines the hashtag calls with genotype-based
    clustering</b>, using the agreement between the two as an explicit quality check and recovering cells that
    either method alone would have discarded.
  </p>
  <div class="hto-badges">
    <a href="https://academic.oup.com/bib/article/25/4/bbae254/7686601">Paper · Briefings in Bioinformatics 2024</a>
    <a href="https://github.com/WilsonImmunologyLab/HTOreader">GitHub · R package</a>
    <a href="https://wilsonimmunologylab.github.io/Librator/Hybrid">Worked example</a>
    <span>Co-first author</span>
    <span>R / Seurat</span>
    <span>GPL-3.0</span>
  </div>
</div>

<div class="hto-stats">
  <div class="hto-stat"><b>88.0%</b><span>of 15,650 cells assigned by the hybrid strategy</span></div>
  <div class="hto-stat"><b>97.9%</b><span>of HTOreader singlets agree with genotype clusters</span></div>
  <div class="hto-stat"><b>2 lines</b><span>of R from a Seurat object to sample labels</span></div>
  <div class="hto-stat"><b>GSE230810</b><span>benchmark data, public</span></div>
</div>

## Why another demultiplexing tool

<p>Hashtag oligos (HTOs) are cheap and easy, which is why most labs pool with them. The hard part is not the
chemistry but the call: deciding, for each hashtag, where background stops and real signal begins.</p>

<ul class="hto-list">
  <li><b>Negative cells dominate the distribution.</b> With many hashtags in a pool, most cells are negative for any given tag. Methods that fit the whole distribution get pulled towards that mass and the cutoff drifts.</li>
  <li><b>Real pools are imbalanced.</b> Donors rarely contribute equal numbers of cells, and a small sample can look like noise beside a large one.</li>
  <li><b>Staining quality varies by cell type.</b> In one dataset in the paper, plasmablasts stained so poorly that standard tools called barely half the cells as singlets.</li>
  <li><b>Genotype clustering fails the other way round.</b> It is robust and needs no extra reagent, but it cannot name its clusters, and when it splits or merges a donor there is nothing to check it against.</li>
</ul>

## How it works

### 1 · Cutoff calling that is not drowned by background

<ul class="hto-list">
  <li>Counts are normalised with <b>CLR</b> (default) or <b>log1p</b>, and each hashtag is handled separately.</li>
  <li>When a pool carries more than four hashtags, low-signal cells are <b>subsampled</b>, so the negative population cannot outweigh the positive one.</li>
  <li>A <b>two-component Gaussian mixture</b> (via <code>flexmix</code>) is fit per hashtag — one component background, one true signal.</li>
  <li>The cutoff follows from the two fitted means and standard deviations; if it falls below the empirical range it drops back to the <b>density minimum</b> between the means. Cutoffs can also be set by hand, per hashtag.</li>
  <li>Each cell is then called <b>singlet, doublet or negative</b> from its profile across hashtags.</li>
</ul>

### 2 · Hybrid assignment with genotype clusters

<div class="hto-figure">
<svg viewBox="0 0 760 250" role="img" aria-label="Hashtag calls and genotype clusters are correlated, scored for convergence, and merged into final sample labels.">
  <defs><style>
    .t{font:600 12.5px -apple-system,BlinkMacSystemFont,"Segoe UI",Helvetica,sans-serif;fill:#2d2a3b}
    .s{font:11px -apple-system,BlinkMacSystemFont,"Segoe UI",Helvetica,sans-serif;fill:#778}
    .k{font:700 12px -apple-system,BlinkMacSystemFont,"Segoe UI",Helvetica,sans-serif;fill:#b8430a}
  </style></defs>

  <rect x="10" y="26" width="210" height="76" rx="12" fill="rgba(232,89,12,.08)" stroke="rgba(232,89,12,.3)"/>
  <text class="t" x="26" y="52">Hashtag counts (HTO)</text>
  <text class="s" x="26" y="72">mixture-model cutoff per tag</text>
  <text class="s" x="26" y="88">&rarr; singlet / doublet / negative</text>

  <rect x="10" y="140" width="210" height="76" rx="12" fill="rgba(22,105,122,.08)" stroke="rgba(22,105,122,.3)"/>
  <text class="t" x="26" y="166">Genetic variants (SNP)</text>
  <text class="s" x="26" y="186">Souporcell, N + 2 clusters</text>
  <text class="s" x="26" y="202">&rarr; unnamed donor clusters</text>

  <path d="M220 64 C 266 64, 266 108, 300 108" fill="none" stroke="rgba(232,89,12,.55)" stroke-width="2"/>
  <path d="M220 178 C 266 178, 266 134, 300 134" fill="none" stroke="rgba(22,105,122,.55)" stroke-width="2"/>

  <rect x="300" y="88" width="170" height="66" rx="12" fill="#fff" stroke="rgba(0,0,0,.14)"/>
  <text class="k" x="316" y="112">Correlate &amp; match</text>
  <text class="s" x="316" y="131">each genotype cluster gets</text>
  <text class="s" x="316" y="146">the name of a hashtag sample</text>

  <path d="M470 121 L 512 121" fill="none" stroke="rgba(0,0,0,.3)" stroke-width="2"/>
  <polygon points="512,116 522,121 512,126" fill="rgba(0,0,0,.3)"/>

  <rect x="522" y="60" width="226" height="58" rx="12" fill="rgba(232,89,12,.10)" stroke="rgba(232,89,12,.3)"/>
  <text class="k" x="538" y="84">Convergence &#8805; 0.7</text>
  <text class="s" x="538" y="103">both labels used; conflicts &rarr; unassigned</text>

  <rect x="522" y="128" width="226" height="58" rx="12" fill="rgba(82,96,110,.12)" stroke="rgba(82,96,110,.40)"/>
  <text class="k" x="538" y="152" fill="#3f4b58">Convergence &lt; 0.7</text>
  <text class="s" x="538" y="171">fall back to hashing, with a warning</text>

  <text class="s" x="10" y="238">Cells with no hashtags &mdash; sorted populations from the same donors &mdash; can still be labelled through the genotype clusters alone.</text>
</svg>
  <div class="hto-caption">
    The two assays fail in different ways, so HTOreader scores how far they agree before trusting either. The
    convergence score is reported rather than hidden: a low value says something in the experiment needs
    attention, instead of quietly passing bad labels downstream.
  </div>
</div>

<div class="hto-cards">
  <div class="hto-card">
    <h4>Names for genotype clusters</h4>
    <p>Souporcell separates donors but cannot say which is which. Correlating its clusters with hashtag singlets attaches the right sample name to each cluster.</p>
  </div>
  <div class="hto-card">
    <h4>Cells neither method could keep</h4>
    <p>Cells that hashing calls negative, or that were never stained at all, can still be assigned by genotype — which is how sorted, un-hashtagged populations join the same pool.</p>
  </div>
  <div class="hto-card">
    <h4>An error signal, not just labels</h4>
    <p>In the paper's nine-donor pool a genotype-clustering error showed up as a convergence of 0.1; after removing doublets it rose to 0.95, making the problem diagnosable instead of invisible.</p>
  </div>
</div>

<div class="hto-callout">
  <b>When not to use the hybrid mode.</b> It depends on donors being genetically distinct, so it does not apply
  to inbred animal models, cell lines, or repeated timepoints from one donor. In those designs run HTOreader's
  cutoff calling on its own — the mixture-model step needs nothing but the hashtags.
</div>

## How it performs

<p>From the eight-donor pool with deliberately imbalanced sample sizes (8pool-CA, 12,884 cells), demultiplexed
with hashtags only:</p>

<div class="hto-table-wrap">
<table class="hto-table">
  <thead><tr><th>Call</th><th>Cells</th><th>Share</th></tr></thead>
  <tbody>
    <tr class="hto-best"><td>Singlets</td><td>10,821</td><td>84.0%</td></tr>
    <tr><td>Doublets</td><td>1,893</td><td>14.7%</td></tr>
    <tr><td>Negatives</td><td>170</td><td>1.3%</td></tr>
  </tbody>
</table>
</div>

<ul class="hto-list">
  <li><b>97.9% of those singlets matched the genotype clusters</b> from Souporcell, which called 11,550 singlets (89.7%) on the same cells.</li>
  <li><b>Other hashing tools returned 77.6–84.0% singlets</b> on this pool, and two of them missed one sample entirely. Precision was above 98% for every method except one.</li>
  <li><b>The hybrid run assigned 13,777 of 15,650 cells (88.0%)</b> once the un-hashtagged, antigen-specific sorted cells from the same donors were pooled in — cells that hashing alone could not have labelled.</li>
  <li><b>On a difficult plasmablast dataset</b>, where MULTI-seq and HTOdemux fell to 49.7% and 62.3% singlets, the comparison shows how much the cutoff choice matters for weakly stained cell types.</li>
  <li><b>On the standard benchmark</b> (Stoeckius 2018, eight donors) every method including HTOreader performed comparably — the differences appear exactly where real experiments get hard.</li>
</ul>

## Get started

### Install

<pre><code>install.packages("flexmix")
install.packages("hash")
if (!require("devtools")) install.packages("devtools")
devtools::install_github("WilsonImmunologyLab/HTOreader")</code></pre>

### Demultiplex a Seurat object

<pre><code>library(HTOreader)

# cutoff calling + singlet / doublet / negative calls, stored in HTOid
pbmc.hashtag &lt;- HTOClassification(pbmc.hashtag, assay = 'HTO', method = 'CLR')

# check each hashtag's cutoff by eye
plots &lt;- PlotHTO(pbmc.hashtag, assay = 'HTO', method = 'CLR')
cowplot::plot_grid(plotlist = plots)

# or set the cutoffs yourself, per hashtag
pbmc.hashtag &lt;- HTOClassification(pbmc.hashtag, assay = 'HTO', method = 'CLR',
                                  specify_cutoff = c(2.5, 2, 2, 2, 2, 2, 2, 2))</code></pre>

### Add genotype information

<pre><code># souporcell labels in one metadata column, HTOreader labels in another
pbmc.hashtag &lt;- HybridDemultiplexing(pbmc.hashtag,
                                     cellhashing_label = 'HTOid',
                                     genotype_label    = 'souporcell',
                                     hto_names         = hto_names,
                                     c_threshold       = 0.7)</code></pre>

<div class="hto-table-wrap">
<table class="hto-table hto-text">
  <thead><tr><th>Function</th><th>What it does</th></tr></thead>
  <tbody>
    <tr><td><code>HTOClassification</code></td><td>Normalise, fit the mixture model, call singlets, doublets and negatives</td></tr>
    <tr><td><code>PlotHTO</code></td><td>Per-hashtag distributions with the chosen cutoff drawn in</td></tr>
    <tr><td><code>HTOcutoff</code></td><td>The cutoff for a single vector of values</td></tr>
    <tr><td><code>HTOIdAssign</code></td><td>Turn cutoffs into per-cell identities</td></tr>
    <tr><td><code>HybridDemultiplexing</code></td><td>Merge hashtag calls with genotype clusters and report convergence</td></tr>
  </tbody>
</table>
</div>

## Worked example

<div class="hto-example">
  <b>Hybrid demultiplexing on real data, start to finish.</b>
  <p>
    A full walk-through on the eight-donor pool from the paper: loading the HTO assay, calling cutoffs, reading
    the diagnostic plots, bringing in Souporcell genotypes, checking convergence, and assigning the
    un-hashtagged sorted cells. The R Markdown source and the data are in the repository, under
    <code>docs/</code> and <code>data/</code>.
  </p>
  <a class="hto-btn" href="https://wilsonimmunologylab.github.io/Librator/Hybrid">Open the example &rarr;</a>
</div>

## Code, data and paper

<div class="hto-res">
  <a href="https://academic.oup.com/bib/article/25/4/bbae254/7686601"><b>Paper</b><span>Briefings in Bioinformatics 25(4), bbae254 (2024) — open access</span></a>
  <a href="https://github.com/WilsonImmunologyLab/HTOreader"><b>Source code</b><span>R package, GPL-3.0, issues and examples</span></a>
  <a href="https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE230810"><b>Benchmark data</b><span>GEO: GSE230810 — the eight- and nine-donor pools</span></a>
  <a href="https://wilsonimmunologylab.github.io/Librator/Hybrid"><b>Worked example</b><span>Hybrid demultiplexing on real-world data</span></a>
</div>

<div class="hto-cite">
  Li L*, Sun J*, Fu Y*, Changrob S, McGrath JJC, Wilson PC. <i>A hybrid demultiplexing strategy that improves
  performance and robustness of cell hashing.</i> <b>Briefings in Bioinformatics</b> 25(4):bbae254 (2024).
  <a href="https://doi.org/10.1093/bib/bbae254">doi:10.1093/bib/bbae254</a> &nbsp;·&nbsp; *equal contribution
</div>

</div>

<script>
  document.querySelectorAll('a[href^="http"]').forEach(function (a) {
    if (a.hostname !== window.location.hostname) {
      a.setAttribute('target', '_blank');
      a.setAttribute('rel', 'noopener noreferrer');
    }
  });
</script>
