<script lang="ts">
	import { page } from '$app/state';
	import Button from '$lib/components/Button.svelte';
	import { site } from '$lib/data/site';
</script>

<svelte:head>
	<title>Un imprévu est survenu | La Bulle Calme</title>
	<meta name="robots" content="noindex" />
</svelte:head>

<section class="min-h-[70vh] grid place-items-center px-margin-mobile py-16">
	<div class="w-[min(600px,100%)] aspect-square rounded-full grid place-content-center justify-items-center gap-6 p-[12%] text-center bg-primary-fixed">
		<h1 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant">
			{page.status === 404 ? 'Cette page reste introuvable' : 'Un imprévu est survenu'}
		</h1>
		<p class="text-on-surface-variant max-w-sm">
			{page.status === 404
				? "La page demandée n'existe pas ou a été déplacée."
				: 'Vous pouvez réessayer dans quelques instants ou envoyer directement un message à Fiona.'}
		</p>
		<div class="flex flex-wrap justify-center gap-3">
			<Button href="/">Retour à l'accueil</Button>
			<Button href={site.phoneHref.replace('tel:', 'sms:')} variant="secondary">Envoyer un SMS</Button>
		</div>
	</div>
</section>
