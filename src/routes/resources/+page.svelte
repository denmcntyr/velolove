<script lang="ts">
	import { base } from '$app/paths';
	import Hero from '$lib/components/Hero.svelte';

	const resourceCategories = [
		{
			title: 'Trail Information',
			description: 'Find the best trails in our area and learn how to ride them responsibly.',
			links: [
				{ label: 'Local Trail Maps', href: `${base}/trail-maps`, internal: true },
				{ label: 'Trail Etiquette Guide', href: `${base}/trail-etiquette`, internal: true }
			],
			icon: 'map'
		},
		{
			title: 'Racing & Events',
			description: 'Information about competitive racing and community events.',
			links: [
				{ label: 'NICA League Info', href: 'https://nationalmtb.org', internal: false },
				{ label: 'Local Race Calendar', href: '#', internal: false }
			],
			icon: 'flag'
		},
		{
			title: 'Bike & Gear',
			description: 'Resources for bike selection, maintenance, and gear recommendations.',
			links: [
				{ label: 'Bike Sizing Guide', href: '#', internal: false },
				{ label: 'Required Gear List', href: '#', internal: false }
			],
			icon: 'wrench'
		},
		{
			title: 'Safety & Skills',
			description: 'Learn essential safety practices and develop your riding skills.',
			links: [
				{ label: 'Basic Safety Guidelines', href: '#', internal: false },
				{ label: 'Skills Progression', href: '#', internal: false }
			],
			icon: 'shield'
		}
	];

	const externalResources = [
		{
			name: 'NICA (National Interscholastic Cycling Association)',
			description: 'The governing body for high school mountain bike racing.',
			url: 'https://nationalmtb.org'
		},
		{
			name: 'IMBA (International Mountain Bicycling Association)',
			description: 'Resources for trail advocacy and mountain biking education.',
			url: 'https://imba.com'
		},
		{
			name: 'TrailForks',
			description: 'Comprehensive trail maps and condition reports.',
			url: 'https://trailforks.com'
		}
	];
</script>

<svelte:head>
	<title>Resources - VeloLove Youth Cycling</title>
	<meta name="description" content="Helpful resources for youth mountain bikers including trail maps, racing information, gear guides, and safety tips." />
</svelte:head>

<Hero
	title="Resources"
	subtitle="Everything you need to ride, race, and thrive"
	height="small"
/>

<!-- Resource Categories -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="grid grid-cols-1 md:grid-cols-2 gap-8">
			{#each resourceCategories as category}
				<div class="bg-velolove-light rounded-lg p-6">
					<div class="flex items-start gap-4">
						<div class="w-12 h-12 bg-velolove-primary rounded-full flex items-center justify-center flex-shrink-0">
							{#if category.icon === 'map'}
								<svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7" />
								</svg>
							{:else if category.icon === 'flag'}
								<svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 21v-4m0 0V5a2 2 0 012-2h6.5l1 1H21l-3 6 3 6h-8.5l-1-1H5a2 2 0 00-2 2zm9-13.5V9" />
								</svg>
							{:else if category.icon === 'wrench'}
								<svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
								</svg>
							{:else}
								<svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
								</svg>
							{/if}
						</div>
						<div class="flex-1">
							<h3 class="font-heading font-bold text-xl text-velolove-dark mb-2">{category.title}</h3>
							<p class="text-gray-600 mb-4">{category.description}</p>
							<ul class="space-y-2">
								{#each category.links as link}
									<li>
										<a
											href={link.href}
											target={link.internal ? undefined : '_blank'}
											rel={link.internal ? undefined : 'noopener noreferrer'}
											class="inline-flex items-center gap-2 text-velolove-primary hover:text-velolove-accent transition-colors"
										>
											{link.label}
											{#if !link.internal}
												<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
													<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
												</svg>
											{:else}
												<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
													<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
												</svg>
											{/if}
										</a>
									</li>
								{/each}
							</ul>
						</div>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- External Resources -->
<section class="py-16 md:py-20 bg-velolove-light">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-8 text-center">
			External Resources
		</h2>
		<div class="space-y-4">
			{#each externalResources as resource}
				<a
					href={resource.url}
					target="_blank"
					rel="noopener noreferrer"
					class="block bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow"
				>
					<div class="flex justify-between items-start">
						<div>
							<h3 class="font-heading font-semibold text-lg text-velolove-dark mb-1">
								{resource.name}
							</h3>
							<p class="text-gray-600">{resource.description}</p>
						</div>
						<svg class="w-5 h-5 text-velolove-accent flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
						</svg>
					</div>
				</a>
			{/each}
		</div>
	</div>
</section>

<!-- Quick Links CTA -->
<section class="py-16 md:py-20 bg-velolove-primary text-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl mb-8">
			Popular Resources
		</h2>
		<div class="flex flex-wrap justify-center gap-4">
			<a
				href="{base}/trail-maps"
				class="inline-flex items-center px-6 py-3 bg-white text-velolove-primary rounded-lg font-semibold hover:bg-white/90 transition-colors"
			>
				Trail Maps
			</a>
			<a
				href="{base}/trail-etiquette"
				class="inline-flex items-center px-6 py-3 bg-velolove-accent text-white rounded-lg font-semibold hover:bg-velolove-accent/90 transition-colors"
			>
				Trail Etiquette
			</a>
			<a
				href="{base}/youth-team"
				class="inline-flex items-center px-6 py-3 border-2 border-white text-white rounded-lg font-semibold hover:bg-white hover:text-velolove-primary transition-colors"
			>
				Team Info
			</a>
		</div>
	</div>
</section>
