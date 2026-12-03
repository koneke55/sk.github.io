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
		margin-inline: 0;
	}

	.publications .bibliography .row > .col-sm-2.abbr {
		box-sizing: border-box !important;
		display: flex !important;
		flex-direction: column;
		flex: 0 0 96px !important;
		align-items: center !important;
		justify-content: flex-start !important;
		max-width: 96px !important;
		height: 120px !important;
		min-height: 120px !important;
		padding: 6px !important;
		border: 2px solid rgba(17, 24, 39, 0.4) !important;
		border-radius: 6px !important;
		background: #fff !important;
		box-shadow: 0 3px 8px rgba(17, 24, 39, 0.12) !important;
		overflow: hidden;
	}

	.publications .bibliography .row > .col-sm-2.abbr > abbr {
		box-sizing: border-box;
		flex: 0 0 auto;
		width: 100%;
		margin: 0 0 4px !important;
		overflow: hidden;
		text-align: center;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	.publications .bibliography .row > .col-sm-2.abbr > figure {
		box-sizing: border-box;
		display: flex !important;
		flex: 1 1 0;
		align-items: center;
		justify-content: center;
		width: 100%;
		min-width: 0;
		min-height: 0;
		margin: 0 !important;
		overflow: hidden;
	}

	.publications .bibliography .row > .col-sm-2.abbr > figure > picture {
		display: flex;
		width: 100%;
		height: 100%;
		align-items: center;
		justify-content: center;
	}

	.publications .bibliography .row > .col-sm-8 {
		flex: 1 1 0 !important;
		max-width: none !important;
		min-width: 0;
		padding: 0 !important;
		text-align: left;
	}

	.publications .bibliography .row img.preview {
		box-sizing: border-box;
		display: block !important;
		width: 100% !important;
		max-width: 100% !important;
		height: 100% !important;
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
	}
</style>

<div class="publications">

{% bibliography %}

</div>
