<script lang="ts">
	import { base } from '$app/paths';
	import Hero from '$lib/components/Hero.svelte';
	import SponsorGrid from '$lib/components/SponsorGrid.svelte';
	import InstagramFeed from '$lib/components/InstagramFeed.svelte';

	const teamHighlights = [
		{
			title: 'Youth Team',
			grades: 'K-7th Grade',
			description: 'Building foundational skills and a love for cycling in a fun, supportive environment.',
			href: `${base}/youth-team`,
			icon: 'star'
		},
		{
			title: 'Elite Team',
			grades: '8-12th Grade',
			description: 'Advanced training and competitive racing for dedicated young cyclists.',
			href: `${base}/elite-team`,
			icon: 'trophy'
		},
		{
			title: 'Trail Advocacy',
			grades: 'All Ages',
			description: 'Giving back to our trails through stewardship, maintenance, and community building.',
			href: `${base}/trail-advocacy`,
			icon: 'tree'
		}
	];

	const sponsors = [
		{ name: 'Local Bike Shop', tier: 'gold' as const },
		{ name: 'Community Bank', tier: 'gold' as const },
		{ name: 'Outdoor Gear Co', tier: 'silver' as const },
		{ name: 'Trail Builders Inc', tier: 'silver' as const },
		{ name: 'Family Dentistry', tier: 'bronze' as const },
		{ name: 'Pizza Place', tier: 'bronze' as const }
	];
</script>

<svelte:head>
	<title>VeloLove Youth Cycling - Building Community Through Cycling</title>
</svelte:head>

<!-- Hero Section -->
<Hero
	title="VeloLove Youth Cycling"
	subtitle="Building community, developing young riders, and fostering a lifelong love for mountain biking"
	height="large"
/>

<!-- Mission Statement -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-6">
			Our Mission
		</h2>
		<p class="text-lg md:text-xl text-gray-700 leading-relaxed">
			VeloLove Youth Cycling is dedicated to developing young mountain bikers through
			skill-building, trail stewardship, and community engagement. We believe cycling
			teaches valuable life lessons - perseverance, confidence, respect for nature,
			and the joy of an active lifestyle.
		</p>
		<div class="mt-8 flex flex-wrap justify-center gap-4">
			<a
				href="{base}/about"
				class="inline-flex items-center px-6 py-3 bg-velolove-primary text-white rounded-lg font-semibold hover:bg-velolove-primary/90 transition-colors"
			>
				Learn More About Us
			</a>
			<a
				href="{base}/youth-team"
				class="inline-flex items-center px-6 py-3 border-2 border-velolove-primary text-velolove-primary rounded-lg font-semibold hover:bg-velolove-primary hover:text-white transition-colors"
			>
				Join a Team
			</a>
		</div>
	</div>
</section>

<!-- Team Highlights -->
<section class="py-16 md:py-20 bg-velolove-light">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-center text-velolove-dark mb-12">
			Our Programs
		</h2>
		<div class="grid grid-cols-1 md:grid-cols-3 gap-8">
			{#each teamHighlights as team}
				<a
					href={team.href}
					class="group bg-white rounded-xl shadow-md hover:shadow-xl transition-shadow p-6 flex flex-col"
				>
					<div class="w-16 h-16 bg-velolove-accent/20 rounded-full flex items-center justify-center mb-4 group-hover:bg-velolove-accent/30 transition-colors">
						{#if team.icon === 'star'}
							<svg class="w-8 h-8 text-velolove-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z" />
							</svg>
						{:else if team.icon === 'trophy'}
							<svg class="w-8 h-8 text-velolove-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z" />
							</svg>
						{:else}
							<svg class="w-8 h-8 text-velolove-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z" />
							</svg>
						{/if}
					</div>
					<h3 class="font-heading font-bold text-xl text-velolove-dark mb-1">
						{team.title}
					</h3>
					<p class="text-sm text-velolove-accent font-medium mb-3">{team.grades}</p>
					<p class="text-gray-600 flex-1">{team.description}</p>
					<div class="mt-4 text-velolove-primary font-semibold group-hover:text-velolove-accent transition-colors flex items-center gap-1">
						Learn More
						<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
						</svg>
					</div>
				</a>
			{/each}
		</div>
	</div>
</section>

<!-- Values Section -->
<section class="py-16 md:py-20 bg-velolove-secondary text-white">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-center mb-12">
			What We Believe
		</h2>
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
			<div class="text-center">
				<div class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center mx-auto mb-4">
					<svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197m13.5-9a2.5 2.5 0 11-5 0 2.5 2.5 0 015 0z" />
					</svg>
				</div>
				<h3 class="font-heading font-semibold text-lg mb-2">Community</h3>
				<p class="text-white/80 text-sm">Building connections through shared passion for cycling</p>
			</div>
			<div class="text-center">
				<div class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center mx-auto mb-4">
					<svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z" />
					</svg>
				</div>
				<h3 class="font-heading font-semibold text-lg mb-2">Excellence</h3>
				<p class="text-white/80 text-sm">Pursuing personal growth and achievement at every level</p>
			</div>
			<div class="text-center">
				<div class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center mx-auto mb-4">
					<svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
					</svg>
				</div>
				<h3 class="font-heading font-semibold text-lg mb-2">Stewardship</h3>
				<p class="text-white/80 text-sm">Caring for our trails and environment</p>
			</div>
			<div class="text-center">
				<div class="w-16 h-16 bg-white/20 rounded-full flex items-center justify-center mx-auto mb-4">
					<svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.828 14.828a4 4 0 01-5.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
					</svg>
				</div>
				<h3 class="font-heading font-semibold text-lg mb-2">Fun</h3>
				<p class="text-white/80 text-sm">Enjoying the ride and celebrating every milestone</p>
			</div>
		</div>
	</div>
</section>

<!-- Sponsors Preview -->
<SponsorGrid sponsors={sponsors} title="Thank You to Our Sponsors" />

<!-- Instagram Feed -->
<InstagramFeed />

<!-- Call to Action -->
<section class="py-16 md:py-20 bg-velolove-primary text-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl mb-4">
			Ready to Ride With Us?
		</h2>
		<p class="text-lg text-white/90 mb-8">
			Join the VeloLove family and discover the joy of mountain biking in a supportive community.
		</p>
		<div class="flex flex-wrap justify-center gap-4">
			<a
				href="{base}/youth-team"
				class="inline-flex items-center px-6 py-3 bg-velolove-accent text-white rounded-lg font-semibold hover:bg-velolove-accent/90 transition-colors"
			>
				Youth Team Info
			</a>
			<a
				href="{base}/elite-team"
				class="inline-flex items-center px-6 py-3 bg-white text-velolove-primary rounded-lg font-semibold hover:bg-white/90 transition-colors"
			>
				Elite Team Info
			</a>
		</div>
	</div>
</section>
