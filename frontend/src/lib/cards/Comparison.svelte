<script lang="ts">
	import CardHeader from './CardHeader.svelte';
	const { story } = $props();
</script>

<div class="flex h-screen w-screen flex-col bg-black p-6 text-white">
	<!-- Fixed Header -->
	<div class="flex items-center justify-center flex-shrink-0">
		<CardHeader {story} />
	</div>

	<!-- Content -->
	<div class="flex-1 flex items-center justify-center">
		<div class="flex w-full max-w-5xl flex-col items-center gap-10 text-center">
			<!-- Before title -->
			{#if story.title?.before}
				<h1 class="text-3xl font-semibold opacity-80 md:text-4xl">
					{story.title.before}
				</h1>
			{/if}

		<!-- Comparison columns -->
		<div class="grid w-full grid-cols-2 gap-6 md:gap-12">
			<!-- LEFT -->
			<div
				class="flex flex-col items-center gap-6 rounded-2xl p-8 md:p-12 shadow-2xl border-l-4 transition-all duration-300 backdrop-blur-sm"
				style="background: linear-gradient(135deg, rgba(255,255,255,0.12) 0%, rgba(255,255,255,0.08) 100%); border-color: {story.source.theme?.primaryColor ?? 'white'}; box-shadow: 0 25px 50px -12px rgba(0,0,0,0.5), inset 0 1px 1px 0 rgba(255,255,255,0.1)"
			>
				{#if story.title?.left}
					<div class="text-xl font-medium opacity-75 md:text-2xl uppercase tracking-wide">
						{story.title.left}
					</div>
				{/if}

				{#if story.data.left.item}
					<div
						class="text-6xl font-extrabold tracking-tight md:text-8xl drop-shadow-lg"
						style="color: {story.source.theme?.primaryColor ?? 'white'}"
					>
						{story.data.left.item.value}
					</div>
				{/if}

				{#if story.data.left.amount}
					<div
						class="flex items-baseline justify-center gap-2 text-4xl font-bold tracking-tight md:text-6xl"
						style="color: {story.source.theme?.primaryColor ?? 'white'}"
					>
						{#if story.data.left.amount.type === 'duration'}
							<span class="text-lg font-medium opacity-70 md:text-xl"> for </span>
						{/if}

						<span>{story.data.left.amount.value}</span>

						{#if story.data.left.amount.unit}
							<span class="text-lg font-medium opacity-70 md:text-xl">
								{story.data.left.amount.unit}
							</span>
						{/if}
					</div>
				{/if}
			</div>

			<!-- RIGHT -->
			<div
				class="flex flex-col items-center gap-6 rounded-2xl p-8 md:p-12 shadow-2xl border-r-4 transition-all duration-300 backdrop-blur-sm"
				style="background: linear-gradient(135deg, rgba(255,255,255,0.12) 0%, rgba(255,255,255,0.08) 100%); border-color: {story.source.theme?.primaryColor ?? 'white'}; box-shadow: 0 25px 50px -12px rgba(0,0,0,0.5), inset 0 1px 1px 0 rgba(255,255,255,0.1)"
			>
				{#if story.title?.right}
					<div class="text-xl font-medium opacity-75 md:text-2xl uppercase tracking-wide">
						{story.title.right}
					</div>
				{/if}

				{#if story.data.right.item}
					<div
						class="text-6xl font-extrabold tracking-tight md:text-8xl drop-shadow-lg"
						style="color: {story.source.theme?.primaryColor ?? 'white'}"
					>
						{story.data.right.item.value}
					</div>
				{/if}

				{#if story.data.right.amount}
					<div
						class="flex items-baseline justify-center gap-2 text-4xl font-bold tracking-tight md:text-6xl"
						style="color: {story.source.theme?.primaryColor ?? 'white'}"
					>
						{#if story.data.right.amount.type === 'duration'}
							<span class="text-lg font-medium opacity-70 md:text-xl"> for </span>
						{/if}

						<span>{story.data.right.amount.value}</span>

						{#if story.data.right.amount.unit}
							<span class="text-lg font-medium opacity-70 md:text-xl">
								{story.data.right.amount.unit}
							</span>
						{/if}
					</div>
				{/if}
			</div>
		</div>

		<!-- After title -->
		{#if story.title.after}
			<h1 class="text-3xl font-semibold opacity-80 md:text-4xl">
				{story.title.after}
			</h1>
		{/if}
		</div>
	</div>
</div>
