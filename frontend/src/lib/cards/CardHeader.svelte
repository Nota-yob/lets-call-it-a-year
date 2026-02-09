<script lang="ts">
	const { story, class: className = '' } = $props();

	// Image cache to prevent reloading
	const imageCache = new Map<string, string>();

	function getCachedImage(url: string | undefined): string | undefined {
		if (!url) return undefined;
		
		if (!imageCache.has(url)) {
			imageCache.set(url, url);
		}
		
		return imageCache.get(url);
	}
</script>

<div class="flex flex-col items-center gap-2 {className}">
	<!-- Fixed height container for emoji/logo to prevent vertical shift -->
	<div class="w-16 h-16 md:w-20 md:h-20 flex items-center justify-center">
		{#if story.source.theme?.logo}
			<img 
				src={getCachedImage(story.source.theme.logo)} 
				alt={story.source.name}
				class="w-full h-full object-contain"
				loading="eager"
			/>
		{:else if story.source.theme?.emoji}
			<div class="text-4xl md:text-5xl">
				{story.source.theme.emoji}
			</div>
		{/if}
	</div>

	<div class="text-xl md:text-2xl font-medium opacity-80 tracking-wide">
		{story.source.name}
	</div>
</div>

<style>
	/* Component styles can be added here if needed */
</style>
