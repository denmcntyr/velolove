<script lang="ts">
	import { base } from '$app/paths';

	let mobileMenuOpen = $state(false);
	let activeDropdown = $state<string | null>(null);

	const navItems = [
		{
			label: 'About',
			href: `${base}/about`,
			dropdown: null
		},
		{
			label: 'Teams',
			href: '#',
			dropdown: [
				{ label: 'Youth Team (K-7th)', href: `${base}/youth-team` },
				{ label: 'Elite Team (8-12th)', href: `${base}/elite-team` }
			]
		},
		{
			label: 'Trail Advocacy',
			href: `${base}/trail-advocacy`,
			dropdown: null
		},
		{
			label: 'Resources',
			href: `${base}/resources`,
			dropdown: [
				{ label: 'Trail Maps', href: `${base}/trail-maps` },
				{ label: 'Trail Etiquette', href: `${base}/trail-etiquette` }
			]
		},
		{
			label: 'Sponsors',
			href: `${base}/sponsors`,
			dropdown: null
		}
	];

	function toggleDropdown(label: string) {
		activeDropdown = activeDropdown === label ? null : label;
	}

	function closeDropdowns() {
		activeDropdown = null;
	}
</script>

<svelte:window onclick={closeDropdowns} />

<header class="bg-velolove-primary text-white shadow-lg sticky top-0 z-50">
	<nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
		<div class="flex justify-between items-center h-16">
			<!-- Logo -->
			<a href="{base}/" class="flex items-center space-x-3">
				<div class="w-10 h-10 bg-velolove-accent rounded-full flex items-center justify-center">
					<span class="text-xl font-bold">VL</span>
				</div>
				<span class="font-heading font-bold text-xl hidden sm:block">VeloLove Youth Cycling</span>
				<span class="font-heading font-bold text-xl sm:hidden">VeloLove</span>
			</a>

			<!-- Desktop Navigation -->
			<div class="hidden md:flex items-center space-x-1">
				{#each navItems as item}
					{#if item.dropdown}
						<div class="relative">
							<button
								onclick={(e) => {
									e.stopPropagation();
									toggleDropdown(item.label);
								}}
								class="px-4 py-2 rounded-md hover:bg-velolove-primary/80 transition-colors flex items-center gap-1"
							>
								{item.label}
								<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
								</svg>
							</button>
							{#if activeDropdown === item.label}
								<!-- svelte-ignore a11y_no_static_element_interactions -->
								<!-- svelte-ignore a11y_click_events_have_key_events -->
								<div
									class="absolute top-full left-0 mt-1 bg-white text-velolove-dark rounded-md shadow-lg py-2 min-w-48"
									onclick={(e) => e.stopPropagation()}
								>
									{#each item.dropdown as subItem}
										<a
											href={subItem.href}
											class="block px-4 py-2 hover:bg-velolove-light transition-colors"
											onclick={closeDropdowns}
										>
											{subItem.label}
										</a>
									{/each}
								</div>
							{/if}
						</div>
					{:else}
						<a
							href={item.href}
							class="px-4 py-2 rounded-md hover:bg-velolove-primary/80 transition-colors"
						>
							{item.label}
						</a>
					{/if}
				{/each}
			</div>

			<!-- Mobile Menu Button -->
			<button
				class="md:hidden p-2 rounded-md hover:bg-velolove-primary/80"
				onclick={() => (mobileMenuOpen = !mobileMenuOpen)}
				aria-label="Toggle menu"
			>
				{#if mobileMenuOpen}
					<svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
					</svg>
				{:else}
					<svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
					</svg>
				{/if}
			</button>
		</div>

		<!-- Mobile Navigation -->
		{#if mobileMenuOpen}
			<div class="md:hidden py-4 border-t border-white/20">
				{#each navItems as item}
					{#if item.dropdown}
						<div class="py-2">
							<button
								onclick={() => toggleDropdown(item.label)}
								class="w-full text-left px-4 py-2 flex justify-between items-center hover:bg-velolove-primary/80"
							>
								{item.label}
								<svg
									class="w-4 h-4 transition-transform {activeDropdown === item.label ? 'rotate-180' : ''}"
									fill="none"
									stroke="currentColor"
									viewBox="0 0 24 24"
								>
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
								</svg>
							</button>
							{#if activeDropdown === item.label}
								<div class="pl-8 py-2 space-y-1">
									{#each item.dropdown as subItem}
										<a
											href={subItem.href}
											class="block py-2 hover:text-velolove-accent transition-colors"
											onclick={() => (mobileMenuOpen = false)}
										>
											{subItem.label}
										</a>
									{/each}
								</div>
							{/if}
						</div>
					{:else}
						<a
							href={item.href}
							class="block px-4 py-2 hover:bg-velolove-primary/80"
							onclick={() => (mobileMenuOpen = false)}
						>
							{item.label}
						</a>
					{/if}
				{/each}
			</div>
		{/if}
	</nav>
</header>
