<script lang="ts">
	interface Props {
		title: string;
		subtitle?: string;
		backgroundImage?: string;
		height?: 'small' | 'medium' | 'large';
		overlay?: boolean;
	}

	let {
		title,
		subtitle = '',
		backgroundImage = '',
		height = 'medium',
		overlay = true
	}: Props = $props();

	const heightClasses = {
		small: 'min-h-[300px]',
		medium: 'min-h-[400px] md:min-h-[500px]',
		large: 'min-h-[500px] md:min-h-[600px]'
	};
</script>

<section
	class="relative {heightClasses[height]} flex items-center justify-center bg-velolove-primary"
	style={backgroundImage ? `background-image: url(${backgroundImage}); background-size: cover; background-position: center;` : ''}
>
	{#if overlay && backgroundImage}
		<div class="absolute inset-0 bg-velolove-primary/70"></div>
	{/if}
	<div class="relative z-10 text-center text-white px-4 max-w-4xl mx-auto">
		<h1 class="font-heading font-bold text-4xl md:text-5xl lg:text-6xl mb-4">
			{title}
		</h1>
		{#if subtitle}
			<p class="text-lg md:text-xl lg:text-2xl text-white/90">
				{subtitle}
			</p>
		{/if}
	</div>
</section>
