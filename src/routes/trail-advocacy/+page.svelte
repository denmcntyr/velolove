<script lang="ts">
	import { base } from '$app/paths';
	import Hero from '$lib/components/Hero.svelte';
	import CalendarEmbed from '$lib/components/CalendarEmbed.svelte';

	const initiatives = [
		{
			title: 'Monthly Trail Work Days',
			description: 'Join us on the first Sunday of each month as we maintain and improve our local trail systems. All ages and experience levels welcome!',
			icon: 'shovel'
		},
		{
			title: 'Trail Adoption Program',
			description: 'VeloLove has adopted several local trail segments, taking responsibility for their ongoing maintenance and stewardship.',
			icon: 'map'
		},
		{
			title: 'Youth Trail Crew',
			description: 'Our young riders learn the importance of trail stewardship by participating in age-appropriate trail work alongside experienced builders.',
			icon: 'users'
		},
		{
			title: 'Community Partnerships',
			description: 'We work closely with land managers, trail organizations, and other user groups to promote sustainable trail access.',
			icon: 'handshake'
		}
	];

	const impactStats = [
		{ number: '500+', label: 'Volunteer Hours' },
		{ number: '15', label: 'Miles Maintained' },
		{ number: '3', label: 'Trails Adopted' },
		{ number: '50+', label: 'Active Volunteers' }
	];
</script>

<svelte:head>
	<title>Trail Advocacy - VeloLove Youth Cycling</title>
	<meta name="description" content="VeloLove is committed to trail stewardship. Learn about our advocacy efforts, trail work days, and how you can help maintain our trails." />
</svelte:head>

<Hero
	title="Trail Advocacy"
	subtitle="Protecting and preserving the trails we love for future generations"
	height="medium"
/>

<!-- Mission -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-6">
			Our Commitment to Trails
		</h2>
		<p class="text-lg text-gray-700 leading-relaxed">
			At VeloLove, we believe that access to quality trails is a privilege that comes with
			responsibility. We're committed to being active stewards of our trail systems, teaching
			young riders the importance of giving back, and working collaboratively with land managers
			and other user groups to ensure sustainable trail access for all.
		</p>
	</div>
</section>

<!-- Impact Stats -->
<section class="py-12 bg-velolove-secondary text-white">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="grid grid-cols-2 md:grid-cols-4 gap-8">
			{#each impactStats as stat}
				<div class="text-center">
					<div class="font-heading font-bold text-4xl md:text-5xl text-velolove-accent mb-2">
						{stat.number}
					</div>
					<div class="text-white/80">{stat.label}</div>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- Initiatives -->
<section class="py-16 md:py-20 bg-velolove-light">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-12 text-center">
			Our Initiatives
		</h2>
		<div class="grid grid-cols-1 md:grid-cols-2 gap-8">
			{#each initiatives as initiative}
				<div class="bg-white rounded-lg shadow-md p-6">
					<div class="w-12 h-12 bg-velolove-secondary/20 rounded-full flex items-center justify-center mb-4">
						{#if initiative.icon === 'shovel'}
							<svg class="w-6 h-6 text-velolove-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z" />
							</svg>
						{:else if initiative.icon === 'map'}
							<svg class="w-6 h-6 text-velolove-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7" />
							</svg>
						{:else if initiative.icon === 'users'}
							<svg class="w-6 h-6 text-velolove-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197m13.5-9a2.5 2.5 0 11-5 0 2.5 2.5 0 015 0z" />
							</svg>
						{:else}
							<svg class="w-6 h-6 text-velolove-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
							</svg>
						{/if}
					</div>
					<h3 class="font-heading font-bold text-xl text-velolove-dark mb-2">{initiative.title}</h3>
					<p class="text-gray-600">{initiative.description}</p>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- Calendar -->
<CalendarEmbed title="Trail Work Days" />

<!-- Get Involved -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-8 text-center">
			How to Get Involved
		</h2>
		<div class="grid grid-cols-1 md:grid-cols-3 gap-8">
			<div class="text-center">
				<div class="w-16 h-16 bg-velolove-accent/20 rounded-full flex items-center justify-center mx-auto mb-4">
					<span class="font-heading font-bold text-2xl text-velolove-accent">1</span>
				</div>
				<h3 class="font-heading font-semibold text-lg text-velolove-dark mb-2">Join a Work Day</h3>
				<p class="text-gray-600 text-sm">
					Show up to any of our scheduled trail work days. Tools and training provided!
				</p>
			</div>
			<div class="text-center">
				<div class="w-16 h-16 bg-velolove-accent/20 rounded-full flex items-center justify-center mx-auto mb-4">
					<span class="font-heading font-bold text-2xl text-velolove-accent">2</span>
				</div>
				<h3 class="font-heading font-semibold text-lg text-velolove-dark mb-2">Report Issues</h3>
				<p class="text-gray-600 text-sm">
					See a problem on the trail? Let us know so we can address it quickly.
				</p>
			</div>
			<div class="text-center">
				<div class="w-16 h-16 bg-velolove-accent/20 rounded-full flex items-center justify-center mx-auto mb-4">
					<span class="font-heading font-bold text-2xl text-velolove-accent">3</span>
				</div>
				<h3 class="font-heading font-semibold text-lg text-velolove-dark mb-2">Spread the Word</h3>
				<p class="text-gray-600 text-sm">
					Share information about trail etiquette and our stewardship efforts with others.
				</p>
			</div>
		</div>
	</div>
</section>

<!-- CTA -->
<section class="py-16 md:py-20 bg-velolove-secondary text-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl mb-4">
			Help Us Protect Our Trails
		</h2>
		<p class="text-lg text-white/90 mb-8">
			Every volunteer makes a difference. Join our next trail work day and be part of the solution.
		</p>
		<div class="flex flex-wrap justify-center gap-4">
			<a
				href="mailto:info@veloloveyouthcycling.org?subject=Trail Work Day Volunteer"
				class="inline-flex items-center px-6 py-3 bg-velolove-accent text-white rounded-lg font-semibold hover:bg-velolove-accent/90 transition-colors"
			>
				Sign Up to Volunteer
			</a>
			<a
				href="{base}/trail-etiquette"
				class="inline-flex items-center px-6 py-3 bg-white text-velolove-secondary rounded-lg font-semibold hover:bg-white/90 transition-colors"
			>
				Trail Etiquette Guide
			</a>
		</div>
	</div>
</section>
