<script lang="ts">
	const playlists = [
		{ title: 'June Devlog', id: 'PLuMKooiO8m2PN1IuF5Yre405Zv6gfo0w6' },
		{ title: 'May Devlog', id: 'PLuMKooiO8m2MymRFuTD5_hfRfX4lRzRkq' },
		{ title: 'April Devlog', id: 'PLuMKooiO8m2OqfvDt_FjWNRUUqI3u9IQX' },
		{ title: 'March Devlog', id: 'PLuMKooiO8m2NuaJu0DW1Ozowh4MwHO9fg' },
		{ title: 'February Devlog', id: 'PLuMKooiO8m2O-HPvf4UmG23ahe1X5PUlg' },
		{ title: 'January Devlog', id: 'PLuMKooiO8m2OT8WiAQEq8M45Vjg4SDf8V' }
	];

	let loaded = $state<Record<string, boolean>>({});
</script>

<svelte:head>
	<link rel="preconnect" href="https://www.youtube-nocookie.com" />
	<link rel="preconnect" href="https://i.ytimg.com" />
</svelte:head>

<div class="container mx-auto mb-8">
	<h2 class="text-xl font-bold mb-2">Game Development Streams</h2>

	<div class="mb-6">
		<p class="mb-3">Watch me program my new game live on twitch:
			<a href="https://twitch.tv/findingfocusdev" class="inline-block px-2 py-2 border-0 border-black bg-purple-800 text-white font-medium rounded-xl shadow-md hover:bg-purple-700 transition duration-300 hover:scale-[1.03]">Twitch</a>
		</p>

		<p class="mb-3">Visit my YouTube channel for all my coding streams:
			<a href="https://youtube.com/findingfocus" class="inline-block px-2 py-2 border-0 border-black bg-red-700 text-white font-medium rounded-xl shadow-md hover:bg-red-600 transition duration-300 hover:scale-[1.03]">YouTube</a>
		</p>

		<p class="mb-3">Want to see how Tashio Tempo is built? Tune into my 24/7 devlog stream:
			<a href="https://tashio.tv" target="_blank" rel="noopener noreferrer" class="inline-block px-2 py-2 border-0 border-black bg-[#335b7f] text-white font-medium rounded-xl shadow-md hover:bg-[#2d4d6e] transition duration-300 hover:scale-[1.03]">TashioTV</a>
		</p>

		<p class="mb-6">Or check out my playlists down below!</p>
	</div>

	<div class="space-y-8">
		{#each playlists as playlist, i (playlist.id)}
			<div>
				<h3 class="text-xl font-semibold mb-3">{playlist.title}:</h3>
				<div
					class="w-full aspect-video relative rounded-lg overflow-hidden shadow-lg {!loaded[playlist.id] ? 'shimmer-placeholder' : ''}"
				>
					{#if !loaded[playlist.id]}
						<div aria-hidden="true" class="shimmer-sweep"></div>
					{/if}
					<iframe
						src="https://www.youtube-nocookie.com/embed/videoseries?list={playlist.id}"
						title="{playlist.title} YouTube playlist"
						frameborder="0"
						loading={i === 0 ? 'eager' : 'lazy'}
						referrerpolicy="strict-origin-when-cross-origin"
						allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
						allowfullscreen
						onload={() => (loaded[playlist.id] = true)}
						class="absolute inset-0 w-full h-full rounded-lg transition-opacity duration-300 ease-out {loaded[playlist.id] ? 'opacity-100' : 'opacity-0'}"
					></iframe>
				</div>
			</div>
		{/each}
	</div>
</div>
