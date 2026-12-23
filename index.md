---
layout: page
title:  Lei Li - Lead Bioinformatics Research Scientist
subtitle: St. Jude Children's Research Hospital
cover-img:
  - "./img/cover.png"
---

<style type="text/css">
.intro-header .page-heading h1 {
  margin-top: 0;
  font-size: 3.125rem;
}


.container, .container-lg, .container-md, .container-sm, .container-xl  {
    max-width: 1460px;
}

/* --- Projects layout --- */
.project-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-top: 24px;
}
.project {
  display: flex;
  align-items: center;
  gap: 28px;
  padding: 16px 24px;
  border: 1px solid #e7e7e7;
  border-radius: 12px;
  background: #fff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
  transition: box-shadow 0.15s ease, transform 0.15s ease;
}
.project:hover {
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.10);
  transform: translateY(-2px);
}
.project > p {   /* kramdown wraps the logo img in a <p> */
  margin: 0;
  flex: 0 0 auto;   /* don't let the logo column shrink */
}
.project-logo {
  flex: 0 0 auto;
  width: 96px;
  height: 96px;        /* square icon tile */
  object-fit: contain;
}
.project-body {
  flex: 1 1 auto;
}
.project-body h3 {
  margin: 0 0 6px;
  font-size: 1.4rem;
}
.project-body p {
  margin: 0;
  color: #444;
}
@media (max-width: 600px) {
  .project {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
  }
}

/* --- CV rows (experience & education) --- */
.cv-list {
  display: flex;
  flex-direction: column;
  margin-top: 20px;
}
.cv-item {
  display: flex;
  align-items: center;
  gap: 22px;
  padding: 16px 0;
  border-bottom: 1px solid #eee;
}
.cv-item:last-child {
  border-bottom: 0;
}
.cv-logo {
  flex: 0 0 auto;
  width: 76px;
  height: 76px;
  object-fit: contain;
}
.cv-body {
  flex: 1 1 auto;
}
.cv-meta {
  font-size: 0.85rem;
  color: #888;
  margin-bottom: 2px;
}
.cv-title {
  font-weight: 700;
  font-size: 1.1rem;
  line-height: 1.35;
}
.cv-sub {
  color: #444;
  margin-top: 2px;
}
.cv-sub em {
  color: #666;
}
@media (max-width: 600px) {
  .cv-item { gap: 16px; }
  .cv-logo { width: 60px; height: 60px; }
}
</style>

<!--
## Activities


<p>
 <a class="twitter-timeline"
 href="https://twitter.com/leilioxford"
 data-widget-id="340639437736255489"
 data-chrome="nofooter noborders transparent" data-tweet-limit="3">I am tweeting (@leilioxford)</a>
 <script>
						!function(d, s, id) {
							var js, fjs = d.getElementsByTagName(s)[0], p = /^http:/
									.test(d.location) ? 'http' : 'https';
							if (!d.getElementById(id)) {
								js = d.createElement(s);
								js.id = id;
								js.src = p
										+ "://platform.twitter.com/widgets.js";
								fjs.parentNode.insertBefore(js, fjs);
							}
						}(document, "script", "twitter-wjs");
 </script>
</p>

-->

## ACTIVITIES


<style>
.activity-item {
  margin-bottom: 18px;
}

.activity-title-row {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 2px;
}

.activity-badge {
  display: inline-block;
  font-size: 0.68rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: #6f7f90;
  background: #f2f5f8;
  border-radius: 4px;
  padding: 2px 6px;
  flex: 0 0 auto;
}

.activity-title {
  font-size: 1.2rem;
  font-weight: 600;
  line-height: 1.35;
}

.activity-title a {
  text-decoration: none;
}

.activity-meta {
  margin-left: 48px;
  font-size: 0.78rem;
  color: #888;
}

.activity-meta a {
  margin-left: 10px;
  font-size: 0.78rem;
  text-decoration: none;
}
</style>

{% assign thoughts = site.categories.thoughts %}

