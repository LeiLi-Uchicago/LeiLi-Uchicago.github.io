---
layout: page
title: MTL-SGL
subtitle: Multi-task learning sparse group lasso for quantifying influenza A(H1N1) antigenicity
---

<style type="text/css">
/* --- MTL-SGL project page (teal accent) --- */
.mtl {
  --mtl-accent: #16697a;
  --mtl-accent-dark: #0f4c5c;
  --mtl-accent-soft: rgba(22,105,122,.10);
  --mtl-accent-line: rgba(22,105,122,.22);
  --mtl-amber: #b06b00;
  font-size: 0.97rem;
}
.mtl h2 {
  margin: 40px 0 6px; padding-bottom: 6px;
  font-size: 1.45rem; font-weight: 700; color: var(--mtl-accent);
  border-bottom: 2px solid var(--mtl-accent-line);
}
.mtl h3 { margin: 22px 0 6px; font-size: 1.1rem; font-weight: 700; color: #233; }
.mtl p { line-height: 1.6; }

/* hero */
.mtl-hero {
  margin: 4px 0 6px; padding: 22px 24px;
  border: 1px solid var(--mtl-accent-line); border-radius: 14px;
  background: linear-gradient(135deg, rgba(22,105,122,.07), rgba(22,105,122,.02));
}
.mtl-hero p { margin: 0; font-size: 1.04rem; line-height: 1.62; color: #2a3b43; }
.mtl-badges { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 16px; }
.mtl-badges a, .mtl-badges span {
  display: inline-block; padding: 4px 13px; border-radius: 999px;
  font-size: 0.78rem; font-weight: 600; white-space: nowrap;
  text-decoration: none !important;
}
.mtl-badges a { background: var(--mtl-accent); color: #fff !important; }
.mtl-badges a:hover { background: var(--mtl-accent-dark); }
.mtl-badges span { background: var(--mtl-accent-soft); color: var(--mtl-accent-dark); }

/* key-number strip */
.mtl-stats {
  display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 14px; margin: 24px 0 4px;
}
.mtl-stat {
  padding: 14px 16px; border-radius: 12px;
  background: var(--mtl-accent-soft);
  border-left: 3px solid var(--mtl-accent);
}
.mtl-stat b { display: block; font-size: 1.45rem; line-height: 1.1; color: var(--mtl-accent-dark); }
.mtl-stat span { font-size: 0.8rem; color: #566; }

/* model schematic */
.mtl-figure {
  margin: 20px 0 6px; padding: 18px;
  border: 1px solid rgba(0,0,0,.09); border-radius: 14px; background: #fff;
}
.mtl-figure svg { display: block; width: 100%; height: auto; }
.mtl-caption { margin-top: 10px; font-size: 0.83rem; color: #667; line-height: 1.5; }

/* regularizer cards */
.mtl-terms { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 14px; margin: 18px 0 6px; }
.mtl-term {
  padding: 15px 17px; border: 1px solid rgba(0,0,0,.09); border-radius: 12px; background: #fff;
}
.mtl-term h4 { margin: 0 0 6px; font-size: 0.97rem; font-weight: 700; color: var(--mtl-accent-dark); }
.mtl-term code { font-size: 0.86rem; background: var(--mtl-accent-soft); padding: 1px 6px; border-radius: 5px; color: var(--mtl-accent-dark); }
.mtl-term p { margin: 8px 0 0; font-size: 0.88rem; color: #555; line-height: 1.5; }

/* results table */
.mtl-table-wrap { overflow-x: auto; margin: 18px 0 6px; }
table.mtl-table { width: 100%; border-collapse: collapse; font-size: 0.86rem; }
table.mtl-table th, table.mtl-table td { padding: 9px 10px; text-align: right; white-space: nowrap; }
table.mtl-table th:first-child, table.mtl-table td:first-child { text-align: left; }
table.mtl-table thead th {
  border-bottom: 2px solid var(--mtl-accent-line); color: var(--mtl-accent-dark);
  font-weight: 700; font-size: 0.8rem; letter-spacing: .02em;
}
table.mtl-table tbody tr { border-bottom: 1px solid rgba(0,0,0,.06); }
table.mtl-table tbody tr.mtl-best { background: var(--mtl-accent-soft); font-weight: 700; color: var(--mtl-accent-dark); }
table.mtl-table .mtl-tag { font-size: .72rem; font-weight: 600; color: #889; }

/* rmse bars */
.mtl-bars { margin: 18px 0 6px; }
.mtl-bar-row { display: grid; grid-template-columns: 78px 1fr; align-items: center; gap: 12px; margin-bottom: 9px; }
.mtl-bar-row > span { font-size: .82rem; color: #566; }
.mtl-bar-track { position: relative; height: 22px; background: rgba(0,0,0,.05); border-radius: 5px; }
.mtl-bar {
  position: absolute; top: 3px; height: 16px; border-radius: 4px;
  font-size: .72rem; color: #fff; line-height: 16px; text-align: right; padding-right: 6px;
  box-sizing: border-box;
}
.mtl-bar.sgl { background: var(--mtl-accent); }
.mtl-bar.base { background: rgba(0,0,0,.22); color: #333; }

/* validation / takeaway lists */
.mtl-list { margin: 14px 0 6px; padding: 0; list-style: none; }
.mtl-list li {
  padding: 11px 0 11px 18px; border-bottom: 1px solid rgba(0,0,0,.06);
  position: relative; font-size: .93rem; line-height: 1.55;
}
.mtl-list li::before {
  content: ""; position: absolute; left: 0; top: 19px;
  width: 7px; height: 7px; border-radius: 50%; background: var(--mtl-accent);
}
.mtl-list li:last-child { border-bottom: 0; }
.mtl-list b { color: #233; }

.mtl-callout {
  margin: 18px 0 6px; padding: 16px 18px;
  border-left: 3px solid var(--mtl-amber);
  background: rgba(176,107,0,.06); border-radius: 0 10px 10px 0;
  font-size: .93rem; line-height: 1.6; color: #4a3a22;
}
.mtl-callout b { color: #3a2c17; }

/* resources */
.mtl-res { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 14px; margin: 18px 0 6px; }
.mtl-res a {
  display: block; padding: 15px 17px; border-radius: 12px;
  border: 1px solid rgba(0,0,0,.09); background: #fff;
  text-decoration: none !important; transition: transform .15s ease, box-shadow .15s ease;
}
.mtl-res a:hover { transform: translateY(-2px); box-shadow: 0 7px 18px rgba(0,0,0,.09); }
.mtl-res b { display: block; color: var(--mtl-accent-dark); font-size: .98rem; }
.mtl-res span { display: block; margin-top: 4px; font-size: .83rem; color: #667; }

.mtl-cite {
  margin: 18px 0 0; padding: 15px 17px; border-radius: 12px;
  background: rgba(0,0,0,.035); font-size: .86rem; line-height: 1.6; color: #445;
}
@media (max-width: 600px) {
  .mtl-hero { padding: 18px; }
  .mtl-bar-row { grid-template-columns: 62px 1fr; }
}
</style>

<div class="mtl" markdown="1">

<div class="mtl-hero">
  <p>
    Antigenic drift decides which influenza strains end up in each season's vaccine, but the serologic
    assays that measure it are expensive, sparse, and scattered across incompatible studies.
    <b>MTL-SGL</b> turns those fragmented measurements into one model: a multi-task learner with
    structured sparsity that reads antigenicity directly from hemagglutinin sequence — and, unlike
    earlier sequence-based models, treats <b>N-linked glycosylation</b> as a first-class feature
    alongside amino acid substitutions.
  </p>
  <div class="mtl-badges">
    <a href="https://doi.org/10.1186/s12859-020-3527-5">Paper · BMC Bioinformatics 2020</a>
    <a href="https://github.com/InfluenzaSystemsBiology/MTL-SGL">Code &amp; data · GitHub</a>
    <span>First author</span>
    <span>Multi-task learning</span>
    <span>Structured sparsity</span>
    <span>ADMM</span>
    <span>MATLAB</span>
  </div>
</div>

<div class="mtl-stats">
  <div class="mtl-stat"><b>2,030</b><span>HI titers, 153 viruses &times; 97 sera</span></div>
  <div class="mtl-stat"><b>5</b><span>learning tasks from 3 heterogeneous datasets</span></div>
  <div class="mtl-stat"><b>78</b><span>features retained of 167 candidates</span></div>
  <div class="mtl-stat"><b>13,591</b><span>H1 sequences mapped antigenically</span></div>
</div>

## The problem

Influenza A(H1N1) escapes immunity by changing its hemagglutinin (HA). Measuring that escape means
hemagglutination inhibition (HI) assays: slow, costly, and only available for a small subset of
circulating viruses. Predicting antigenicity from sequence is therefore the practical route to
surveillance at scale, and the modelling problem has three uncomfortable properties:

<ul class="mtl-list">
  <li><b>The labels are heterogeneous.</b> Serologic data come from different labs, protocols, hosts (human, swine, avian) and eras. Pooling them into one regression blurs real differences; fitting each slice alone leaves almost no data per slice.</li>
  <li><b>The feature space is wider than the data.</b> Hundreds of variable residues, a few thousand titers, and a biological requirement that the answer be a short, interpretable list of positions.</li>
  <li><b>Glycosylation had been ignored.</b> Gaining or losing an N-glycan can shield an epitope as effectively as a substitution, but earlier sequence-based models encoded only amino acid changes.</li>
</ul>

## The model

MTL-SGL minimises a squared loss over tasks and adds three penalties, each answering one of the
problems above. Written over the weight matrix &Theta; (features &times; tasks):

<div class="mtl-figure">
<svg viewBox="0 0 760 300" role="img" aria-label="Schematic of the MTL-SGL weight matrix with three regularizers: row-wise L2,1 across tasks, group lasso over feature groups, and per-task L1 sparsity.">
  <defs>
    <style>
      .lbl { font: 600 12px -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, sans-serif; fill: #334; }
      .sub { font: 11px -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, sans-serif; fill: #778; }
      .ttl { font: 700 13px -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, sans-serif; fill: #0f4c5c; }
    </style>
  </defs>

  <!-- matrix grid -->
  <g transform="translate(90,54)">
    <rect x="-6" y="-6" width="192" height="206" rx="7" fill="rgba(22,105,122,.05)" stroke="rgba(22,105,122,.25)"/>
    <!-- group shading: glycosylation group = last 3 rows -->
    <rect x="-6" y="146" width="192" height="54" rx="6" fill="rgba(176,107,0,.10)"/>
    <!-- cells -->
    <g>
      <!-- 10 rows x 5 cols -->
      <!-- row 1 -->
      <rect x="0" y="0" width="30" height="14" rx="3" fill="#16697a"/><rect x="36" y="0" width="30" height="14" rx="3" fill="#16697a"/><rect x="72" y="0" width="30" height="14" rx="3" fill="#4b96a2"/><rect x="108" y="0" width="30" height="14" rx="3" fill="#16697a"/><rect x="144" y="0" width="30" height="14" rx="3" fill="#16697a"/>
      <!-- row 2 -->
      <rect x="0" y="19" width="30" height="14" rx="3" fill="#e9edef"/><rect x="36" y="19" width="30" height="14" rx="3" fill="#e9edef"/><rect x="72" y="19" width="30" height="14" rx="3" fill="#e9edef"/><rect x="108" y="19" width="30" height="14" rx="3" fill="#e9edef"/><rect x="144" y="19" width="30" height="14" rx="3" fill="#e9edef"/>
      <!-- row 3 -->
      <rect x="0" y="38" width="30" height="14" rx="3" fill="#9cc2c9"/><rect x="36" y="38" width="30" height="14" rx="3" fill="#e9edef"/><rect x="72" y="38" width="30" height="14" rx="3" fill="#16697a"/><rect x="108" y="38" width="30" height="14" rx="3" fill="#e9edef"/><rect x="144" y="38" width="30" height="14" rx="3" fill="#4b96a2"/>
      <!-- row 4 -->
      <rect x="0" y="57" width="30" height="14" rx="3" fill="#e9edef"/><rect x="36" y="57" width="30" height="14" rx="3" fill="#e9edef"/><rect x="72" y="57" width="30" height="14" rx="3" fill="#e9edef"/><rect x="108" y="57" width="30" height="14" rx="3" fill="#e9edef"/><rect x="144" y="57" width="30" height="14" rx="3" fill="#e9edef"/>
      <!-- row 5 -->
      <rect x="0" y="76" width="30" height="14" rx="3" fill="#16697a"/><rect x="36" y="76" width="30" height="14" rx="3" fill="#4b96a2"/><rect x="72" y="76" width="30" height="14" rx="3" fill="#16697a"/><rect x="108" y="76" width="30" height="14" rx="3" fill="#16697a"/><rect x="144" y="76" width="30" height="14" rx="3" fill="#9cc2c9"/>
      <!-- row 6 -->
      <rect x="0" y="95" width="30" height="14" rx="3" fill="#e9edef"/><rect x="36" y="95" width="30" height="14" rx="3" fill="#e9edef"/><rect x="72" y="95" width="30" height="14" rx="3" fill="#e9edef"/><rect x="108" y="95" width="30" height="14" rx="3" fill="#e9edef"/><rect x="144" y="95" width="30" height="14" rx="3" fill="#e9edef"/>
      <!-- row 7 -->
      <rect x="0" y="114" width="30" height="14" rx="3" fill="#4b96a2"/><rect x="36" y="114" width="30" height="14" rx="3" fill="#16697a"/><rect x="72" y="114" width="30" height="14" rx="3" fill="#e9edef"/><rect x="108" y="114" width="30" height="14" rx="3" fill="#16697a"/><rect x="144" y="114" width="30" height="14" rx="3" fill="#16697a"/>
      <!-- row 8 (glyco group) -->
      <rect x="0" y="152" width="30" height="14" rx="3" fill="#b06b00"/><rect x="36" y="152" width="30" height="14" rx="3" fill="#d79b43"/><rect x="72" y="152" width="30" height="14" rx="3" fill="#b06b00"/><rect x="108" y="152" width="30" height="14" rx="3" fill="#b06b00"/><rect x="144" y="152" width="30" height="14" rx="3" fill="#d79b43"/>
      <!-- row 9 -->
      <rect x="0" y="171" width="30" height="14" rx="3" fill="#e9edef"/><rect x="36" y="171" width="30" height="14" rx="3" fill="#d79b43"/><rect x="72" y="171" width="30" height="14" rx="3" fill="#b06b00"/><rect x="108" y="171" width="30" height="14" rx="3" fill="#e9edef"/><rect x="144" y="171" width="30" height="14" rx="3" fill="#e9edef"/>
    </g>
  </g>

  <!-- axis labels -->
  <text class="sub" x="90" y="24">rows = features &nbsp;|&nbsp; columns = tasks</text>
  <text class="lbl" x="90" y="40">Tasks 1 &rarr; 5 (antigenic drift events, datasets)</text>
  <text class="sub" x="292" y="214">amino acid substitutions (162)</text>
  <text class="sub" x="292" y="232">non-conserved glycosylation sites (5)</text>
  <rect x="276" y="205" width="10" height="10" rx="2" fill="#16697a"/>
  <rect x="276" y="223" width="10" height="10" rx="2" fill="#b06b00"/>

  <!-- annotations -->
  <g>
    <line x1="284" y1="68" x2="330" y2="68" stroke="rgba(22,105,122,.5)" stroke-width="1.5"/>
    <text class="ttl" x="338" y="64">R&#8321; &nbsp;&#8467;<tspan font-size="10">2,1</tspan> across tasks</text>
    <text class="sub" x="338" y="80">a position that matters tends to matter in every task</text>

    <line x1="284" y1="122" x2="330" y2="122" stroke="rgba(22,105,122,.5)" stroke-width="1.5"/>
    <text class="ttl" x="338" y="118">R&#8322; &nbsp;weighted group lasso</text>
    <text class="sub" x="338" y="134">substitutions and glycosylation enter as groups, weighted by &radic;m</text>

    <line x1="284" y1="176" x2="330" y2="176" stroke="rgba(22,105,122,.5)" stroke-width="1.5"/>
    <text class="ttl" x="338" y="172">R&#8323; &nbsp;&#8467;&#8321; per task</text>
    <text class="sub" x="338" y="188">each drift event keeps its own handful of drivers</text>
  </g>
</svg>
  <div class="mtl-caption">
    Schematic of the MTL-SGL weight matrix. Rows are features, columns are tasks; shaded cells are
    non-zero weights. The three penalties act along different directions of the same matrix — rows
    (sharing across tasks), feature groups (substitutions vs. glycosylation), and individual cells
    (per-task sparsity). Redrawn for this page after Fig. 2 of the paper.
  </div>
</div>

<div class="mtl-terms">
  <div class="mtl-term">
    <h4>R&#8321; — share across tasks</h4>
    <code>&lambda;&#8321; &middot; ||&Theta;||<sub>2,1</sub></code>
    <p>An &#8467;<sub>2,1</sub> norm over rows couples the tasks: antigenicity-associated positions are selected jointly, so a task with 78 measurements borrows strength from one with thousands.</p>
  </div>
  <div class="mtl-term">
    <h4>R&#8322; — respect feature groups</h4>
    <code>&lambda;&#8322; &middot; &Sigma;<sub>l</sub> &radic;m<sub>l</sub> ||&Theta;<sub>G<sub>l</sub></sub>||<sub>2</sub></code>
    <p>Mutations and glycosylation sites form two groups of very different size; the &radic;m<sub>l</sub> weighting stops the 162 substitutions from drowning out the 5 glycosylation features.</p>
  </div>
  <div class="mtl-term">
    <h4>R&#8323; — stay interpretable</h4>
    <code>&lambda;&#8323; &middot; ||&Theta;||<sub>1</sub></code>
    <p>Within each task an &#8467;<sub>1</sub> penalty keeps only a few drivers, which is what makes the output readable as a list of candidate positions for the bench.</p>
  </div>
</div>

### How it is fit

<ul class="mtl-list">
  <li><b>Tasks are learned, not assumed.</b> Low-rank matrix completion fills the sparse HI matrix, and spectral clustering recovers antigenic clusters; the boundaries between neighbouring clusters — the drift events — define the tasks. Two further datasets enter as tasks of their own, giving five in total.</li>
  <li><b>Optimisation by ADMM.</b> The objective mixes three non-smooth penalties, two of them overlapping, so it is split with a slack variable and solved by alternating direction method of multipliers (initial &rho; = 1.5) — proximal updates in closed form for each penalty, implemented from scratch in MATLAB with no toolbox dependency.</li>
  <li><b>Hyperparameters by cross-validation.</b> &lambda;&#8321; = 0.1, &lambda;&#8322; = 0.1, &lambda;&#8323; = 5, chosen by 10-fold CV on RMSE.</li>
  <li><b>Features by bootstrap stability, not a single fit.</b> 100 resampled runs (80% of each task); only features selected in at least 80 of them are kept, which cut 167 candidates to 78 — 73 residues and all 5 non-conserved glycosylation sites.</li>
  <li><b>Prediction mixes global and local weights.</b> Antigenic distance between two viruses combines a shared global weight vector with cluster-specific weights (&mu; = 0.4); for viruses whose cluster is unclear or for cross-cluster and cross-host comparison, &mu; = 1 falls back to the global model alone.</li>
</ul>

## Results

Against two single-task baselines (LASSO, sparse group lasso) and two multi-task baselines
(&#8467;<sub>1,2</sub> and &#8467;<sub>1,&infin;</sub> MTL), MTL-SGL gives the lowest 10-fold CV RMSE on
<b>every one of the five tasks</b> and the best accuracy, sensitivity, AUC and AUPR for calling
antigenic variants (a 4-fold HI change, i.e. 2 antigenic units).

<div class="mtl-table-wrap">
<table class="mtl-table">
  <thead>
    <tr>
      <th>Model</th><th>Tasks</th><th>Groups</th>
      <th>T1</th><th>T2</th><th>T3</th><th>T4</th><th>T5</th>
      <th>Acc.</th><th>Sens.</th><th>Spec.</th><th>AUC</th><th>AUPR</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>LASSO</td><td class="mtl-tag">single</td><td class="mtl-tag">no</td><td>0.8601</td><td>0.9221</td><td>1.0101</td><td>0.7578</td><td>0.6166</td><td>85.44%</td><td>79.03%</td><td>93.55%</td><td>0.8623</td><td>0.8648</td></tr>
    <tr><td>Sparse group lasso</td><td class="mtl-tag">single</td><td class="mtl-tag">yes</td><td>0.7931</td><td>0.8399</td><td>0.9157</td><td>0.6406</td><td>0.5328</td><td>85.93%</td><td>82.24%</td><td>90.62%</td><td>0.8647</td><td>0.8699</td></tr>
    <tr><td>&#8467;<sub>1,2</sub> MTL</td><td class="mtl-tag">multi</td><td class="mtl-tag">no</td><td>1.3550</td><td>0.7982</td><td>0.7832</td><td>1.2654</td><td>0.6348</td><td>86.94%</td><td>83.67%</td><td>91.09%</td><td>0.8729</td><td>0.8788</td></tr>
    <tr><td>&#8467;<sub>1,&infin;</sub> MTL</td><td class="mtl-tag">multi</td><td class="mtl-tag">no</td><td>1.1364</td><td>0.7861</td><td>0.7748</td><td>0.9157</td><td>0.5950</td><td>86.88%</td><td>83.98%</td><td>90.54%</td><td>0.8728</td><td>0.8792</td></tr>
    <tr class="mtl-best"><td>MTL-SGL</td><td class="mtl-tag">multi</td><td class="mtl-tag">yes</td><td>0.7598</td><td>0.7106</td><td>0.7140</td><td>0.5631</td><td>0.4863</td><td>87.28%</td><td>85.35%</td><td>89.71%</td><td>0.8772</td><td>0.8851</td></tr>
  </tbody>
</table>
</div>
<div class="mtl-caption">T1–T5: 10-fold cross-validated RMSE in antigenic units for each task. Values from Table 1 of the paper; average RMSE for MTL-SGL is 0.6477.</div>

<h3>Where the two ideas pay off</h3>

<div class="mtl-bars">
  <div class="mtl-bar-row"><span>Task 1</span><div class="mtl-bar-track"><div class="mtl-bar base" style="width:95.4%">1.3550 &nbsp;&#8467;<sub>1,2</sub> MTL</div></div></div>
  <div class="mtl-bar-row"><span></span><div class="mtl-bar-track"><div class="mtl-bar sgl" style="width:53.5%">0.7598 &nbsp;MTL-SGL</div></div></div>
  <div class="mtl-bar-row"><span>Task 3</span><div class="mtl-bar-track"><div class="mtl-bar base" style="width:71.1%">1.0101 &nbsp;LASSO</div></div></div>
  <div class="mtl-bar-row"><span></span><div class="mtl-bar-track"><div class="mtl-bar sgl" style="width:50.3%">0.7140 &nbsp;MTL-SGL</div></div></div>
</div>

<p>The pattern in the table is the interesting part. Plain multi-task learning (&#8467;<sub>1,2</sub>,
&#8467;<sub>1,&infin;</sub>) improves the classification metrics but <i>destabilises the small tasks</i> —
its RMSE on Tasks 1 and 4 is worse than single-task LASSO, because sharing without structure lets the
large tasks dictate the solution. Group structure alone (SGL) fixes the small tasks but cannot borrow
information. Only the combination improves both at once: the regularizers are complementary, not
interchangeable.</p>

## From prediction to wet-lab validation

The selected features were not left as a ranked list. They line up with known biology, and the
glycosylation predictions were taken to the bench:

<ul class="mtl-list">
  <li><b>46 of the 73 selected residues</b> fall in antibody-binding sites and 6 in receptor-binding sites (130, 132, 183, 187, 191, 222); 9 had been independently reported under positive selection.</li>
  <li><b>Three non-conserved N-glycosylation sites were confirmed by mass spectrometry</b> on A/Texas/36/1991 (H1N1) — sites 54 (NCSV), 125 (NHTV) and 160 (NLSK) — making the glycosylation features measured facts rather than predictions from NetNGlyc alone.</li>
  <li><b>Site 125 carried the largest antigenic effect</b>, and sites 54 and 125 were both gained during the RU77 &rarr; SG86 drift, offering a mechanism for that antigenic jump.</li>
  <li>Applied to 13,591 H1 sequences, the model produced a sequence-based antigenic map spanning human, swine and avian hosts — with human seasonal viruses drifting roughly twice as far (8.75 &plusmn; 0.91 units, RU77 to SI06/BR07) as swine H1-&alpha; to H1-&gamma; (4.52 &plusmn; 0.89).</li>
</ul>

<div class="mtl-callout">
  <b>Why this project still shapes how I model biology.</b> The win here did not come from a bigger
  hypothesis class — it came from writing the structure of the data into the penalty: which samples
  may share information, which features belong together, and how short the answer has to be to be
  testable. A model whose coefficients can be handed to a mass spectrometer is worth more than a few
  points of accuracy.
</div>

## What this project demonstrates

<ul class="mtl-list">
  <li><b>Multi-task learning on heterogeneous, unbalanced data</b> — five tasks whose sample sizes differ by two orders of magnitude (78 to 4,950 measurements in the released <code>Data.mat</code>), trained jointly without letting the largest dominate.</li>
  <li><b>Structured sparsity for interpretable feature selection</b> — overlapping &#8467;<sub>2,1</sub>, group-lasso and &#8467;<sub>1</sub> penalties composed deliberately, each tied to a stated property of the problem.</li>
  <li><b>Optimisation implemented, not imported</b> — ADMM derived for the composite objective, with closed-form proximal steps; dependency-free MATLAB released with the paper.</li>
  <li><b>Honest evaluation</b> — 10-fold cross-validation for both tuning and reporting, regression and classification metrics side by side, and bootstrap resampling to separate stable features from fitting noise.</li>
  <li><b>Unsupervised structure feeding supervised learning</b> — matrix completion and spectral clustering define the task decomposition that the regression then exploits.</li>
  <li><b>Model-driven experiments</b> — predictions tested by mass spectrometry, closing the loop from algorithm to biology.</li>
</ul>

<p>A companion model for A(H3N2),
<a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6298058/">GG-MTSL</a> (<i>Bioinformatics</i>, 2019),
extends the same idea with a graph-guided penalty, and the glycosylation work was first presented as a
<a href="{{ '/presentations/' | relative_url }}">poster at the 2016 Society for Glycobiology meeting</a>.</p>

## Code, data and paper

<div class="mtl-res">
  <a href="https://doi.org/10.1186/s12859-020-3527-5"><b>Paper</b><span>BMC Bioinformatics 21, 182 (2020) — open access, CC BY 4.0</span></a>
  <a href="https://github.com/InfluenzaSystemsBiology/MTL-SGL"><b>Source code</b><span>MATLAB: MTL_SGL.m, training script, bootstrap analysis</span></a>
  <a href="https://github.com/InfluenzaSystemsBiology/MTL-SGL/tree/master/TrainingData"><b>Training data</b><span>HI titers, HA1 sequences and glycosylation sites for all five tasks</span></a>
  <a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7216668/"><b>PubMed Central</b><span>PMC7216668 · PMID 32393178</span></a>
</div>

<div class="mtl-cite">
  Li L, Chang D, Han L, Zhang X, Zaia J, Wan X-F. <i>Multi-task learning sparse group lasso: a method
  for quantifying antigenicity of influenza A(H1N1) virus using mutations and variations in
  glycosylation of Hemagglutinin.</i> <b>BMC Bioinformatics</b> 21, 182 (2020).
  <a href="https://doi.org/10.1186/s12859-020-3527-5">doi:10.1186/s12859-020-3527-5</a>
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
