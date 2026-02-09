<script lang="ts">
	import { fade, scale } from 'svelte/transition';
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

<div class="flex h-screen w-screen items-center justify-center bg-black text-white p-6">
	<div class="flex flex-col items-center text-center max-w-2xl">
		{#if story.source.theme?.emoji}
			<div class="mb-8 text-4xl md:text-5xl animate-bounce animate-in-1">
				{story.source.theme.emoji}
			</div>
		{/if}

		<div class="mb-10 text-xl md:text-2xl font-medium opacity-80 tracking-wide uppercase animate-in-2">
			{story.source.name}
		</div>

		{#if story.title.before}
			<h1 class="mb-12 text-3xl md:text-5xl font-bold opacity-90 leading-tight animate-in-3">
				{story.title.before}
			</h1>
		{/if}

		<!-- Main Item Container -->
		<div class="relative mb-16 w-full flex flex-col items-center animate-in-4">
			<div
				class="text-7xl md:text-9xl font-extrabold tracking-tighter drop-shadow-2xl"
				style="color: {story.source.theme?.primaryColor ?? 'white'}"
			>
				{story.data.item.value}
			</div>
			
			<!-- Decorative line under item -->
			<div 
				class="mt-6 h-1 w-24 md:w-32 rounded-full"
				style="background: {story.source.theme?.primaryColor ?? 'white'}; opacity: 0.4"
			></div>
		</div>

		<!-- Amount Section -->
		<div
			class="mb-16 flex flex-col items-center gap-3 px-6 py-8 rounded-xl backdrop-blur-sm animate-in-5"
			style="background: linear-gradient(135deg, rgba(255,255,255,0.08) 0%, rgba(255,255,255,0.04) 100%); border: 1px solid rgba(255,255,255,0.1)"
		>
			<div class="flex items-baseline justify-center gap-2 flex-wrap">
				{#if story.data.amount.type === 'duration'}
					<span class="text-sm md:text-lg font-medium opacity-70"> for </span>
				{/if}

				<span
					class="text-5xl md:text-7xl font-extrabold tracking-tight"
					style="color: {story.source.theme?.primaryColor ?? 'white'}"
				>
					{story.data.amount.value}
				</span>

				{#if story.data.amount.unit}
					<span class="text-sm md:text-lg font-medium opacity-70">
						{story.data.amount.unit}
					</span>
				{/if}
			</div>
		</div>

		{#if story.title.after}
			<h1 class="text-2xl md:text-4xl font-semibold opacity-85 animate-in-6">
				{story.title.after}
			</h1>
		{/if}
	</div>
</div>
