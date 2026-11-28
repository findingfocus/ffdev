<script lang="ts">
	import { onMount } from 'svelte';

	interface Props {
		src: string;
		alt: string;
		srcset?: string;
		sizes?: string;
		width?: number;
		height?: number;
		id?: string;
		class?: string;
		imgClass?: string;
		loading?: 'eager' | 'lazy';
		fetchpriority?: 'high' | 'low' | 'auto';
	}

	let {
		src,
		alt,
		srcset,
		sizes,
		width,
		height,
		id,
		class: wrapperClass = '',
		imgClass = 'w-full h-auto block',
		loading = 'eager',
		fetchpriority = 'auto'
	}: Props = $props();

	let loaded = $state(false);
	let imgEl: HTMLImageElement | undefined = $state();
	let positionClass = $derived(
		/\b(absolute|fixed|sticky)\b/.test(wrapperClass) ? '' : 'relative'
	);
	let hasCustomBg = $derived(/\bbg-/.test(wrapperClass));
	let showPlaceholder = $derived(!loaded && !hasCustomBg);

	function reveal() {
		if (!imgEl) {
			loaded = true;
			return;
		}
		if (typeof imgEl.decode === 'function') {
			imgEl
				.decode()
				.catch(() => {})
				.finally(() => {
					loaded = true;
				});
		} else {
			loaded = true;
		}
	}

	onMount(() => {
		if (imgEl?.complete && imgEl.naturalWidth > 0) {
			reveal();
		}
	});
</script>

<div
	class="{positionClass} overflow-hidden {showPlaceholder ? 'shimmer-placeholder' : ''} {wrapperClass}"
>
	{#if showPlaceholder}
		<div aria-hidden="true" class="shimmer-sweep"></div>
	{/if}
	<img
		bind:this={imgEl}
		{id}
		{src}
		{srcset}
		{sizes}
		{alt}
		{width}
		{height}
		{loading}
		{fetchpriority}
		decoding="async"
		onload={reveal}
		class="transition-[opacity,transform] duration-300 ease-out {loaded ? 'opacity-100 scale-100' : 'opacity-0 scale-[1.01]'} {imgClass}"
	/>
</div>
