<script lang="ts">
	import CardHeader from './CardHeader.svelte';
	const { story } = $props();
</script>

<div class="flex h-screen w-screen flex-col bg-black text-white">
	<!-- Fixed Header -->
	<div class="flex items-center justify-center p-6 flex-shrink-0">
		<CardHeader {story} />
	</div>

	<!-- Content -->
	<div class="flex-1 flex items-center justify-center p-6">
		<div class="flex w-full max-w-2xl flex-col items-center gap-10 text-center">
			<!-- Story title before -->
			{#if story.title.before}
				<h1 class="text-3xl font-bold opacity-90 md:text-5xl leading-tight">{story.title.before}</h1>
			{/if}

			<!-- Top N items list -->
			<div class="w-full">
				{#each story.data.items as item, index}
					<div class="flex items-center border-b border-white/20 py-4 last:border-b-0 gap-4">
						<!-- Rank Badge -->
						<span 
							class="inline-flex items-center justify-center w-8 h-8 rounded-full font-bold text-sm flex-shrink-0"
							style="background: {story.source.theme?.primaryColor ?? 'white'}; color: black"
						>
							{index + 1}
						</span>

					<!-- Label -->
					<span class="text-2xl md:text-3xl font-semibold flex-1 text-left">{item.label}</span>

					<!-- Value -->
					<div
						class="text-right text-4xl md:text-6xl font-extrabold tracking-tight flex-shrink-0"
						style="color: {story.source.theme?.primaryColor ?? 'white'}"
					>
							{item.value}
							{#if item.unit}
								<span class="mt-4 text-lg md:text-2xl font-medium opacity-70 ml-2">{item.unit}</span>
							{/if}
						</div>
					</div>
				{/each}
			</div>

			<!-- Story title after -->
			{#if story.title.after}
				<h1 class="text-2xl font-semibold opacity-85 md:text-4xl">{story.title.after}</h1>
			{/if}
		</div>
	</div>
</div>
