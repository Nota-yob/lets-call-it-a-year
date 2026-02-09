<script lang="ts">
	import CardHeader from './CardHeader.svelte';

	const { story } = $props<{
		story: any;
	}>();

	function toMinutes(time: string) {
		const [h, m] = time.split(':').map(Number);
		return h * 60 + m;
	}

	function getSegments(start: number, end: number) {
		if (end >= start) {
			return [{ left: start, width: end - start }];
		}
		return [
			{ left: start, width: 1440 - start },
			{ left: 0, width: end }
		];
	}

	function percent(min: number) {
		return (min / 1440) * 100;
	}

	const startStr = $derived(story.data.start.value);
	const endStr = $derived(story.data.end.value);

	const start = $derived(toMinutes(startStr));
	const end = $derived(toMinutes(endStr));

	const segments = $derived(getSegments(start, end));
</script>

<style>
	@keyframes slideUp {
		from {
			opacity: 0;
			transform: translateY(30px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	@keyframes scaleReveal {
		from {
			transform: scaleX(0);
			opacity: 0;
		}
		to {
			transform: scaleX(1);
			opacity: 1;
		}
	}

	.animate-in-1 {
		animation: slideUp 0.6s ease-out 0.1s both;
	}

	.animate-in-2 {
		animation: slideUp 0.6s ease-out 0.2s both;
	}

	.animate-in-3 {
		animation: slideUp 0.6s ease-out 0.3s both;
	}

	.animate-segment {
		animation: scaleReveal 0.8s ease-out 0.4s both;
		transform-origin: left;
	}
</style>

<div class="flex h-screen w-screen flex-col bg-black text-white">
	<!-- Fixed Header -->
	<div class="flex items-center justify-center p-6 flex-shrink-0">
		<CardHeader {story} />
	</div>

	<!-- Content -->
	<div class="flex-1 flex items-center justify-center p-6">
		<div class="flex w-full max-w-3xl flex-col items-center text-center gap-10">
			<!-- Title before -->
			{#if story.title?.before}
				<h1 class="text-3xl font-bold opacity-90 md:text-5xl leading-tight mb-10 animate-in-1">
					{story.title.before}
				</h1>
			{/if}

		<!-- Timeline section (compact spacing) -->
		<div class="w-full animate-in-2">
			<!-- Timeline wrapper -->
			<div class="relative mb-3 w-full">
			<!-- Timeline bar -->
			<div class="relative h-10 w-full overflow-hidden rounded-full bg-white/20">
				{#each segments as seg}
					<div
						class="absolute h-full rounded-full animate-segment"
						style="
              left: {percent(seg.left)}%;
              width: {percent(seg.width)}%;
              background-color: {story.source.theme?.primaryColor ?? 'white'};
            "
					></div>
				{/each}
			</div>

			<!-- Start label -->
			<div
				class="text-m absolute top-[-2.5rem] -translate-x-1/2 font-medium"
				style="left: {percent(start)}%;"
			>
				{startStr}
			</div>

			<!-- Start marker -->
			<div
				class="absolute top-[-1rem] h-3 w-1 rounded-full bg-white"
				style="left: {percent(start)}%; transform: translateX(-50%);"
			></div>

			<!-- End label -->
			<div
				class="text-m absolute top-[-2.5rem] -translate-x-1/2 font-medium"
				style="left: {percent(end)}%;"
			>
				{endStr}
			</div>

			<!-- End marker -->
			<div
				class="absolute top-[-1rem] h-3 w-1 rounded-full bg-white"
				style="left: {percent(end)}%; transform: translateX(-50%);"
			></div>
		</div>

		<!-- Hour ticks -->
		<div class="text-s flex w-full justify-between opacity-50 -mt-2">
			<span>00</span>
			<span>06</span>
			<span>12</span>
			<span>18</span>
			<span>24</span>
		</div>
		</div>

		<!-- Title after -->
		{#if story.title?.after}
			<h1 class="text-2xl font-semibold opacity-85 md:text-4xl mt-10 animate-in-3">
				{story.title.after}
			</h1>
		{/if}
		</div>
	</div>
</div>
