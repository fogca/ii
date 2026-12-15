<script lang="ts">
	import { onMount, untrack } from 'svelte';

	/** The About / opening wordmark, typed like text in a centered field in
	    PARADISE Flare: "isobe institute" is typed out, read for a moment,
	    then edited down to its initials — backspace to "isobe i", one step
	    left, backspace "sobe " so the two i's close up into "ii" — and
	    " inc." typed on the end: Isobe Institute → ii → ii inc.
	    Nothing moves smoothly: each key snaps the line and the caret, the
	    rhythm is a person's, and the caret blinks (hard on/off) when the
	    hand rests. Plays once on mount; with reduced motion, or without JS,
	    "ii inc." just shows. */
	let {
		typewriter = false,
		speed = 1,
		onDone
	}: {
		typewriter?: boolean;
		/** Runs the whole sequence this many times faster. */
		speed?: number;
		/** Called a beat after the last key. */
		onDone?: () => void;
	} = $props();

	const FULL = 'ii inc.';
	const FIRST = 'isobe institute';
	const SUFFIX = ' inc.';

	// Timing (ms).
	const START = 1060; // the caret blinks alone first
	const KEY = 75;
	const KEY_SPREAD = 85;
	const HESITATE_CHANCE = 0.15;
	const HESITATE = 110;
	const NEW_WORD = 180;
	const READ = 1700;
	const DELETE = 70;
	const DELETE_SPREAD = 50;
	const BEAT = 380;
	const SEE_II = 900;
	const END_BEAT = 700; // after the last key, before onDone
	const REST_AFTER = 530; // the caret starts blinking this long after a key

	// The mode is fixed at mount (the first render is the no-JS one).
	const start = untrack(() => typewriter);
	let chars = $state<string[]>(start ? [] : [...FULL]);
	let at = $state(start ? 0 : FULL.length); // caret index
	let typing = $state(false); // lit while keys go down

	onMount(() => {
		if (!typewriter) return;
		if (matchMedia('(prefers-reduced-motion: reduce)').matches) {
			chars = [...FULL];
			at = chars.length;
			onDone?.();
			return;
		}
		let dead = false;
		let rest: ReturnType<typeof setTimeout> | undefined;
		const wait = (ms: number) => new Promise((r) => setTimeout(r, ms / speed));
		const key = () => {
			typing = true;
			clearTimeout(rest);
			rest = setTimeout(() => (typing = false), REST_AFTER / speed);
		};
		const type = async (text: string) => {
			for (const ch of text) {
				if (dead) return;
				key();
				chars = [...chars.slice(0, at), ch, ...chars.slice(at)];
				at += 1;
				await wait(KEY + Math.random() * KEY_SPREAD + (Math.random() < HESITATE_CHANCE ? HESITATE : 0));
				if (ch === ' ') await wait(NEW_WORD);
			}
		};
		const back = async (n: number) => {
			for (let i = 0; i < n; i++) {
				if (dead) return;
				key();
				chars = [...chars.slice(0, at - 1), ...chars.slice(at)];
				at -= 1;
				await wait(DELETE + Math.random() * DELETE_SPREAD);
			}
		};
		(async () => {
			await wait(START);
			await type(FIRST);
			await wait(READ);
			await back('nstitute'.length); // "isobe i"
			await wait(BEAT);
			at -= 1; // one step left, before the last "i"
			key();
			await wait(BEAT);
			await back('sobe '.length); // "ii"
			await wait(SEE_II);
			at = chars.length; // End
			key();
			await wait(BEAT);
			await type(SUFFIX);
			await wait(END_BEAT);
			if (!dead) onDone?.();
		})();
		return () => {
			dead = true;
			clearTimeout(rest);
		};
	});
</script>

<span class="TypedMark" lang="en">
	<span class="sr-only">{FULL}</span>
	<span class="line" aria-hidden="true"
		>{#if typewriter}{chars.slice(0, at).join('')}<span class="caret" class:is-typing={typing}></span>{chars
				.slice(at)
				.join('')}{:else}{FULL}{/if}</span
	>
</span>

<style>
	/* The line is as wide as its parent: the font size follows that width
	   (the longest line, "isobe institute", is 15 letters). */
	.TypedMark {
		container-type: inline-size;
		display: block;
		width: 100%;
	}

	.line {
		display: block;
		font-family: 'PARADISE Flare', var(--font-en);
		font-variation-settings: 'wght' 300;
		font-size: 13cqw;
		line-height: 1.2;
		text-align: center;
		white-space: pre;
	}

	/* A real text caret: a thin bar, lit while keys go down, blinking hard
	   on/off when the hand rests. */
	.caret {
		display: inline-block;
		width: 0.04em;
		min-width: 2px;
		height: 0.95em;
		margin-inline: 0.02em;
		vertical-align: -0.12em;
		background: currentColor;
		animation: blink 1.06s steps(1) infinite;
	}

	.caret.is-typing {
		animation: none;
	}

	@keyframes blink {
		50% {
			opacity: 0;
		}
	}
</style>
