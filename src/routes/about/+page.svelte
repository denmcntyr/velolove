<script lang="ts">
	import { base } from '$app/paths';
	import Hero from '$lib/components/Hero.svelte';

	const teamMembers = [
		{
			name: 'Coach Sarah',
			role: 'Head Coach',
			bio: 'Passionate mountain biker with 15+ years of experience. Certified NICA coach dedicated to developing young riders.'
		},
		{
			name: 'Coach Mike',
			role: 'Assistant Coach',
			bio: 'Former competitive racer turned coach. Specializes in technical skills and trail navigation.'
		},
		{
			name: 'Coach Lisa',
			role: 'Youth Team Lead',
			bio: 'Enthusiastic coach focused on making cycling fun and accessible for our youngest riders.'
		},
		{
			name: 'Coach David',
			role: 'Trail Stewardship Coordinator',
			bio: 'Trail builder and advocate. Leads our community trail work days and maintenance efforts.'
		}
	];

	const values = [
		{
			title: 'Inclusivity',
			description: 'Every child deserves the chance to experience the joy of cycling, regardless of background or experience level.'
		},
		{
			title: 'Safety First',
			description: 'We prioritize proper technique, helmet use, and trail awareness to keep all riders safe.'
		},
		{
			title: 'Environmental Stewardship',
			description: 'We teach respect for our trails and natural spaces, giving back through maintenance and preservation.'
		},
		{
			title: 'Character Development',
			description: 'Cycling builds perseverance, confidence, and teamwork - life skills that extend far beyond the trail.'
		},
		{
			title: 'Community Building',
			description: 'We create lasting connections between families, coaches, and riders through shared experiences.'
		},
		{
			title: 'Fun & Adventure',
			description: 'At our core, we believe cycling should be fun. We celebrate every achievement and embrace the adventure.'
		}
	];
</script>

<svelte:head>
	<title>About Us - VeloLove Youth Cycling</title>
	<meta name="description" content="Learn about VeloLove Youth Cycling's mission, values, and the dedicated team behind our youth mountain biking programs." />
</svelte:head>

<Hero
	title="About VeloLove"
	subtitle="Building a community of young cyclists since our founding"
	height="medium"
/>

<!-- Our Story -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-6 text-center">
			Our Story
		</h2>
		<div class="prose prose-lg max-w-none text-gray-700">
			<p class="mb-4">
				VeloLove Youth Cycling began with a simple idea: every young person should have the opportunity
				to experience the freedom, joy, and life lessons that come from mountain biking. What started
				as informal group rides has grown into a thriving community of riders, families, and volunteers
				united by a love of cycling.
			</p>
			<p class="mb-4">
				Our programs serve riders from kindergarten through high school, offering age-appropriate
				instruction that meets each child where they are. Whether a rider is just learning to balance
				or preparing for competitive racing, our experienced coaches provide guidance, encouragement,
				and expert instruction.
			</p>
			<p>
				Beyond the bike, VeloLove is committed to trail stewardship and giving back to the trails we
				love. Through regular trail work days and partnerships with local land managers, we ensure
				that future generations can enjoy the same trails that inspire us today.
			</p>
		</div>
	</div>
</section>

<!-- Our Values -->
<section class="py-16 md:py-20 bg-velolove-light">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-12 text-center">
			Our Values
		</h2>
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
			{#each values as value}
				<div class="bg-white rounded-lg shadow-md p-6">
					<h3 class="font-heading font-bold text-xl text-velolove-primary mb-3">
						{value.title}
					</h3>
					<p class="text-gray-600">
						{value.description}
					</p>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- Our Team -->
<section class="py-16 md:py-20 bg-white">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-velolove-dark mb-12 text-center">
			Meet Our Team
		</h2>
		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
			{#each teamMembers as member}
				<div class="text-center">
					<div class="w-32 h-32 bg-velolove-primary/20 rounded-full mx-auto mb-4 flex items-center justify-center">
						<svg class="w-16 h-16 text-velolove-primary/50" fill="currentColor" viewBox="0 0 24 24">
							<path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z" />
						</svg>
					</div>
					<h3 class="font-heading font-bold text-lg text-velolove-dark">
						{member.name}
					</h3>
					<p class="text-velolove-accent font-medium text-sm mb-2">{member.role}</p>
					<p class="text-gray-600 text-sm">{member.bio}</p>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- Get Involved CTA -->
<section class="py-16 md:py-20 bg-velolove-secondary text-white">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
		<h2 class="font-heading font-bold text-3xl md:text-4xl mb-4">
			Join the VeloLove Family
		</h2>
		<p class="text-lg text-white/90 mb-8">
			Whether you're looking to enroll a rider, volunteer as a coach, or support our mission through sponsorship, there's a place for you at VeloLove.
		</p>
		<div class="flex flex-wrap justify-center gap-4">
			<a
				href="{base}/youth-team"
				class="inline-flex items-center px-6 py-3 bg-velolove-accent text-white rounded-lg font-semibold hover:bg-velolove-accent/90 transition-colors"
			>
				View Our Programs
			</a>
			<a
				href="{base}/sponsors"
				class="inline-flex items-center px-6 py-3 bg-white text-velolove-secondary rounded-lg font-semibold hover:bg-white/90 transition-colors"
			>
				Become a Sponsor
			</a>
		</div>
	</div>
</section>