{% for post in thoughts limit:3 %}
<div class="activity-item">

  <div class="activity-title-row">
    <span class="activity-badge">Post</span>

    <div class="activity-title">
      <a href="{{ post.url | relative_url }}">
        {{ post.title }}
      </a>
    </div>
  </div>

  <div class="activity-meta">
    {{ post.date | date: "%B %-d, %Y" }}
    <a href="{{ post.url | relative_url }}">Read more →</a>
  </div>

</div>
{% endfor %}


## PROFESSIONAL EXPERIENCE

<div class="cv-list">
<div class="cv-item">
<img class="cv-logo" src="../../img/StJude.jpeg" alt="St. Jude Children's Research Hospital logo">
<div class="cv-body">
<div class="cv-meta">2022 – Present</div>
<div class="cv-title">Senior Bioinformatics Research Scientist &rarr; Lead Bioinformatics Research Scientist</div>
<div class="cv-sub">St. Jude Children's Research Hospital</div>
</div>
</div>
<div class="cv-item">
<img class="cv-logo" src="../../img/cornell.png" alt="Weill Cornell Medicine logo">
<div class="cv-body">
<div class="cv-meta">2021 – 2022</div>
<div class="cv-title">Senior Bioinformatics Analyst &rarr; Assistant Professor of Bioinformatics Research in Pediatrics</div>
<div class="cv-sub">Weill Cornell Medicine</div>
</div>
</div>
<div class="cv-item">
<img class="cv-logo" src="../../img/uchicago.png" alt="University of Chicago logo">
<div class="cv-body">
<div class="cv-meta">2019 – 2021</div>
<div class="cv-title">Postdoctoral Scholar</div>
<div class="cv-sub">University of Chicago</div>
</div>
</div>
<div class="cv-item">
<img class="cv-logo" src="../../img/msu.png" alt="Mississippi State University logo">
<div class="cv-body">
<div class="cv-meta">2015 – 2018</div>
<div class="cv-title">Postdoctoral Scholar</div>
<div class="cv-sub">Mississippi State University</div>
</div>
</div>
<div class="cv-item">
<img class="cv-logo" src="../../img/miami.png" alt="Miami University logo">
<div class="cv-body">
<div class="cv-meta">2013 – 2014</div>
<div class="cv-title">Visiting Scholar</div>
<div class="cv-sub">Miami University</div>
</div>
</div>
</div>

## RESEARCH INTERESTS
- **Single-cell Multi-Omics** approaches, including demultiplexing, clustering, multimodal integration, and immune-repertoire profiling.
- **Spatial omics** approaches for studying tissue organization, cellular interactions, and disease-associated microenvironments.
- **Cancer biology**, with emphasis on understanding pediatric cancer origins and progression using single-cell, spatial, and multi-omics approaches.
- **Evolutionary genetics**, viral adaptation, and B-cell antibody responses, with applications to vaccination, antigen design, and respiratory viral infections.


## EDUCATION

<div class="cv-list">
<div class="cv-item">
<img class="cv-logo" src="../../img/xmu.png" alt="Xiamen University logo">
<div class="cv-body">
<div class="cv-title">Xiamen University</div>
<div class="cv-meta">Xiamen, China · 2011 – 2015</div>
<div class="cv-sub"><strong>Ph.D.</strong> <em>System Engineering / Bioinformatics</em></div>
</div>
</div>
<div class="cv-item">
<img class="cv-logo" src="../../img/xjtu.png" alt="Xi’an Jiaotong University logo">
<div class="cv-body">
<div class="cv-title">Xi’an Jiaotong University</div>
<div class="cv-meta">Xi’an, China · 2009 – 2011</div>
<div class="cv-sub"><strong>M.S.</strong> <em>Control Engineering / Natural Language Processing</em></div>
</div>
</div>
<div class="cv-item">
<img class="cv-logo" src="../../img/xjtu.png" alt="Xi’an Jiaotong University logo">
<div class="cv-body">
<div class="cv-title">Xi’an Jiaotong University</div>
<div class="cv-meta">Xi’an, China · 2005 – 2009</div>
<div class="cv-sub"><strong>B.S.</strong> <em>Automation</em></div>
</div>
</div>
</div>

## CONTACT

```
Advanced Research Center - St. Jude Children's Research Hospital
262 Danny Thomas Place
Memphis, TN, 38105
USA

Email: lei.li[at]stjude.org or leilioxford[at]gmail.com
```

