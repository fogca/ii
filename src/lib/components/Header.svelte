<script lang="ts">
	import { onMount } from 'svelte';
	import { page } from '$app/state';
	import Wordmark from './Wordmark.svelte';
	import CrowdMark from './CrowdMark.svelte';
	import { ui } from '$lib/state/ui.svelte';
	import { NAV_LINKS } from '$lib/js/site';

	const isCurrent = (href: string) => page.url.pathname === href || page.url.pathname.startsWith(`${href}/`);

	// PC: the wordmark alone on the left; Works, Type, Studio, Contact on the right.
	const byLabel = (label: string) => NAV_LINKS.find((l) => l.label === label)!;
	const LEFT_LINKS: typeof NAV_LINKS = [];
	const RIGHT_LINKS = [byLabel('Works'), byLabel('Type'), byLabel('Studio'), byLabel('Contact')];

	// Tucks away while scrolling down, returns on the first scroll up — so
	// the fixed mark never sits on top of text scrolling beneath it. SP: the
	// menu button + mark; PC: only the center mark (the button sits over the
	// left panel, which never scrolls).
	const DIRECTION_THRESHOLD = 8;
	const TOP_ZONE = 76; // ≈ header height: above this the controls always show

	let hidden = $state(false);
	let atTop = $state(true);


	onMount(() => {
		let lastY = window.scrollY;

		const onScroll = () => {
			const y = window.scrollY;
			atTop = y <= TOP_ZONE;
			if (ui.menuOpen) {
				hidden = false;
				lastY = y;
				return;
			}
			const dy = y - lastY;
			if (Math.abs(dy) < DIRECTION_THRESHOLD) return;
			hidden = dy > 0 && !atTop;
			lastY = y;
		};

		onScroll();
		window.addEventListener('scroll', onScroll, { passive: true });
		return () => window.removeEventListener('scroll', onScroll);
	});

	const toggleMenu = () => {
		ui.menuOpen = !ui.menuOpen;
	};
</script>

<!-- lang="en": the page is Japanese, whose :lang(ja) rule (base.css) would set
     the labels' face and 1.8 line-height. -->
<header
	class="Header"
	lang="en"
	class:is-entered={ui.entered}
	class:is-hidden={hidden && !ui.menuOpen}
	class:is-menu-open={ui.menuOpen}
