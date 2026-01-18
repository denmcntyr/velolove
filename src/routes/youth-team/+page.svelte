<script lang="ts">
	import Hero from '$lib/components/Hero.svelte';
	import CalendarEmbed from '$lib/components/CalendarEmbed.svelte';

	const programDetails = [
		{
			title: 'Pedalers (K-2nd Grade)',
			description: 'Introduction to cycling fundamentals. Focus on balance, basic bike handling, and building confidence in a fun, supportive environment.',
			schedule: 'Saturdays 9:00 AM - 10:30 AM',
			skills: ['Balance and coordination', 'Basic braking', 'Starting and stopping', 'Trail awareness']
		},
		{
			title: 'Riders (3rd-5th Grade)',
			description: 'Building on fundamentals with more trail time. Riders develop confidence on varied terrain and learn group riding skills.',
			schedule: 'Saturdays 9:00 AM - 11:00 AM',
			skills: ['Trail navigation', 'Gear shifting', 'Climbing techniques', 'Group riding etiquette']
		},
		{
			title: 'Shredders (6th-7th Grade)',
			description: 'Advanced youth program preparing riders for the transition to our Elite team. Focus on technical skills and endurance building.',
			schedule: 'Saturdays 9:00 AM - 11:30 AM',
			skills: ['Technical terrain', 'Endurance rides', 'Trail maintenance basics', 'Race preparation']
		}
	];

	const faqs = [
		{
			question: 'What bike does my child need?',
			answer: 'Any properly sized mountain bike in good working condition. We recommend bikes with gears for our Riders and Shredders programs. Contact us if you need help with bike sizing or recommendations.'
		},
		{
			question: 'What equipment is required?',
			answer: 'A properly fitting helmet is mandatory. We also recommend gloves, closed-toe shoes, and weather-appropriate clothing. Riders should bring water and a small snack.'
		},
		{
			question: 'What if my child has never ridden before?',
			answer: 'Our Pedalers program is perfect for beginners. Our patient coaches work with each child at their own pace. We also offer individual assessment sessions before the season starts.'
		},
		{
			question: 'How do I register?',
			answer: 'Registration opens before each season. Join our email list to be notified when registration opens, or contact us directly for more information.'
		}
	];
</script>

<svelte:head>
	<title>Youth Team (K-7th Grade) - VeloLove Youth Cycling</title>
	<meta name="description" content="Join VeloLove's Youth Team program for riders in kindergarten through 7th grade. Build cycling skills, confidence, and friendships." />
</svelte:head>

<Hero
	title="Youth Team"
	subtitle="Building young riders from kindergarten through 7th grade"
	height="medium"
/>

<!-- Program Overview -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-6">
			Program Overview
		</h2>
		<p class="text-lg text-gray-700 leading-relaxed">
			Our Youth Team programs introduce young riders to the joy of mountain biking in a safe,
			supportive environment. Age-appropriate groups ensure each rider receives instruction
			matched to their developmental stage and skill level. Our certified coaches focus on
			building confidence, developing fundamental skills, and most importantly - having fun!
		</p>
	</div>
</section>

<!-- Age Groups -->
<section class="py-16 md:py-20 bg-velolove-light">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-12 text-center">
			Age Groups
		</h2>
		<div class="space-y-8">
			{#each programDetails as program}
				<div class="bg-white rounded-xl shadow-md overflow-hidden">
					<div class="md:flex">
						<div class="md:w-1/3 bg-velolove-primary p-6 text-white">
							<h3 class="font-heading font-bold text-2xl mb-2">{program.title}</h3>
							<p class="text-white/80">{program.schedule}</p>
						</div>
						<div class="md:w-2/3 p-6">
							<p class="text-gray-700 mb-4">{program.description}</p>
							<div>
								<h4 class="font-semibold text-velolove-dark mb-2">Skills Focus:</h4>
								<ul class="grid grid-cols-2 gap-2">
									{#each program.skills as skill}
										<li class="flex items-center gap-2 text-gray-600">
											<svg class="w-4 h-4 text-velolove-accent flex-shrink-0" fill="currentColor" viewBox="0 0 20 20">
												<path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
											</svg>
											{skill}
										</li>
									{/each}
								</ul>
							</div>
						</div>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- Calendar -->
<CalendarEmbed title="Youth Team Schedule" />

<!-- FAQs -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-12 text-center">
			Frequently Asked Questions
		</h2>
		<div class="space-y-6">
			{#each faqs as faq}
				<div class="border-b border-gray-200 pb-6">
					<h3 class="font-heading font-semibold text-lg text-velolove-dark mb-2">
						{faq.question}
					</h3>
					<p class="text-gray-600">{faq.answer}</p>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- CTA -->
<section class="py-16 md:py-20 bg-velolove-primary text-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl mb-4">
			Ready to Get Started?
		</h2>
		<p class="text-lg text-white/90 mb-8">
			Join our Youth Team and give your child the gift of cycling. Contact us for registration information.
		</p>
		<a
			href="mailto:info@veloloveyouthcycling.org?subject=Youth Team Registration Inquiry"
			class="inline-flex items-center px-6 py-3 bg-velolove-accent text-white rounded-lg font-semibold hover:bg-velolove-accent/90 transition-colors"
		>
			Contact Us to Register
		</a>
	</div>
</section>
