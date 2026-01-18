<script lang="ts">
	import Hero from '$lib/components/Hero.svelte';
	import CalendarEmbed from '$lib/components/CalendarEmbed.svelte';

	const programFeatures = [
		{
			title: 'Structured Training',
			description: 'Periodized training plans designed to build endurance, power, and technical skills throughout the season.',
			icon: 'chart'
		},
		{
			title: 'Race Preparation',
			description: 'Preparation for NICA races and other regional events, including course preview rides and race strategy.',
			icon: 'flag'
		},
		{
			title: 'Technical Skills',
			description: 'Advanced trail riding techniques, bike handling, and terrain management for all conditions.',
			icon: 'gear'
		},
		{
			title: 'Team Culture',
			description: 'Building leadership, sportsmanship, and camaraderie through team activities and mentorship.',
			icon: 'users'
		}
	];

	const trainingSchedule = [
		{ day: 'Tuesday', activity: 'Endurance Ride', time: '4:00 PM - 6:00 PM' },
		{ day: 'Thursday', activity: 'Skills & Drills', time: '4:00 PM - 6:00 PM' },
		{ day: 'Saturday', activity: 'Long Ride / Race', time: '8:00 AM - 11:00 AM' }
	];

	const requirements = [
		'Current NICA membership',
		'Own mountain bike in good working condition',
		'Helmet and appropriate safety gear',
		'Commitment to attend practice sessions',
		'Maintain academic eligibility',
		'Positive attitude and team spirit'
	];
</script>

<svelte:head>
	<title>Elite Team (8-12th Grade) - VeloLove Youth Cycling</title>
	<meta name="description" content="VeloLove's Elite Team offers competitive mountain biking for high school students. Train, race, and develop as an athlete." />
</svelte:head>

<Hero
	title="Elite Team"
	subtitle="Competitive mountain biking for 8th-12th grade athletes"
	height="medium"
/>

<!-- Program Overview -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-6">
			Competitive Excellence
		</h2>
		<p class="text-lg text-gray-700 leading-relaxed">
			Our Elite Team is designed for dedicated student-athletes who want to take their mountain
			biking to the competitive level. As part of the NICA (National Interscholastic Cycling
			Association) league, our riders compete in organized races while developing as athletes
			and leaders. We emphasize not just racing performance, but character development,
			sportsmanship, and academic responsibility.
		</p>
	</div>
</section>

<!-- Program Features -->
<section class="py-16 md:py-20 bg-velolove-light">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-12 text-center">
			Program Features
		</h2>
		<div class="grid grid-cols-1 md:grid-cols-2 gap-8">
			{#each programFeatures as feature}
				<div class="bg-white rounded-lg shadow-md p-6 flex gap-4">
					<div class="w-12 h-12 bg-velolove-accent/20 rounded-full flex items-center justify-center flex-shrink-0">
						{#if feature.icon === 'chart'}
							<svg class="w-6 h-6 text-velolove-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />
							</svg>
						{:else if feature.icon === 'flag'}
							<svg class="w-6 h-6 text-velolove-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 21v-4m0 0V5a2 2 0 012-2h6.5l1 1H21l-3 6 3 6h-8.5l-1-1H5a2 2 0 00-2 2zm9-13.5V9" />
							</svg>
						{:else if feature.icon === 'gear'}
							<svg class="w-6 h-6 text-velolove-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
							</svg>
						{:else}
							<svg class="w-6 h-6 text-velolove-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197m13.5-9a2.5 2.5 0 11-5 0 2.5 2.5 0 015 0z" />
							</svg>
						{/if}
					</div>
					<div>
						<h3 class="font-heading font-bold text-lg text-velolove-dark mb-2">{feature.title}</h3>
						<p class="text-gray-600">{feature.description}</p>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- Training Schedule -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-12 text-center">
			Typical Training Week
		</h2>
		<div class="bg-velolove-light rounded-lg overflow-hidden">
			<table class="w-full">
				<thead class="bg-velolove-primary text-white">
					<tr>
						<th class="px-6 py-4 text-left font-heading font-semibold">Day</th>
						<th class="px-6 py-4 text-left font-heading font-semibold">Activity</th>
						<th class="px-6 py-4 text-left font-heading font-semibold">Time</th>
					</tr>
				</thead>
				<tbody>
					{#each trainingSchedule as session, i}
						<tr class={i % 2 === 0 ? 'bg-white' : 'bg-velolove-light/50'}>
							<td class="px-6 py-4 font-semibold text-velolove-dark">{session.day}</td>
							<td class="px-6 py-4 text-gray-700">{session.activity}</td>
							<td class="px-6 py-4 text-gray-600">{session.time}</td>
						</tr>
					{/each}
				</tbody>
			</table>
		</div>
		<p class="mt-4 text-center text-gray-500 text-sm">
			Schedule varies during race season. Race dates take priority over regular practice.
		</p>
	</div>
</section>

<!-- Calendar -->
<CalendarEmbed title="Elite Team Calendar" />

<!-- Requirements -->
<section class="py-16 md:py-20 bg-velolove-light">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-8 text-center">
			Team Requirements
		</h2>
		<div class="bg-white rounded-lg shadow-md p-8">
			<ul class="grid grid-cols-1 md:grid-cols-2 gap-4">
				{#each requirements as requirement}
					<li class="flex items-start gap-3">
						<svg class="w-5 h-5 text-velolove-secondary flex-shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
							<path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
						</svg>
						<span class="text-gray-700">{requirement}</span>
					</li>
				{/each}
			</ul>
		</div>
	</div>
</section>

<!-- CTA -->
<section class="py-16 md:py-20 bg-velolove-primary text-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl mb-4">
			Take Your Riding to the Next Level
		</h2>
		<p class="text-lg text-white/90 mb-8">
			Join our Elite Team and compete at the highest level of high school mountain biking.
		</p>
		<a
			href="mailto:info@veloloveyouthcycling.org?subject=Elite Team Interest"
			class="inline-flex items-center px-6 py-3 bg-velolove-accent text-white rounded-lg font-semibold hover:bg-velolove-accent/90 transition-colors"
		>
			Express Interest
		</a>
	</div>
</section>
