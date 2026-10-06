---
layout: page
permalink: /publications/
title: publications
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<style>
	.publications .bibliography .row {
		display: flex;
		align-items: flex-start;
		gap: 1rem;
	}

	.publications .bibliography .row > .col-sm-2.abbr {
		box-sizing: border-box !important;
		display: flex !important;
		flex: 0 0 96px !important;
		align-items: center !important;
		justify-content: center !important;
		max-width: 96px !important;
		height: 120px !important;
		min-height: 120px !important;
		padding: 6px !important;
		border: 2px solid rgba(17, 24, 39, 0.4) !important;
		border-radius: 6px !important;
		background: #fff !important;
		box-shadow: 0 3px 8px rgba(17, 24, 39, 0.12) !important;
	}

	.publications .bibliography .row > .col-sm-8 {
		flex: 1 1 0 !important;
		max-width: none !important;
		min-width: 0;
		padding: 0 !important;
	}

	.publications .bibliography .row img.preview {
		box-sizing: border-box;
		display: block !important;
		width: 80px !important;
		max-width: 80px !important;
		height: 104px !important;
		margin: 0 !important;
		padding: 0 !important;
		border: 0 !important;
		border-radius: 0 !important;
		background: transparent !important;
		object-fit: contain !important;
		box-shadow: none !important;
	}

	@media (max-width: 575.98px) {
		.publications .bibliography .row {
			gap: 0.75rem;
		}

		.publications .bibliography .row > .col-sm-2.abbr {
			flex-basis: 88px !important;
			max-width: 88px !important;
			height: 112px !important;
			min-height: 112px !important;
			padding: 6px !important;
		}

		.publications .bibliography .row img.preview {
			width: 72px !important;
			max-width: 72px !important;
			height: 96px !important;
		}
	}
</style>

<div class="publications">

{% bibliography %}

</div>
