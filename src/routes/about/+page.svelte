<script lang="ts">
	import { ABOUT } from '$lib/content/about';
	import { reveal } from '$lib/actions/reveal';

	const NAME = 'Isobe Institute, Inc.';
	const FIT_PROBE = 100; // px: the size the name is measured at

	/** Sets the name as large as the page's width allows, on one line. */
	function fit(node: HTMLElement) {
		const parent = node.parentElement as HTMLElement;
		const run = () => {
			node.style.fontSize = `${FIT_PROBE}px`;
			const w = node.getBoundingClientRect().width;
			if (w > 0) node.style.fontSize = `${((FIT_PROBE * parent.clientWidth) / w).toFixed(2)}px`;
		};
		run();
		document.fonts.ready.then(run);
		const ro = new ResizeObserver(run);
		ro.observe(parent);
		return { destroy: () => ro.disconnect() };
	}
</script>

<article class="About">
	<div class="text" lang="en">
		<!-- Both languages are in the page; html[data-lang] picks one. The
		     numbered section titles stay English. -->
		{#each ABOUT as section (section.title)}
			<section class="reveal" use:reveal>
				<h2 class="title" lang="en">{section.title}</h2>
				{#each ['en', 'ja'] as const as l (l)}
					<p class="copy x-{l}" lang={l}>
						{#if section.heading}<b class="heading">{section.heading[l]}</b><br />{/if}
						{#if section.body}{#each section.body[l].split('\n') as line, j (j)}{#if j}<br
									/>{/if}{line}{/each}{#if section.items}<br />{/if}{/if}
						{#each section.items ?? [] as item, i (item.name)}<b class="name"
								>{i + 1}. {l === 'en' ? item.name : item.nameJa}</b
							> {item.body[l]}{' '}{/each}
					</p>
				{/each}
			</section>
		{/each}
	</div>

	<h1 class="giant" aria-label={NAME}><span class="giant-text" lang="en" use:fit>{NAME}</span></h1>
</article>

<style>
	/* A quiet white page: small running text in columns, and the full name
	   set as large as the width allows at the foot. */
	.About {
		display: flex;
		flex-direction: column;
		min-height: 100vh;
		min-height: 100dvh;
		padding: 120px var(--gutter) 24px;
		background: #fff;
		color: #000;
	}

	.text {
		flex: 1;
		padding-bottom: 96px;
	}

	/* Each section fades up as it comes into view (JS only). */
	:global(html.js) .reveal {
		opacity: 0;
		transform: translateY(16px);
		transition:
			opacity 1.2s var(--ease-out),
			transform 1.2s var(--ease-out);
	}

	:global(html.js) .reveal:global(.is-in) {
		opacity: 1;
		transform: none;
	}

	@media (prefers-reduced-motion: reduce) {
		:global(html.js) .reveal {
			opacity: 1;
			transform: none;
		}
	}

	.title,
	.copy {
		font-size: 12px;
		line-height: 1.45;
	}

	.title {
		margin-bottom: 1.45em;
		font-weight: var(--fw-regular);
	}

	.heading,
	.name {
		font-weight: var(--fw-medium);
	}

	:global(html[data-lang='ja']) .x-en,
	:global(html:not([data-lang='ja'])) .x-ja {
		display: none;
	}

	section + section {
		margin-top: 2.9em;
	}

	/* PC: running text in three columns. */
	@media (min-width: 1024px) {
		.text {
			columns: 3;
			column-gap: 40px;
		}

		section {
			break-inside: avoid-column;
		}

		.title,
		.copy {
			font-size: 13px;
		}
	}

	/* The name, one line, edge to edge inside the gutters. */
	.giant {
		margin: 0;
		overflow: clip;
		line-height: 0.95;
		white-space: nowrap;
	}

	.giant-text {
		display: inline-block;
		font-family: 'PARADISE Flare', var(--font-en);
		font-variation-settings: 'wght' 300;
		font-size: 8vw; /* until the fit runs */
		line-height: 0.95;
		letter-spacing: 0;
	}
</style>
