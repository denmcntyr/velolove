<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import Header from '$lib/components/Header.svelte';
	import Footer from '$lib/components/Footer.svelte';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700&family=Open+Sans:wght@400;500;600&display=swap"
		rel="stylesheet"
	/>
	<title>VeloLove Youth Cycling</title>
	<meta name="description" content="Building community through youth cycling. VeloLove develops young riders, promotes trail stewardship, and fosters a love for mountain biking." />
</svelte:head>

<div class="min-h-screen flex flex-col bg-velolove-light">
	<Header />
	<main class="flex-1">
		{@render children()}
	</main>
	<Footer />
</div>