>
	<button
		class="menu-btn"
		type="button"
		aria-expanded={ui.menuOpen}
		aria-controls="site-menu"
		aria-label={ui.menuOpen ? 'Close menu' : 'Open menu'}
		onclick={toggleMenu}
	>
		<span class="lines" aria-hidden="true">
			<span class="line line--top"></span>
			<span class="line line--bottom"></span>
		</span>
	</button>

	<!-- PC: the links themselves, no menu button, always shown — the wordmark
	     alone at the left, Works and the rest at the right. -->
	{#each [{ side: 'left', links: LEFT_LINKS }, { side: 'right', links: RIGHT_LINKS }] as group (group.side)}
		<nav class="links links--{group.side}" aria-label={group.side === 'left' ? 'Works' : 'Site'}>
			{#if group.side === 'left'}
				<a class="wordmark" href="/" aria-label="ii inc."><Wordmark /></a>
			{/if}
			{#each group.links as link (link.label)}
				{#if link.external}
					<a href={link.href} target="_blank" rel="noopener">{link.label}</a>
				{:else}
					<a href={link.href} aria-current={isCurrent(link.href) ? 'page' : undefined}>{link.label}</a>
				{/if}
			{/each}
		</nav>
	{/each}

	<a
		class="mark"
		href="/"
		aria-label="ii inc."
		aria-current={page.url.pathname === '/' ? 'page' : undefined}
	>
		<CrowdMark />
	</a>
</header>

<style>
	/* SP geometry (Figma 113:516): lines 40 × 1.5px, 8px apart, the top
	   stroke's ink at y=23.5 (Figma's group box y=25 is the stroke's lower
	   edge). The mark is the "ii inc." wordmark (text, --mark-fs),
	   centered on the menu lines' middle. */
	.Header {
		--btn-w: 40px;
		--btn-gap: 8px; /* distance between the two line centers */
		--btn-x: 20px;
		--btn-y: 23.5px;
		--mark-fs: 24px;
		--mark-y: 16px;
		--angle: 15deg; /* Figma II_Menu close icon: 57.96 × 15.53 from a 60px line */
		/* Where the X crosses, as an offset of the top line (SP: midway —
		   no SP menu frame exists; PC: Figma 109:406 crosses at y≈20.25). */
		--x-shift: calc(var(--btn-gap) / 2);

		display: contents;
	}

	/* No background on either breakpoint — the controls sit straight on the
	   page (SP tucks them away on scroll-down instead). */
	.menu-btn,
	.mark,
	.links {
		position: fixed;
		transition:
			opacity 0.8s var(--ease-out),
			transform 0.6s var(--ease-out);
	}

	/* Until the page enters (the opening plays over it) the controls are
	   invisible AND unreachable — no invisible click/Tab targets under the
	   overlay. JS only: without it they simply show. */
	:global(html.js) .Header:not(.is-entered) :is(.menu-btn, .mark, .links) {
		opacity: 0;
		visibility: hidden;
	}

	.is-hidden .menu-btn,
	.is-hidden .mark {
		transform: translateY(-100%);
	}

	.is-hidden .mark {
		transform: translate(-50%, calc(-100% - var(--mark-y)));
	}

	.is-hidden .menu-btn {
		transform: translateY(calc(-100% - var(--btn-y)));
	}

	/* Hit area is 44px+; the drawn lines keep their Figma position. */
	.menu-btn {
		top: calc(var(--btn-y) - 18px + env(safe-area-inset-top, 0px));
		left: calc(var(--btn-x) - 12px);
		z-index: calc(var(--z-menu) + 2);
		padding: 18px 12px;
		color: var(--color-text);
	}

	.lines {
		position: relative;
		display: block;
		width: var(--btn-w);
		height: calc(var(--btn-gap) + 1.5px);
	}

	.line {
		position: absolute;
		left: 0;
		width: 100%;
		height: 1.5px;
		background: currentColor;
		transition: transform 0.6s var(--ease-silk);
	}

	.line--top {
		top: 0;
	}

	.line--bottom {
		bottom: 0;
	}

	/* Open: the lines cross at ±15° (Figma II_Menu). */
	.is-menu-open .line--top {
		transform: translateY(var(--x-shift)) rotate(calc(-1 * var(--angle)));
	}

	.is-menu-open .line--bottom {
		transform: translateY(calc(var(--x-shift) - var(--btn-gap))) rotate(var(--angle));
	}

	/* SP: the menu button instead (and the wordmark only). */
	.links {
		display: none;
	}

	.mark {
		top: calc(var(--mark-y) + env(safe-area-inset-top, 0px));
		left: 50%;
		z-index: calc(var(--z-menu) + 2);
		font-size: var(--mark-fs);
		line-height: 1;
		transform: translateX(-50%);
		/* Black over photographs too, as drawn in Figma (a difference blend
		   was tried — it keeps the mark visible on dark images but tints it
		   in the photo's complementary color, e.g. cyan over red). */
		color: var(--color-text);
	}

	/* The top page and About mix white pages with films: SP controls in
	   difference, white over the dark and black over the white. */
	:global(html:is(.is-top, .is-about)) .Header:not(.is-menu-open) :is(.menu-btn, .mark) {
		color: #fff;
		mix-blend-mode: difference;
	}

	/* PC geometry (Figma 79:154): lines 60 × 1.5px, 11px apart, top stroke's
	   ink at y=18.5. The wordmark leads the links at the left. */
	@media (min-width: 1024px) {
		.Header {
			--btn-w: 60px;
			--btn-gap: 11px;
			--btn-y: 18.5px;
			--links-y: 18px;
			--links-gap: 40px;
			--x-shift: 1px;
		}

		/* Under the sheet: out of the tab order too (flipped once the
		   sliding sheet has covered it). */
		.is-menu-open .mark {
			visibility: hidden;
			transition: visibility 0s linear 0.5s;
		}

		/* PC: no centered mark — the wordmark at the left names the site. */
		.mark {
			display: none;
		}

		/* PC: the links straight in the header (the wordmark left;
		   Works · Type · Studio · Contact right), staying put as the page scrolls;
		   the button and its sheet are SP only. */
		.menu-btn {
			display: none;
		}

		.links {
			display: flex;
			gap: var(--links-gap);
			top: calc(var(--links-y) + env(safe-area-inset-top, 0px));
			z-index: var(--z-header);
			font-size: 18px;
			font-weight: var(--fw-regular);
			line-height: 1;
			color: var(--color-text);
		}

		/* The wordmark's foot sits on the links' baseline. */
		.links--left {
			left: 20px;
			align-items: baseline;
		}

		/* The wordmark keeps its own size (--mark-fs), larger than the links. */
		.wordmark {
			font-size: var(--mark-fs);
		}


		.links--right {
			right: var(--gutter);
		}

		.links a {
			transition: opacity 0.3s ease;
		}

		.links a:hover {
			opacity: 0.5;
		}

		/* The page you're on: a 5px dot to the left of its link. */
		.links a[aria-current='page'] {
			position: relative;
		}

		.links a[aria-current='page']::before {
			content: '';
			position: absolute;
			top: 52.5%;
			right: calc(100% + 4px);
			width: 4px;
			height: 4px;
			border-radius: 50%;
			background: currentColor;
			transform: translateY(-50%);
		}

		/* The PC header stays over the page as it scrolls: white in
		   difference blend, so it reads on light and dark alike. (Last in
		   the block, so it wins over the colors set above.) */
		.mark,
		.links {
			color: #fff;
			mix-blend-mode: difference;
		}
	}
</style>
