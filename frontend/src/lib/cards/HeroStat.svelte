<script lang="ts">
	import { Tween } from 'svelte/motion';
	import { cubicOut } from 'svelte/easing';
	import { fade, fly } from 'svelte/transition';
	import CardHeader from './CardHeader.svelte';

	const { story } = $props();

	const tween = new Tween(0, {
		duration: 1200,
		easing: cubicOut
	});

	let animatedValue = $state(0);

	// react to story changes
	$effect(() => {
		tween.set(story.data.amount.value);
	});

	// react to tween animation frames
	$effect(() => {
		animatedValue = tween.current;
	});
</script>

<div class="flex h-screen w-screen flex-col bg-black text-white">
	<!-- Fixed Header -->
	<div class="flex items-center justify-center p-6 flex-shrink-0">
		<CardHeader {story} />
	</div>

	<!-- Content -->
	<div class="flex-1 flex items-center justify-center p-6">
		<div in:fade={{ duration: 400 }} class="flex items-center justify-center w-full max-w-2xl">
			<div
				in:fly={{ y: 40, duration: 500, easing: cubicOut }}
				class="flex flex-col items-center text-center w-full"
			>
				{#if story.title.before}
					<h1 class="mb-12 text-3xl md:text-5xl font-bold opacity-90 leading-tight">
						{story.title.before}
					</h1>
				{/if}

			<!-- Main Stat Container -->
			<div class="relative mb-16 w-full flex flex-col items-center">
				<div
					class="text-7xl md:text-9xl font-extrabold tracking-tighter drop-shadow-2xl"
					style="color: {story.source.theme?.primaryColor ?? 'white'}"
				>
					{animatedValue.toFixed(0)}
				</div>

				{#if story.data.amount.unit}
					<div class="mt-4 text-lg md:text-2xl font-medium opacity-70">
						{story.data.amount.unit}
					</div>
				{/if}

				<!-- Decorative line under item -->
				<div 
					class="mt-6 h-1 w-24 md:w-32 rounded-full"
					style="background: {story.source.theme?.primaryColor ?? 'white'}; opacity: 0.4"
				></div>
			</div>

			{#if story.title.after}
				<h1 class="text-2xl md:text-4xl font-semibold opacity-85">
					{story.title.after}
				</h1>
			{/if}
			</div>
		</div>
	</div>
</div>
