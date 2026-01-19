<script lang="ts">
	import { page } from '$app/stores';
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Page Not Found - VeloLove Youth Cycling</title>
</svelte:head>

<div class="min-h-[60vh] flex items-center justify-center py-16 px-4">
	<div class="text-center max-w-md">
		<div class="w-24 h-24 bg-velolove-accent/20 rounded-full flex items-center justify-center mx-auto mb-6">
			<svg class="w-12 h-12 text-velolove-accent" fill="none" stroke="currentColor" viewBox="0 0 24 24">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.172 16.172a4 4 0 015.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
			</svg>
		</div>
		<h1 class="font-heading font-bold text-6xl text-velolove-primary mb-4">
			{$page.status}
		</h1>
		<h2 class="font-heading font-semibold text-2xl text-velolove-dark mb-4">
			{#if $page.status === 404}
				Page Not Found
			{:else}
				Something Went Wrong
			{/if}
		</h2>
		<p class="text-gray-600 mb-8">
			{#if $page.status === 404}
				Looks like this trail doesn't exist. Let's get you back on track!
			{:else}
				{$page.error?.message || 'An unexpected error occurred.'}
			{/if}
		</p>
		<div class="flex flex-wrap justify-center gap-4">
			<a
				href="{base}/"
				class="inline-flex items-center px-6 py-3 bg-velolove-primary text-white rounded-lg font-semibold hover:bg-velolove-primary/90 transition-colors"
			>
				<svg class="w-5 h-5 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
					<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
				</svg>
				Back to Home
			</a>
			<a
				href="{base}/resources"
				class="inline-flex items-center px-6 py-3 border-2 border-velolove-primary text-velolove-primary rounded-lg font-semibold hover:bg-velolove-primary hover:text-white transition-colors"
			>
				View Resources
			</a>
		</div>
	</div>
</div>
