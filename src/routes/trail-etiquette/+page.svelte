<script lang="ts">
	import { base } from '$app/paths';
	import Hero from '$lib/components/Hero.svelte';

	const rules = [
		{
			title: 'Yield Appropriately',
			description: 'Bicyclists yield to all other trail users. Downhill riders yield to uphill riders. Always yield to horses.',
			icon: 'yield'
		},
		{
			title: 'Stay on the Trail',
			description: 'Ride only on designated trails. Cutting switchbacks and creating new trails damages the environment and erodes trails.',
			icon: 'path'
		},
		{
			title: 'Control Your Speed',
			description: 'Ride at a safe speed for conditions. Be prepared to stop safely within the distance you can see.',
			icon: 'speed'
		},
		{
			title: 'Pass Safely',
			description: 'Slow down and communicate when passing. Let others know you\'re approaching with a friendly greeting.',
			icon: 'pass'
		},
		{
			title: 'Leave No Trace',
			description: 'Pack out what you pack in. Leave the trail better than you found it. Report any issues or hazards.',
			icon: 'leaf'
		},
		{
			title: 'Respect Wildlife',
			description: 'Observe wildlife from a distance. Don\'t feed animals or disturb their habitats.',
			icon: 'wildlife'
		}
	];

	const bestPractices = [
		'Always wear a properly fitted helmet',
		'Check your bike before every ride',
		'Carry water and emergency supplies',
		'Tell someone where you\'re riding and when you expect to return',
		'Don\'t ride muddy trails - this causes lasting damage',
		'Know and follow local regulations',
		'Keep your dog on a leash if pets are allowed',
		'Be friendly and courteous to all trail users'
	];
</script>

<svelte:head>
	<title>Trail Etiquette - VeloLove Youth Cycling</title>
	<meta name="description" content="Learn essential trail etiquette for mountain biking. VeloLove teaches riders to be respectful trail users and environmental stewards." />
</svelte:head>

<Hero
	title="Trail Etiquette"
	subtitle="Ride responsibly, respect others, protect our trails"
	height="small"
/>

<!-- Intro -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-6">
			Why Etiquette Matters
		</h2>
		<p class="text-lg text-gray-700 leading-relaxed">
			As mountain bikers, we share trails with hikers, runners, equestrians, and other users.
			Following proper trail etiquette ensures everyone has a positive experience and helps
			preserve access to the trails we love. At VeloLove, we teach our riders to be respectful
			trail ambassadors.
		</p>
	</div>
</section>

