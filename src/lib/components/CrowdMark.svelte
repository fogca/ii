<script lang="ts">
	import { onMount } from 'svelte';
	import { ui } from '$lib/state/ui.svelte';

	/** The SP header's mark: "ii inc." in PARADISE Flare Light. The first
	    time in a tab session (and only on SP) it starts as "isobe institute
	    inc." set edge to edge (20px padding); every letter but the i's
	    folds away, the i's multiply into a crowd of eight at 72px — hopping
	    and swaying out of step, a ripple, then still — and sort themselves
	    into "ii inc." while the eighth walks off; the mark then eases down
	    to its 24px. Every other time (PC, reduced motion, a reload) it is
	    simply the text. */
	const START = 'isobe institute inc.';
	const PAD = 20; // side padding of the full-width start
	const START_DROP = '30px'; // the wide name sits under the menu lines
	const FINAL = ['i', 'i', ' ', 'i', 'n', 'c', '.']; // the 8th i walks off
	const COUNT = 8;
	const BIG = '72px';
	const SEEN_KEY = 'ii-crowd';
	const SP_QUERY = '(max-width: 1023.98px)';

	// Timing (ms).
	const HOLD = 1900; // the full name, read once
	const FOLD_STEP = 55; // each non-i letter folds away in turn
	const FOLD = 550;
	const GROW = 750; // the i's grow to the crowd size (matches the CSS)
	const MILL = 3200; // the crowd mills about
	const RIPPLE_STEP = 110;
	const RIPPLE_REST = 700;
	const CALM = 500;
	const SWAP_POP = 180; // pop, then the letter changes
	const SWAP_REST = 160;
	const LEAVE = 950;
	const SETTLE = 900; // the shrink to the header size (matches the CSS)

	let root = $state<HTMLSpanElement>();
	let big = $state(false);
	let started = false;

	const rnd = (a: number, b: number) => a + Math.random() * (b - a);
	const wait = (ms: number) => new Promise((r) => setTimeout(r, ms));

	/** Gives an i its own hop: random period, phase, height and lean. */
	const enliven = (el: HTMLElement) => {
		el.className = 'p';
		el.style.setProperty('--d', `${rnd(0.8, 1.5).toFixed(2)}s`);
		el.style.setProperty('--o', `${(-rnd(0, 1.5)).toFixed(2)}s`);
		el.style.setProperty('--h', `${(-rnd(0.08, 0.22)).toFixed(2)}em`);
		el.style.setProperty('--r0', `${rnd(-9, 0).toFixed(1)}deg`);
		el.style.setProperty('--r1', `${rnd(0, 10).toFixed(1)}deg`);
	};

	const makeLetter = (ch: string) => {
		const el = document.createElement('span');
		el.className = ch === ' ' ? 'L space' : 'L';
		el.textContent = ch;
		return el;
	};

	/** Sets the whole name edge to edge, minus the side padding. */
	function fitStart(el: HTMLSpanElement, mark: HTMLElement) {
		mark.style.transition = 'none';
		mark.style.marginTop = START_DROP;
		mark.style.fontSize = '100px';
		const w = el.getBoundingClientRect().width;
		const avail = document.documentElement.clientWidth - PAD * 2;
		mark.style.fontSize = `${((100 * avail) / w).toFixed(2)}px`;
	}

	async function play(el: HTMLSpanElement) {
		const mark = el.parentElement as HTMLElement;
		const letters = [...START].map(makeLetter);
		el.replaceChildren(...letters);
		fitStart(el, mark);
		await wait(HOLD);

		// Everything but the i's folds away.
		const others = letters.filter((l) => l.textContent !== 'i');
		const ons = letters.filter((l) => l.textContent === 'i');
		others.forEach((l) => (l.style.width = `${l.offsetWidth}px`));
		void el.offsetWidth;
		for (const l of others) {
			l.style.transition = `width ${FOLD}ms var(--ease-silk), opacity ${FOLD * 0.7}ms ease, transform ${FOLD}ms var(--ease-silk)`;
			l.style.width = '0px';
			l.style.opacity = '0';
			l.style.transform = 'scale(0.3)';
			await wait(FOLD_STEP);
		}
		await wait(FOLD);

		// The i's wake up, grow, and the crowd fills out to eight.
		const people = [...ons];
		while (people.length < COUNT) {
			const n = document.createElement('span');
			n.textContent = 'i';
			people.push(n);
		}
		el.replaceChildren(...people);
		people.forEach(enliven);
		people.slice(ons.length).forEach((p) => (p.style.animation = 'pop 0.55s cubic-bezier(0.34, 1.56, 0.64, 1), wacha var(--d) ease-in-out var(--o) infinite'));
		mark.style.transition = '';
		mark.style.fontSize = '';
		mark.style.marginTop = '';
		big = true;
		await wait(GROW);
		await wait(MILL);
		for (const p of people) {
			p.style.animation = 'pop 0.55s cubic-bezier(0.34, 1.56, 0.64, 1)';
			await wait(RIPPLE_STEP);
		}
		await wait(RIPPLE_REST);
		el.classList.add('is-calm');
		people.forEach((p) => (p.style.animation = ''));
		await wait(CALM);
		for (let k = 2; k < FINAL.length; k++) {
			const p = people[k];
			p.classList.add('pop');
			await wait(SWAP_POP);
			p.textContent = FINAL[k] === ' ' ? ' ' : FINAL[k];
			p.classList.toggle('space', FINAL[k] === ' ');
			await wait(SWAP_REST);
		}
		people[COUNT - 1].classList.add('leave');
		await wait(LEAVE);
		// Back to plain text, and down to the header size.
		el.replaceChildren(document.createTextNode('ii inc.'));
		el.classList.remove('is-calm');
		big = false;
		await wait(SETTLE);
	}

	// Waits for the page to enter (the opening plays over the top page first).
	$effect(() => {
		if (!ui.entered || started || !root) return;
		started = true;
		try {
			if (sessionStorage.getItem(SEEN_KEY)) return;
			sessionStorage.setItem(SEEN_KEY, '1');
		} catch {
			return;
		}
		if (!matchMedia(SP_QUERY).matches || matchMedia('(prefers-reduced-motion: reduce)').matches) return;
		play(root).catch((e) => console.error('crowd', e));
	});

	onMount(() => () => (started = true));
