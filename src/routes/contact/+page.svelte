<script lang="ts">
	import Button from '$lib/components/Button.svelte';
	import Seo from '$lib/components/Seo.svelte';
	import { site } from '$lib/data/site';

	const cities = [site.city, ...site.nearbyCities];
</script>

<Seo
	title="Contact et accès, sophrologue à Charenton-le-Pont | La Bulle Calme"
	description="Contactez Fiona Benguigui, sophrologue à Charenton-le-Pont. Rendez-vous en semaine de 18 h à 22 h et le week-end sur rendez-vous."
	path="/contact"
/>

<section class="max-w-container-max mx-auto px-margin-mobile md:px-gutter pt-16 pb-16 grid md:grid-cols-[1.3fr_1fr] gap-16 items-end">
	<h1 class="font-headline-display text-headline-hero text-on-primary-fixed-variant">Votre sophrologue à Charenton-le-Pont</h1>
	<p class="text-lg text-on-surface-variant max-w-md">
		Des horaires adaptés aux personnes disponibles en soirée. Le week-end, les séances ont lieu chez vous ou en
		visioconférence.
	</p>
</section>

<section class="max-w-container-max mx-auto px-margin-mobile md:px-gutter pb-24 grid md:grid-cols-2 gap-8">
	<div class="bg-secondary-container rounded-[3rem] p-12">
		<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant mb-8">Me contacter</h2>
		<address class="not-italic grid gap-5">
			<div><p class="text-sm text-secondary">Sophrologue</p><p class="text-lg">{site.practitioner} · {site.name}, {site.postalCode} {site.city}</p></div>
			<div><p class="text-sm text-secondary">Téléphone</p><p class="text-lg"><a class="underline underline-offset-4 decoration-secondary" href={site.phoneHref}>{site.phoneDisplay}</a></p></div>
			<div><p class="text-sm text-secondary">E-mail</p><p class="text-lg"><a class="underline underline-offset-4 decoration-secondary break-all" href={site.emailHref}>{site.email}</a></p></div>
			<div><p class="text-sm text-secondary">Instagram</p><p class="text-lg"><a class="underline underline-offset-4 decoration-secondary" href={site.instagramUrl} target="_blank" rel="noopener noreferrer">@labullecalme</a></p></div>
		</address>
	</div>

	<div class="bg-primary-fixed rounded-[3rem] p-12 flex flex-col">
		<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant mb-8">Horaires des séances</h2>
		<dl class="grid gap-6 mb-10">
			<div><dt class="font-headline-md text-headline-md text-on-primary-fixed-variant mb-1">En semaine</dt><dd class="text-on-surface-variant">{site.weekdayHours}, sur rendez-vous.</dd></div>
			<div><dt class="font-headline-md text-headline-md text-on-primary-fixed-variant mb-1">Le week-end</dt><dd class="text-on-surface-variant">{site.weekendHours}.</dd></div>
		</dl>
		<div class="mt-auto"><Button href="/rendez-vous">Choisir un créneau</Button></div>
	</div>
</section>

<section class="bg-surface-container-low py-24">
	<div class="max-w-container-max mx-auto px-margin-mobile md:px-gutter grid md:grid-cols-[1fr_1.2fr] gap-16 items-center">
		<div>
			<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant mb-5">Des séances à domicile dans le Val-de-Marne</h2>
			<p class="text-on-surface-variant max-w-md">
				Basée à Charenton-le-Pont (94), Fiona se déplace chez vous. Si vous préférez ne pas recevoir, la
				visioconférence permet de suivre une séance à distance.
			</p>
		</div>
		<ul class="flex flex-wrap gap-2.5">
			{#each cities as city, i (city)}
				<li class="px-4 py-2 rounded-full text-[15px] {i === 0 ? 'bg-primary text-on-primary font-semibold' : 'bg-surface shadow-[inset_0_0_0_1px_var(--color-outline-variant)]'}">{city}</li>
			{/each}
		</ul>
	</div>
</section>

<section class="py-24 text-center">
	<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant mb-4">Une question avant de réserver ?</h2>
	<p class="text-on-surface-variant mb-8">Appelez-moi ou écrivez-moi, nous échangerons sur votre besoin.</p>
	<div class="flex flex-wrap justify-center gap-3">
		<Button href={site.phoneHref}>Appeler Fiona</Button>
		<Button href={site.emailHref} variant="secondary">Envoyer un e-mail</Button>
	</div>
</section>
