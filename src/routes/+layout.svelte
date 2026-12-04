<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.ico';
	import Header from '$lib/components/Header.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import { buildLocalBusinessJsonLd, buildPersonJsonLd } from '$lib/data/site';
	import { page } from '$app/state';
	import { onNavigate } from '$app/navigation';
	import { dev } from '$app/environment';
	import { injectAnalytics } from '@vercel/analytics/sveltekit';

	injectAnalytics({ mode: dev ? 'development' : 'production' });

	let { children } = $props();
	const jsonLd = [buildLocalBusinessJsonLd(), buildPersonJsonLd()];

	// View Transitions: the nav indicator slides between links and the old page fades out.
	// Skipped on same-route navigations (?mois= on /rendez-vous) and where unsupported.
	onNavigate((navigation) => {
		if (!document.startViewTransition || navigation.from?.route.id === navigation.to?.route.id) return;
		return new Promise((resolve) => {
			document.startViewTransition(async () => {
				resolve();
				await navigation.complete;
			});
		});
	});
</script>

<svelte:head>
	<link rel="icon" type="image/x-icon" href={favicon} />
	{@html `<script type="application/ld+json">${JSON.stringify(jsonLd)}</script>`}
</svelte:head>

<a href="#main-content" class="sr-only-focusable fixed top-2 left-2 z-100 bg-primary text-on-primary px-4 py-2 rounded-lg">
	Aller au contenu principal
</a>
<Header currentPath={page.url.pathname} />
<main id="main-content" class="pt-20">
	<!-- Keyed on the route, not the URL: ?mois= changes on /rendez-vous keep the form state. -->
	{#key page.route.id}
		<div class="page-shell">
			{@render children()}
		</div>
	{/key}
</main>
<Footer />