</script>

<span class="CrowdMark" class:is-big={big} lang="en" aria-label="ii inc." role="img"><span class="text" bind:this={root}>ii inc.</span></span>

<style>
	.CrowdMark {
		display: inline-block;
		font-family: 'PARADISE Flare', var(--font-en);
		font-variation-settings: 'wght' 300;
		line-height: 1;
		white-space: nowrap;
		/* The shrink back to the header size once the crowd has sorted itself. */
		transition:
			font-size 0.9s var(--ease-silk),
			margin-top 0.9s var(--ease-silk);
	}

	.CrowdMark.is-big {
		font-size: 72px;
		transition:
			font-size 0.75s var(--ease-silk),
			margin-top 0.75s var(--ease-silk);
	}

	.text {
		display: inline-flex;
		align-items: flex-end;
		height: 1em;
	}

	/* One little person per letter, feet on the baseline. */
	.text :global(.p) {
		display: inline-block;
		transform-origin: 50% 88%;
		will-change: transform;
		animation: wacha var(--d, 1.1s) ease-in-out var(--o, 0s) infinite;
	}

	@keyframes wacha {
		0% {
			transform: translateY(0) rotate(var(--r0, -4deg)) scale(1, 1);
		}
		18% {
			transform: translateY(0) rotate(var(--r0, -4deg)) scale(1.1, 0.86);
		}
		40% {
			transform: translateY(var(--h, -0.16em)) rotate(var(--r1, 6deg)) scale(0.92, 1.1);
		}
		62% {
			transform: translateY(0) rotate(var(--r1, 6deg)) scale(1.12, 0.84);
		}
		80% {
			transform: translateY(-0.03em) rotate(var(--r0, -4deg)) scale(1, 1.03);
		}
		100% {
			transform: translateY(0) rotate(var(--r0, -4deg)) scale(1, 1);
		}
	}

	.text:global(.is-calm) :global(.p) {
		animation: none;
	}

	.text :global(.p.pop) {
		animation: pop 0.55s cubic-bezier(0.34, 1.56, 0.64, 1);
	}

	@keyframes pop {
		0% {
			transform: scale(1, 1);
		}
		30% {
			transform: scale(1.25, 0.7);
		}
		65% {
			transform: translateY(-0.2em) scale(0.9, 1.15);
		}
		100% {
			transform: scale(1, 1);
		}
	}

	.text :global(.p.leave) {
		animation: leave 0.9s cubic-bezier(0.5, 0, 0.9, 0.4) forwards;
	}

	@keyframes leave {
		0% {
			transform: translateY(0);
			opacity: 1;
		}
		25% {
			transform: translateY(-0.3em) rotate(10deg);
		}
		100% {
			transform: translate(3em, 0.6em) rotate(50deg);
			opacity: 0;
		}
	}

	.text :global(.L) {
		display: inline-block;
	}

	.text :global(.p.space),
	.text :global(.L.space) {
		width: 0.22em;
	}
</style>
