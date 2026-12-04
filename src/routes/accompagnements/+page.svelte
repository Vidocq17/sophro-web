<script lang="ts">
	import Button from '$lib/components/Button.svelte';
	import Seo from '$lib/components/Seo.svelte';
	import { accompagnements } from '$lib/data/accompagnements';
</script>

<Seo
	title="Accompagnements en sophrologie à Charenton-le-Pont | La Bulle Calme"
	description="Sophrologie à Charenton-le-Pont pour le stress, le sommeil, les émotions, le burn-out, les examens, les enfants et adolescents."
	path="/accompagnements"
/>

<section class="max-w-container-max mx-auto px-margin-mobile md:px-gutter pt-16 pb-24 grid md:grid-cols-[1fr_1.6fr] gap-16 items-start">
	<div class="md:sticky md:top-30">
		<h1 class="font-headline-display text-headline-display text-on-primary-fixed-variant mb-6">
			Accompagnements en sophrologie à Charenton-le-Pont
		</h1>
		<p class="text-lg text-on-surface-variant max-w-md mb-8">
			Chaque parcours est unique. Voici comment la sophrologie peut vous aider à traverser les différentes étapes de
			votre vie.
		</p>
		<Button href="/rendez-vous">Prendre rendez-vous</Button>
	</div>

	<ul class="border-t border-outline-variant">
		{#each accompagnements as a, i (a.slug)}
			<li id={a.slug} class="scroll-mt-28 grid grid-cols-[18px_1fr] gap-5 py-9 px-2 border-b border-outline-variant">
				<span class="size-3.5 mt-3 rounded-full {i % 2 ? 'bg-tertiary-container' : 'bg-primary-container'}" aria-hidden="true"></span>
				<div>
					<h2 class="font-headline-md text-headline-md text-on-primary-fixed-variant mb-2">{a.title}</h2>
					<p class="text-on-surface-variant max-w-xl mb-4">{a.description}</p>
					<a href="/rendez-vous" class="font-semibold text-primary underline decoration-tertiary-container decoration-2 underline-offset-[6px] hover:decoration-primary">
						Réserver pour cet accompagnement
					</a>
				</div>
			</li>
		{/each}
	</ul>
</section>

<section class="pb-24">
	<div class="mx-auto w-[min(1320px,100%-1.5rem)] bg-primary text-on-primary rounded-[5rem] py-20 px-margin-mobile">
		<div class="max-w-2xl mx-auto text-center">
			<h2 class="font-headline-lg text-headline-lg mb-5">Par où commencer&nbsp;?</h2>
			<p class="text-lg text-primary-fixed mb-9">
				Chaque accompagnement débute par une séance de découverte pour définir vos besoins et vos objectifs.
			</p>
			<Button href="/rendez-vous" variant="secondary">Réserver une première séance</Button>
		</div>
	</div>
</section>
