<script>
	import favicon from '$lib/assets/Designer.png';
	import './main.css';

	let { children } = $props();
</script>

<svelte:head>
	<title>ANCHORFORGE DIGITAL | High-Performance Web Development</title>
	<meta
		name="description"
		content="We forge digital experiences that dominate. High-performance web development, aggressive aesthetics, and zero-bloat architecture."
	/>
	<meta name="viewport" content="width=device-width, initial-scale=1" />

	<!-- Open Graph / Facebook -->
	<meta property="og:type" content="website" />
	<meta property="og:title" content="ANCHORFORGE DIGITAL | High-Performance Web Development" />
	<meta
		property="og:description"
		content="We forge digital experiences that dominate. High-performance web development, aggressive aesthetics, and zero-bloat architecture."
	/>

	<!-- Twitter -->
	<meta property="twitter:card" content="summary_large_image" />
	<meta property="twitter:title" content="ANCHORFORGE DIGITAL | High-Performance Web Development" />
	<meta
		property="twitter:description"
		content="We forge digital experiences that dominate. High-performance web development, aggressive aesthetics, and zero-bloat architecture."
	/>

	<link rel="icon" href={favicon} />
</svelte:head>

{@render children()}
