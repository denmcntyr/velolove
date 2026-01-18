<script lang="ts">
	import Hero from '$lib/components/Hero.svelte';
	import SponsorGrid from '$lib/components/SponsorGrid.svelte';
	import ContactForm from '$lib/components/ContactForm.svelte';

	const sponsors = [
		{ name: 'Local Bike Shop', tier: 'gold' as const },
		{ name: 'Community Bank', tier: 'gold' as const },
		{ name: 'Outdoor Gear Co', tier: 'silver' as const },
		{ name: 'Trail Builders Inc', tier: 'silver' as const },
		{ name: 'Health Clinic', tier: 'silver' as const },
		{ name: 'Family Dentistry', tier: 'bronze' as const },
		{ name: 'Pizza Place', tier: 'bronze' as const },
		{ name: 'Auto Repair Shop', tier: 'bronze' as const },
		{ name: 'Coffee House', tier: 'community' as const },
		{ name: 'Print Shop', tier: 'community' as const },
		{ name: 'Local Restaurant', tier: 'community' as const }
	];

	const sponsorshipLevels = [
		{
			tier: 'Gold',
			amount: '$1,000+',
			benefits: [
				'Logo on team jerseys',
				'Featured logo on website',
				'Social media recognition',
				'Banner at events',
				'VIP invitations to team events'
			],
			color: 'bg-yellow-100 border-yellow-400'
		},
		{
			tier: 'Silver',
			amount: '$500-$999',
			benefits: [
				'Logo on website',
				'Social media recognition',
				'Banner at events',
				'Invitation to team events'
			],
			color: 'bg-gray-100 border-gray-400'
		},
		{
			tier: 'Bronze',
			amount: '$250-$499',
			benefits: [
				'Logo on website',
				'Social media recognition',
				'Listed in event programs'
			],
			color: 'bg-orange-100 border-orange-400'
		},
		{
			tier: 'Community Partner',
			amount: 'In-kind or under $250',
			benefits: [
				'Listed on website',
				'Social media thank you',
				'Community partner recognition'
			],
			color: 'bg-green-100 border-green-400'
		}
	];
</script>

<svelte:head>
	<title>Sponsors - VeloLove Youth Cycling</title>
	<meta name="description" content="Support VeloLove Youth Cycling through sponsorship. Learn about sponsorship levels and how your business can make a difference." />
</svelte:head>

<Hero
	title="Our Sponsors"
	subtitle="Thank you to the businesses and organizations that make our programs possible"
	height="medium"
/>

<!-- Why Sponsor -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-6">
			Why Sponsor VeloLove?
		</h2>
		<p class="text-lg text-gray-700 leading-relaxed mb-8">
			Your sponsorship directly supports youth development, trail stewardship, and community building.
			As a sponsor, you'll connect with engaged families who value active lifestyles, outdoor recreation,
			and supporting local businesses that invest in our community.
		</p>
		<div class="grid grid-cols-1 md:grid-cols-3 gap-8 text-left">
			<div class="bg-velolove-light rounded-lg p-6">
				<div class="w-12 h-12 bg-velolove-accent/20 rounded-full flex items-center justify-center mb-4">
					<svg class="w-6 h-6 text-velolove-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197m13.5-9a2.5 2.5 0 11-5 0 2.5 2.5 0 015 0z" />
					</svg>
				</div>
				<h3 class="font-heading font-semibold text-lg text-velolove-dark mb-2">Community Impact</h3>
				<p class="text-gray-600">Support healthy activities for local youth and trail preservation efforts.</p>
			</div>
			<div class="bg-velolove-light rounded-lg p-6">
				<div class="w-12 h-12 bg-velolove-accent/20 rounded-full flex items-center justify-center mb-4">
					<svg class="w-6 h-6 text-velolove-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
					</svg>
				</div>
				<h3 class="font-heading font-semibold text-lg text-velolove-dark mb-2">Brand Visibility</h3>
				<p class="text-gray-600">Reach active families through events, jerseys, website, and social media.</p>
			</div>
			<div class="bg-velolove-light rounded-lg p-6">
				<div class="w-12 h-12 bg-velolove-accent/20 rounded-full flex items-center justify-center mb-4">
					<svg class="w-6 h-6 text-velolove-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />
					</svg>
				</div>
				<h3 class="font-heading font-semibold text-lg text-velolove-dark mb-2">Values Alignment</h3>
				<p class="text-gray-600">Associate your brand with health, outdoor recreation, and youth empowerment.</p>
			</div>
		</div>
	</div>
</section>

<!-- Current Sponsors -->
<SponsorGrid sponsors={sponsors} title="Current Sponsors" showTiers={true} />

<!-- Sponsorship Levels -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-12 text-center">
			Sponsorship Levels
		</h2>
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
			{#each sponsorshipLevels as level}
				<div class="rounded-lg border-2 {level.color} overflow-hidden">
					<div class="p-6">
						<h3 class="font-heading font-bold text-xl text-velolove-dark mb-1">{level.tier}</h3>
						<p class="text-velolove-accent font-semibold mb-4">{level.amount}</p>
						<ul class="space-y-2">
							{#each level.benefits as benefit}
								<li class="flex items-start gap-2 text-sm text-gray-600">
									<svg class="w-4 h-4 text-velolove-secondary flex-shrink-0 mt-0.5" fill="currentColor" viewBox="0 0 20 20">
										<path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd" />
									</svg>
									{benefit}
								</li>
							{/each}
						</ul>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- Sponsorship Form -->
<section class="bg-velolove-light">
	<ContactForm
		title="Become a Sponsor"
		subtitle="Interested in sponsoring VeloLove Youth Cycling? Fill out the form below and we'll be in touch."
		formType="sponsor"
		submitLabel="Submit Sponsorship Interest"
	/>
</section>

<!-- Other Ways to Support -->
<section class="py-16 md:py-20 bg-velolove-secondary text-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl mb-6">
			Other Ways to Support
		</h2>
		<p class="text-lg text-white/90 mb-8">
			Can't sponsor financially? There are many other ways to support our mission!
		</p>
		<div class="grid grid-cols-1 md:grid-cols-3 gap-6">
			<div class="bg-white/10 rounded-lg p-6">
				<h3 class="font-heading font-semibold text-lg mb-2">Volunteer</h3>
				<p class="text-white/80 text-sm">Help with practices, events, or trail work days.</p>
			</div>
			<div class="bg-white/10 rounded-lg p-6">
				<h3 class="font-heading font-semibold text-lg mb-2">In-Kind Donations</h3>
				<p class="text-white/80 text-sm">Donate equipment, supplies, or services.</p>
			</div>
			<div class="bg-white/10 rounded-lg p-6">
				<h3 class="font-heading font-semibold text-lg mb-2">Spread the Word</h3>
				<p class="text-white/80 text-sm">Share our mission with your network.</p>
			</div>
		</div>
	</div>
</section>
