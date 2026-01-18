<script lang="ts">
	interface Sponsor {
		name: string;
		logo?: string;
		url?: string;
		tier?: 'gold' | 'silver' | 'bronze' | 'community';
	}

	interface Props {
		sponsors: Sponsor[];
		title?: string;
		showTiers?: boolean;
	}

	let { sponsors, title = 'Our Sponsors', showTiers = false }: Props = $props();

	const tierOrder = ['gold', 'silver', 'bronze', 'community'];

	function getSponsorsByTier(tier: string) {
		return sponsors.filter((s) => s.tier === tier);
	}

	const tierLabels: Record<string, string> = {
		gold: 'Gold Sponsors',
		silver: 'Silver Sponsors',
		bronze: 'Bronze Sponsors',
		community: 'Community Partners'
	};

	const tierStyles: Record<string, string> = {
		gold: 'w-32 h-32 md:w-40 md:h-40',
		silver: 'w-28 h-28 md:w-32 md:h-32',
		bronze: 'w-24 h-24 md:w-28 md:h-28',
		community: 'w-20 h-20 md:w-24 md:h-24'
	};
</script>

<section class="py-12 md:py-16">
	<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		{#if title}
			<h2 class="font-heading font-bold text-3xl md:text-4xl text-center text-velolove-dark mb-8">
				{title}
			</h2>
		{/if}

		{#if showTiers}
			{#each tierOrder as tier}
				{@const tierSponsors = getSponsorsByTier(tier)}
				{#if tierSponsors.length > 0}
					<div class="mb-12">
						<h3 class="font-heading font-semibold text-xl text-center text-velolove-primary mb-6">
							{tierLabels[tier]}
						</h3>
						<div class="flex flex-wrap justify-center items-center gap-6 md:gap-8">
							{#each tierSponsors as sponsor}
								{@const sizeClass = tierStyles[tier] || 'w-24 h-24'}
								{#if sponsor.url}
									<a
										href={sponsor.url}
										target="_blank"
										rel="noopener noreferrer"
										class="group"
									>
										<div
											class="{sizeClass} bg-white rounded-lg shadow-md flex items-center justify-center p-4 group-hover:shadow-lg transition-shadow"
										>
											{#if sponsor.logo}
												<img
													src={sponsor.logo}
													alt={sponsor.name}
													class="max-w-full max-h-full object-contain"
												/>
											{:else}
												<span class="text-velolove-primary font-semibold text-center text-sm">
													{sponsor.name}
												</span>
											{/if}
										</div>
									</a>
								{:else}
									<div
										class="{sizeClass} bg-white rounded-lg shadow-md flex items-center justify-center p-4"
									>
										{#if sponsor.logo}
											<img
												src={sponsor.logo}
												alt={sponsor.name}
												class="max-w-full max-h-full object-contain"
											/>
										{:else}
											<span class="text-velolove-primary font-semibold text-center text-sm">
												{sponsor.name}
											</span>
										{/if}
									</div>
								{/if}
							{/each}
						</div>
					</div>
				{/if}
			{/each}
		{:else}
			<div class="flex flex-wrap justify-center items-center gap-6 md:gap-8">
				{#each sponsors as sponsor}
					{#if sponsor.url}
						<a href={sponsor.url} target="_blank" rel="noopener noreferrer" class="group">
							<div
								class="w-28 h-28 md:w-32 md:h-32 bg-white rounded-lg shadow-md flex items-center justify-center p-4 group-hover:shadow-lg transition-shadow"
							>
								{#if sponsor.logo}
									<img
										src={sponsor.logo}
										alt={sponsor.name}
										class="max-w-full max-h-full object-contain"
									/>
								{:else}
									<span class="text-velolove-primary font-semibold text-center text-sm">
										{sponsor.name}
									</span>
								{/if}
							</div>
						</a>
					{:else}
						<div
							class="w-28 h-28 md:w-32 md:h-32 bg-white rounded-lg shadow-md flex items-center justify-center p-4"
						>
							{#if sponsor.logo}
								<img
									src={sponsor.logo}
									alt={sponsor.name}
									class="max-w-full max-h-full object-contain"
								/>
							{:else}
								<span class="text-velolove-primary font-semibold text-center text-sm">
									{sponsor.name}
								</span>
							{/if}
						</div>
					{/if}
				{/each}
			</div>
		{/if}
	</div>
</section>