## PROJECTS

<div class="project-list" markdown="1">

<div class="project" markdown="1">
<img class="project-logo" src="../../img/project/PROS_icon_transparent.png" alt="PROS logo">
<div class="project-body" markdown="1">
### [PROS](https://github.com/LeiLi-Uchicago/PROS)
A Python package for selecting diversity-preserving subsets from large datasets through partitioned oversampling and global refinement.
</div>
</div>

<div class="project" markdown="1">
<img class="project-logo" src="../../img/project/RVEAtlas_icon.png" alt="RVEAtlas logo">
<div class="project-body" markdown="1">
### [RVEAtlas](https://leili-uchicago.github.io/RVEAtlas/)
A comprehensive platform that tracks amino acid variation and clade evolution across respiratory viruses.
</div>
</div>

<div class="project" markdown="1">
<img class="project-logo" src="../../img/project/RSVrecon_icon.png" alt="RSVrecon logo">
<div class="project-body" markdown="1">
### [RSVrecon](https://github.com/stjudecab/RSVreconPy)
An efficient workflow to screen clinically relevant genomic variations of RSV from NGS data.
</div>
</div>
<!--
<div class="project" markdown="1">
<img class="project-logo" src="../../img/Spatial_icon.png" alt="Spatial omics logo">
<div class="project-body" markdown="1">
### Spatial Omics Interpretation
Improving data interpretation for high-resolution spatial omics using computational approaches.
</div>
</div>
-->
<div class="project" markdown="1">
<img class="project-logo" src="../../img/project/HTOreader_icon.png" alt="HTOreader logo">
<div class="project-body" markdown="1">
### [HTOreader](https://github.com/WilsonImmunologyLab/HTOreader)
A hybrid single-cell demultiplexing strategy that increases both cell recovery rate and calling accuracy.
</div>
</div>

<div class="project" markdown="1">
<img class="project-logo" src="../../img/project/VGenes_icon.png" alt="VGenes logo">
<div class="project-body" markdown="1">
### [VGenes](https://wilsonimmunologylab.github.io/VGenes/)
An integrated graphical tool for efficient, comprehensive, and multimodal analyses of massive B-cell repertoire sequences.
</div>
</div>

<div class="project" markdown="1">
<img class="project-logo" src="../../img/project/Librator_icon.png" alt="Librator logo">
<div class="project-body" markdown="1">
### [Librator](https://wilsonimmunologylab.github.io/Librator/)
A platform for optimized sequence editing, design, and expression of influenza virus proteins.
</div>
</div>

<div class="project" markdown="1">
<img class="project-logo" src="../../img/project/LinQ-View_icon.png" alt="LinQ-View logo">
<div class="project-body" markdown="1">
### [LinQ-View](https://wilsonimmunologylab.github.io/LinQView/)
A joint single-cell analysis strategy that integrates transcriptome and surface-protein markers for cell heterogeneity identification.
</div>
</div>

<div class="project" markdown="1">
<img class="project-logo" src="../../img/project/MTL-SGL_icon_transparent.png" alt="MTL-SGL logo">
<div class="project-body" markdown="1">
### [MTL-SGL](/mtl-sgl/)
A multi-task sparse group lasso model that quantifies influenza A(H1N1) antigenicity from hemagglutinin mutations and glycosylation changes.
</div>
</div>

<div class="project" markdown="1">
<img class="project-logo" src="../../img/project/Cookie_icon.png" alt="Cookie logo">
<div class="project-body" markdown="1">
### [Cookie](https://wilsonimmunologylab.github.io/Cookie/)
Selecting representative samples from a single-cell atlas using k-medoids clustering.
</div>
</div>

</div>

<script>
  // Open all external links in a new tab
  document.querySelectorAll('a[href^="http"]').forEach(function (a) {
    if (a.hostname !== window.location.hostname) {
      a.setAttribute('target', '_blank');
      a.setAttribute('rel', 'noopener noreferrer');
    }
  });
</script>

[![Hits](https://hits.sh/leili-uchicago.github.io.svg?style=for-the-badge&label=VISITORS)](https://hits.sh/leili-uchicago.github.io/)
