<script lang="ts">
	interface Props {
		calendarId?: string;
		title?: string;
	}

	let { calendarId = '', title = 'Upcoming Events' }: Props = $props();

	// Mock events for placeholder
	const mockEvents = [
		{
			id: 1,
			title: 'Youth Team Practice',
			date: 'Every Saturday',
			time: '9:00 AM - 11:00 AM',
			location: 'Local Trail System'
		},
		{
			id: 2,
			title: 'Elite Team Training',
			date: 'Every Tuesday & Thursday',
			time: '4:00 PM - 6:00 PM',
			location: 'Various Trails'
		},
		{
			id: 3,
			title: 'Trail Work Day',
			date: 'First Sunday of Month',
			time: '8:00 AM - 12:00 PM',
			location: 'Community Trails'
		},
		{
			id: 4,
			title: 'Parent Information Night',
			date: 'TBD',
			time: '6:30 PM - 8:00 PM',
			location: 'Community Center'
		}
	];
</script>

<section class="py-12 md:py-16">
	<div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
		<h2 class="font-heading font-bold text-3xl md:text-4xl text-center text-velolove-dark mb-8">
			{title}
		</h2>

		{#if calendarId}
			<!-- Google Calendar Embed -->
			<div class="aspect-video bg-white rounded-lg shadow-lg overflow-hidden">
				<iframe
					src="https://calendar.google.com/calendar/embed?src={calendarId}&ctz=America/Los_Angeles"
					title="VeloLove Calendar"
					class="w-full h-full"
					frameborder="0"
					scrolling="no"
				></iframe>
			</div>
		{:else}
			<!-- Mock Calendar / Event List -->
			<div class="bg-white rounded-lg shadow-lg p-6">
				<div class="space-y-4">
					{#each mockEvents as event}
						<div class="border-l-4 border-velolove-accent pl-4 py-3">
							<h3 class="font-heading font-semibold text-lg text-velolove-dark">
								{event.title}
							</h3>
							<div class="mt-1 space-y-1 text-sm text-gray-600">
								<p class="flex items-center gap-2">
									<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
									</svg>
									{event.date}
								</p>
								<p class="flex items-center gap-2">
									<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
									</svg>
									{event.time}
								</p>
								<p class="flex items-center gap-2">
									<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
									</svg>
									{event.location}
								</p>
							</div>
						</div>
					{/each}
				</div>
				<p class="mt-6 text-center text-sm text-gray-500">
					Calendar integration coming soon. Check back for updates!
				</p>
			</div>
		{/if}
	</div>
</section>
