<script lang="ts">
	interface Props {
		title?: string;
		subtitle?: string;
		formType?: 'contact' | 'sponsor' | 'application';
		submitLabel?: string;
	}

	let {
		title = 'Contact Us',
		subtitle = '',
		formType = 'contact',
		submitLabel = 'Send Message'
	}: Props = $props();

	let formData = $state({
		name: '',
		email: '',
		phone: '',
		organization: '',
		message: '',
		sponsorTier: ''
	});

	let submitted = $state(false);
	let submitting = $state(false);

	async function handleSubmit(e: Event) {
		e.preventDefault();
		submitting = true;

		// Simulate form submission delay
		await new Promise((resolve) => setTimeout(resolve, 1000));

		// In production, this would send to a backend/serverless function
		console.log('Form submitted:', formData);
		submitted = true;
		submitting = false;
	}
</script>

<section class="py-12 md:py-16">
	<div class="max-w-2xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="bg-white rounded-lg shadow-lg p-6 md:p-8">
			<div class="text-center mb-8">
				<h2 class="font-heading font-bold text-2xl md:text-3xl text-velolove-dark">
					{title}
				</h2>
				{#if subtitle}
					<p class="mt-2 text-gray-600">{subtitle}</p>
				{/if}
			</div>

			{#if submitted}
				<div class="text-center py-8">
					<div class="w-16 h-16 bg-velolove-secondary/20 rounded-full flex items-center justify-center mx-auto mb-4">
						<svg class="w-8 h-8 text-velolove-secondary" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
						</svg>
					</div>
					<h3 class="font-heading font-semibold text-xl text-velolove-dark mb-2">
						Thank You!
					</h3>
					<p class="text-gray-600">
						We've received your message and will get back to you soon.
					</p>
				</div>
			{:else}
				<form onsubmit={handleSubmit} class="space-y-6">
					<div class="grid grid-cols-1 md:grid-cols-2 gap-6">
						<div>
							<label for="name" class="block text-sm font-medium text-gray-700 mb-1">
								Name <span class="text-red-500">*</span>
							</label>
							<input
								type="text"
								id="name"
								bind:value={formData.name}
								required
								class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-velolove-accent focus:border-transparent outline-none transition-shadow"
							/>
						</div>

						<div>
							<label for="email" class="block text-sm font-medium text-gray-700 mb-1">
								Email <span class="text-red-500">*</span>
							</label>
							<input
								type="email"
								id="email"
								bind:value={formData.email}
								required
								class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-velolove-accent focus:border-transparent outline-none transition-shadow"
							/>
						</div>
					</div>

					{#if formType === 'sponsor'}
						<div class="grid grid-cols-1 md:grid-cols-2 gap-6">
							<div>
								<label for="organization" class="block text-sm font-medium text-gray-700 mb-1">
									Organization/Business <span class="text-red-500">*</span>
								</label>
								<input
									type="text"
									id="organization"
									bind:value={formData.organization}
									required
									class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-velolove-accent focus:border-transparent outline-none transition-shadow"
								/>
							</div>

							<div>
								<label for="phone" class="block text-sm font-medium text-gray-700 mb-1">
									Phone
								</label>
								<input
									type="tel"
									id="phone"
									bind:value={formData.phone}
									class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-velolove-accent focus:border-transparent outline-none transition-shadow"
								/>
							</div>
						</div>

						<div>
							<label for="sponsorTier" class="block text-sm font-medium text-gray-700 mb-1">
								Interested Sponsorship Level
							</label>
							<select
								id="sponsorTier"
								bind:value={formData.sponsorTier}
								class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-velolove-accent focus:border-transparent outline-none transition-shadow"
							>
								<option value="">Select a level...</option>
								<option value="gold">Gold Sponsor</option>
								<option value="silver">Silver Sponsor</option>
								<option value="bronze">Bronze Sponsor</option>
								<option value="community">Community Partner</option>
								<option value="other">Other/Custom</option>
							</select>
						</div>
					{/if}

					{#if formType === 'application'}
						<div>
							<label for="phone" class="block text-sm font-medium text-gray-700 mb-1">
								Phone <span class="text-red-500">*</span>
							</label>
							<input
								type="tel"
								id="phone"
								bind:value={formData.phone}
								required
								class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-velolove-accent focus:border-transparent outline-none transition-shadow"
							/>
						</div>
					{/if}

					<div>
						<label for="message" class="block text-sm font-medium text-gray-700 mb-1">
							Message <span class="text-red-500">*</span>
						</label>
						<textarea
							id="message"
							bind:value={formData.message}
							required
							rows="5"
							class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-velolove-accent focus:border-transparent outline-none transition-shadow resize-none"
						></textarea>
					</div>

					<button
						type="submit"
						disabled={submitting}
						class="w-full bg-velolove-accent text-white py-3 px-6 rounded-lg font-semibold hover:bg-velolove-accent/90 transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
					>
						{#if submitting}
							<span class="flex items-center justify-center gap-2">
								<svg class="animate-spin w-5 h-5" fill="none" viewBox="0 0 24 24">
									<circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
									<path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
								</svg>
								Sending...
							</span>
						{:else}
							{submitLabel}
						{/if}
					</button>
				</form>
			{/if}
		</div>
	</div>
</section>
