<script lang="ts">
	const { story, class: className = '' } = $props();
</script>

<div class="flex flex-col items-center gap-6 {className}">
	<!-- Fixed height container for emoji/logo to prevent vertical shift -->
	<div class="h-16 md:h-20 flex items-center justify-center">
		{#if story.source.theme?.logo}
			<img 
				src={story.source.theme.logo} 
				alt={story.source.name}
				class="h-full object-contain"
			/>
		{:else if story.source.theme?.emoji}
			<div class="text-4xl md:text-5xl">
				{story.source.theme.emoji}
			</div>
		{/if}
	</div>

	<div class="text-xl md:text-2xl font-medium opacity-80 tracking-wide uppercase">
		{story.source.name}
	</div>
</div>

<style>
	/* Component styles can be added here if needed */
</style>
