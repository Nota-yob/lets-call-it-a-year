<script lang="ts">
	import CardHeader from './CardHeader.svelte';
	const { story } = $props();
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

	.animate-in-1 {
		animation: slideUp 0.6s ease-out 0.1s both;
	}

	.animate-in-2 {
		animation: slideUp 0.6s ease-out 0.2s both;
	}

	.animate-in-3 {
		animation: slideUp 0.6s ease-out 0.3s both;
	}

	.animate-in-4 {
		animation: slideUp 0.6s ease-out 0.4s both;
	}

	.animate-in-5 {
		animation: slideUp 0.6s ease-out 0.5s both;
	}

	.animate-in-6 {
		animation: slideUp 0.6s ease-out 0.6s both;
	}
</style>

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
				<h1 class="text-3xl font-bold opacity-90 md:text-5xl leading-tight animate-in-1">{story.title.before}</h1>
			{/if}

			<!-- Top N items list -->
			<div class="w-full animate-in-2">
			{#each story.data.items as item, index}
				<div class="flex items-center border-b border-white/20 py-4 last:border-b-0 gap-4 animate-in-{Math.min(index + 2, 6)}">
						<!-- Rank Badge -->
						<span 
							class="inline-flex items-center justify-center w-8 h-8 rounded-full font-bold text-sm flex-shrink-0"
							style="background: {story.source.theme?.primaryColor ?? 'white'}; color: white"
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
				<h1 class="text-2xl font-semibold opacity-85 md:text-4xl animate-in-6">{story.title.after}</h1>
			{/if}
		</div>
	</div>
</div>
