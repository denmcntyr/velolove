<script lang="ts">
	import { base } from '$app/paths';
	import Hero from '$lib/components/Hero.svelte';

	const trails = [
		{
			name: 'Riverside Trail System',
			difficulty: 'Easy to Moderate',
			distance: '12 miles total',
			description: 'Great beginner-friendly trail system with flowing singletrack and gentle climbs. Perfect for Youth Team practice.',
			features: ['Family-friendly', 'Well-marked', 'Parking available'],
			trailforksUrl: 'https://www.trailforks.com'
		},
		{
			name: 'Mountain View Trails',
			difficulty: 'Moderate',
			distance: '8 miles total',
			description: 'Intermediate trails with more technical features and climbing. Popular for Riders and Shredders groups.',
			features: ['Technical sections', 'Great views', 'Multiple loops'],
			trailforksUrl: 'https://www.trailforks.com'
		},
		{
			name: 'Eagle Peak Network',
			difficulty: 'Moderate to Difficult',
			distance: '15 miles total',
			description: 'Challenging trails for experienced riders. Home to our Elite Team training rides and local races.',
			features: ['Race course', 'Advanced features', 'High elevation'],
			trailforksUrl: 'https://www.trailforks.com'
		},
		{
			name: 'Community Park Trails',
			difficulty: 'Easy',
			distance: '3 miles total',
			description: 'Short, beginner-friendly loops perfect for first-time riders and skills practice.',
			features: ['Skills area', 'Pump track', 'Restrooms nearby'],
			trailforksUrl: 'https://www.trailforks.com'
		},
		{
			name: 'Forest Loop',
			difficulty: 'Moderate',
			distance: '6 miles',
			description: 'Beautiful forested singletrack with gentle flow and some root sections. Great for building confidence.',
			features: ['Shaded', 'Creek crossing', 'Wildlife viewing'],
			trailforksUrl: 'https://www.trailforks.com'
		}
	];

	const difficultyColors: Record<string, string> = {
		'Easy': 'bg-green-100 text-green-800',
		'Easy to Moderate': 'bg-green-100 text-green-800',
		'Moderate': 'bg-blue-100 text-blue-800',
		'Moderate to Difficult': 'bg-orange-100 text-orange-800',
		'Difficult': 'bg-red-100 text-red-800'
	};
</script>

<svelte:head>
	<title>Trail Maps - VeloLove Youth Cycling</title>
	<meta name="description" content="Discover local mountain bike trails recommended by VeloLove Youth Cycling. Find trail maps, difficulty ratings, and TrailForks links." />
</svelte:head>

<Hero
	title="Trail Maps"
	subtitle="Discover the best local trails for mountain biking"
	height="small"
/>

<!-- Trail Disclaimer -->
<section class="py-8 bg-velolove-accent/10">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="flex items-start gap-4">
			<svg class="w-6 h-6 text-velolove-accent flex-shrink-0 mt-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
			</svg>
			<p class="text-gray-700">
				<strong>Note:</strong> Trail conditions can change. Always check current conditions on TrailForks
				before riding. Respect trail closures and seasonal restrictions. Ride within your ability level.
			</p>
		</div>
	</div>
</section>

<!-- Trail List -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="space-y-6">
			{#each trails as trail}
				<div class="bg-velolove-light rounded-lg overflow-hidden shadow-md">
					<div class="p-6">
						<div class="flex flex-col md:flex-row md:items-start md:justify-between gap-4">
							<div class="flex-1">
								<div class="flex flex-wrap items-center gap-3 mb-2">
									<h3 class="font-heading font-bold text-xl text-velolove-dark">
										{trail.name}
									</h3>
									<span class="px-3 py-1 rounded-full text-sm font-medium {difficultyColors[trail.difficulty] || 'bg-gray-100 text-gray-800'}">
										{trail.difficulty}
									</span>
								</div>
								<p class="text-gray-600 mb-4">{trail.description}</p>
								<div class="flex flex-wrap gap-4 text-sm">
									<span class="flex items-center gap-1 text-gray-500">
										<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
											<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />
										</svg>
										{trail.distance}
									</span>
								</div>
								<div class="flex flex-wrap gap-2 mt-4">
									{#each trail.features as feature}
										<span class="px-2 py-1 bg-white rounded text-sm text-gray-600">
											{feature}
										</span>
									{/each}
								</div>
							</div>
							<a
								href={trail.trailforksUrl}
								target="_blank"
								rel="noopener noreferrer"
								class="inline-flex items-center gap-2 px-4 py-2 bg-velolove-primary text-white rounded-lg font-semibold hover:bg-velolove-primary/90 transition-colors whitespace-nowrap"
							>
								View on TrailForks
								<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
								</svg>
							</a>
						</div>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- Trail Tips -->
<section class="py-16 md:py-20 bg-velolove-secondary text-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl mb-8 text-center">
			Trail Riding Tips
		</h2>
		<div class="grid grid-cols-1 md:grid-cols-2 gap-6">
			<div class="bg-white/10 rounded-lg p-6">
				<h3 class="font-heading font-semibold text-lg mb-2">Check Conditions</h3>
				<p class="text-white/80">Always check trail conditions and weather before riding. Avoid muddy trails to prevent damage.</p>
			</div>
			<div class="bg-white/10 rounded-lg p-6">
				<h3 class="font-heading font-semibold text-lg mb-2">Ride Your Level</h3>
				<p class="text-white/80">Choose trails appropriate for your skill level. It's okay to walk technical sections!</p>
			</div>
			<div class="bg-white/10 rounded-lg p-6">
				<h3 class="font-heading font-semibold text-lg mb-2">Be Prepared</h3>
				<p class="text-white/80">Bring water, snacks, a basic repair kit, and let someone know your riding plans.</p>
			</div>
			<div class="bg-white/10 rounded-lg p-6">
				<h3 class="font-heading font-semibold text-lg mb-2">Respect Others</h3>
				<p class="text-white/80">Yield to hikers and horses. Announce yourself when passing and always be courteous.</p>
			</div>
		</div>
		<div class="text-center mt-8">
			<a
				href="{base}/trail-etiquette"
				class="inline-flex items-center px-6 py-3 bg-velolove-accent text-white rounded-lg font-semibold hover:bg-velolove-accent/90 transition-colors"
			>
				Full Trail Etiquette Guide
			</a>
		</div>
	</div>
</section>
