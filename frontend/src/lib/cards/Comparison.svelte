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

	@keyframes pop {
		from {
			opacity: 0;
			transform: scale(0.8);
		}
		60% {
			transform: scale(1.05);
		}
		to {
			opacity: 1;
			transform: scale(1);
		}
	}

	.animate-in-1 {
		animation: slideUp 0.6s ease-out 0.1s both;
	}

	.animate-in-2 {
		animation: slideUp 0.6s ease-out 0.2s both;
	}

	.animate-pop-left {
		animation: pop 0.5s ease-out 0.3s both;
	}

	.animate-pop-right {
		animation: pop 0.5s ease-out 0.35s both;
	}

	.animate-in-3 {
		animation: slideUp 0.6s ease-out 0.5s both;
	}
</style>

<div class="flex h-screen w-screen flex-col bg-black text-white">
	<!-- Fixed Header -->
	<div class="flex items-center justify-center p-6 flex-shrink-0">
		<CardHeader {story} />
	</div>

	<!-- Content -->
	<div class="flex-1 flex items-center justify-center p-6">
		<div class="flex w-full max-w-5xl flex-col items-center gap-10 text-center">
			<!-- Before title -->
			{#if story.title?.before}
				<h1 class="text-3xl font-bold opacity-90 md:text-5xl leading-tight animate-in-1">
					{story.title.before}
				</h1>
			{/if}

		<!-- Comparison columns -->
		<div class="grid w-full grid-cols-2 gap-6 md:gap-12">
			<!-- LEFT -->
			<div
				class="flex flex-col items-center gap-6 rounded-2xl p-8 md:p-12 shadow-2xl border-l-4 transition-all duration-300 backdrop-blur-sm animate-pop-left"
				style="background: linear-gradient(135deg, rgba(255,255,255,0.12) 0%, rgba(255,255,255,0.08) 100%); border-color: {story.source.theme?.primaryColor ?? 'white'}; box-shadow: 0 25px 50px -12px rgba(0,0,0,0.5), inset 0 1px 1px 0 rgba(255,255,255,0.1)"
			>
				{#if story.title?.left}
					<div class="text-2xl font-medium opacity-90 md:text-3xl tracking-wide">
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
				class="flex flex-col items-center gap-6 rounded-2xl p-8 md:p-12 shadow-2xl border-r-4 transition-all duration-300 backdrop-blur-sm animate-pop-right"
				style="background: linear-gradient(135deg, rgba(255,255,255,0.12) 0%, rgba(255,255,255,0.08) 100%); border-color: {story.source.theme?.primaryColor ?? 'white'}; box-shadow: 0 25px 50px -12px rgba(0,0,0,0.5), inset 0 1px 1px 0 rgba(255,255,255,0.1)"
			>
				{#if story.title?.right}
					<div class="text-2xl font-medium opacity-90 md:text-3xl tracking-wide">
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
			<h1 class="text-2xl font-semibold opacity-85 md:text-4xl animate-in-3">
				{story.title.after}
			</h1>
		{/if}
		</div>
	</div>
</div>