<!-- Rules -->
<section class="py-16 md:py-20 bg-velolove-light">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-12 text-center">
			Trail Rules
		</h2>
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
			{#each rules as rule}
				<div class="bg-white rounded-lg shadow-md p-6">
					<div class="w-12 h-12 bg-velolove-secondary/20 rounded-full flex items-center justify-center mb-4">
						{#if rule.icon === 'yield'}
							<svg class="w-6 h-6 text-velolove-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z" />
							</svg>
						{:else if rule.icon === 'path'}
							<svg class="w-6 h-6 text-velolove-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7" />
							</svg>
						{:else if rule.icon === 'speed'}
							<svg class="w-6 h-6 text-velolove-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
							</svg>
						{:else if rule.icon === 'pass'}
							<svg class="w-6 h-6 text-velolove-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5.882V19.24a1.76 1.76 0 01-3.417.592l-2.147-6.15M18 13a3 3 0 100-6M5.436 13.683A4.001 4.001 0 017 6h1.832c4.1 0 7.625-1.234 9.168-3v14c-1.543-1.766-5.067-3-9.168-3H7a3.988 3.988 0 01-1.564-.317z" />
							</svg>
						{:else if rule.icon === 'leaf'}
							<svg class="w-6 h-6 text-velolove-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z" />
							</svg>
						{:else}
							<svg class="w-6 h-6 text-velolove-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
							</svg>
						{/if}
					</div>
					<h3 class="font-heading font-bold text-lg text-velolove-dark mb-2">{rule.title}</h3>
					<p class="text-gray-600">{rule.description}</p>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- Yield Triangle -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-8 text-center">
			The Yield Triangle
		</h2>
		<div class="bg-velolove-light rounded-lg p-8">
			<div class="flex flex-col items-center">
				<div class="relative w-64 h-56 mb-6">
					<!-- Triangle visualization -->
					<div class="absolute top-0 left-1/2 transform -translate-x-1/2 text-center">
						<div class="w-16 h-16 bg-velolove-secondary rounded-full flex items-center justify-center mx-auto mb-2">
							<svg class="w-8 h-8 text-white" fill="currentColor" viewBox="0 0 24 24">
								<path d="M12 2c-4 0-8 3.5-8 10 0 3 1 6 2 8l1.5 2h9l1.5-2c1-2 2-5 2-8 0-6.5-4-10-8-10zm0 5c.55 0 1 .45 1 1s-.45 1-1 1-1-.45-1-1 .45-1 1-1z"/>
							</svg>
						</div>
						<span class="font-semibold text-velolove-dark">Horses</span>
					</div>
					<div class="absolute bottom-0 left-0 text-center">
						<div class="w-16 h-16 bg-velolove-primary rounded-full flex items-center justify-center mx-auto mb-2">
							<svg class="w-8 h-8 text-white" fill="currentColor" viewBox="0 0 24 24">
								<path d="M13.5 5.5c1.1 0 2-.9 2-2s-.9-2-2-2-2 .9-2 2 .9 2 2 2zM9.8 8.9L7 23h2.1l1.8-8 2.1 2v6h2v-7.5l-2.1-2 .6-3C14.8 12 16.8 13 19 13v-2c-1.9 0-3.5-1-4.3-2.4l-1-1.6c-.4-.6-1-1-1.7-1-.3 0-.5.1-.8.1L6 8.3V13h2V9.6l1.8-.7"/>
							</svg>
						</div>
						<span class="font-semibold text-velolove-dark">Hikers</span>
					</div>
					<div class="absolute bottom-0 right-0 text-center">
						<div class="w-16 h-16 bg-velolove-accent rounded-full flex items-center justify-center mx-auto mb-2">
							<svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" />
							</svg>
						</div>
						<span class="font-semibold text-velolove-dark">Bikers</span>
					</div>
					<!-- Arrows -->
					<svg class="absolute inset-0 w-full h-full" viewBox="0 0 200 180">
						<path d="M100 30 L40 140" stroke="#1e3a5f" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
						<path d="M100 30 L160 140" stroke="#1e3a5f" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
						<path d="M60 150 L140 150" stroke="#1e3a5f" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
						<defs>
							<marker id="arrow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
								<path d="M0,0 L0,6 L9,3 z" fill="#1e3a5f" />
							</marker>
						</defs>
					</svg>
				</div>
				<p class="text-center text-gray-700 max-w-md">
					<strong>Bikers yield to everyone.</strong> Hikers yield to horses.
					This simple hierarchy keeps everyone safe and happy on shared trails.
				</p>
			</div>
		</div>
	</div>
</section>

<!-- Best Practices -->
<section class="py-16 md:py-20 bg-velolove-primary text-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl mb-8 text-center">
			Best Practices
		</h2>
		<div class="bg-white/10 rounded-lg p-8">
			<ul class="grid grid-cols-1 md:grid-cols-2 gap-4">
				{#each bestPractices as practice}
					<li class="flex items-start gap-3">
						<svg class="w-5 h-5 text-velolove-accent flex-shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
							<path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
						</svg>
						<span>{practice}</span>
					</li>
				{/each}
			</ul>
		</div>
	</div>
</section>

<!-- CTA -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-4">
			Be a Trail Ambassador
		</h2>
		<p class="text-lg text-gray-700 mb-8">
			Help us protect trail access by being a positive example. When we ride responsibly, we earn respect from other trail users and land managers.
		</p>
		<div class="flex flex-wrap justify-center gap-4">
			<a
				href="{base}/trail-advocacy"
				class="inline-flex items-center px-6 py-3 bg-velolove-secondary text-white rounded-lg font-semibold hover:bg-velolove-secondary/90 transition-colors"
			>
				Join Our Advocacy Efforts
			</a>
			<a
				href="{base}/trail-maps"
				class="inline-flex items-center px-6 py-3 border-2 border-velolove-primary text-velolove-primary rounded-lg font-semibold hover:bg-velolove-primary hover:text-white transition-colors"
			>
				Find Trails to Ride
			</a>
		</div>
	</div>
</section>
