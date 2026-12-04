<script lang="ts">
	import { onMount } from 'svelte';
	import Button from '$lib/components/Button.svelte';
	import Seo from '$lib/components/Seo.svelte';
	import citations from '$lib/data/citations.json';

	let quoteIndex = $state(0);
	let previousIndex = $state(-1);

	onMount(() => {
		const interval = window.setInterval(() => {
			previousIndex = quoteIndex;
			quoteIndex = (quoteIndex + 1) % citations.length;
		}, 6000);
		return () => window.clearInterval(interval);
	});

	const values = [
		{
			title: 'Bienveillance',
			description:
				"Un accueil inconditionnel et sans jugement pour vous permettre d'être pleinement vous-même en toute sécurité."
		},
		{
			title: 'Rigueur',
			description:
				'Une pratique basée sur des protocoles éprouvés et une formation continue pour un accompagnement de haute qualité.'
		},
		{
			title: 'Épanouissement',
			description:
				'Vous transmettre les outils nécessaires pour que vous deveniez autonome dans votre quête de mieux-être.'
		}
	];

	const topics = [
		'Accompagnement personnalisé',
		'Amélioration du quotidien',
		'Gestion du stress',
		'Épanouissement personnel',
		'Gestion des émotions',
		'Estime de soi'
	];

	const timeline = [
		{
			period: '2025 - présent',
			title: 'Formation et début de mon activité professionnelle',
			description:
				'Accompagnement de particuliers et animation de séances collectives autour de la gestion des émotions.'
		},
	];
</script>

<Seo
	title="Fiona Benguigui, sophrologue à Charenton-le-Pont | La Bulle Calme"
	description="Découvrez Fiona Benguigui, sophrologue à Charenton-le-Pont, son approche bienveillante et sa pratique auprès des particuliers et des groupes."
	path="/a-propos"
/>

<section class="max-w-container-max mx-auto px-margin-mobile md:px-gutter pt-12 pb-24 grid md:grid-cols-[1fr_1.15fr] gap-16 items-center">
	<div class="relative grid place-items-center aspect-square w-full max-w-[520px]">
		<div class="absolute inset-0 rounded-full bg-primary-fixed opacity-60" aria-hidden="true"></div>
		<div class="absolute inset-[7%] rounded-full bg-primary-container opacity-60" aria-hidden="true"></div>
		<img
			src="/fiona-benguigui-sophrologue-charenton.jpg"
			alt="Fiona Benguigui, sophrologue à Charenton-le-Pont"
			width="869"
			height="1390"
			fetchpriority="high"
			loading="eager"
			decoding="async"
			class="relative w-[72%] aspect-square rounded-full object-cover object-[50%_18%]"
		/>
	</div>
	<div>
		<h1 class="font-headline-display text-headline-display text-on-primary-fixed-variant mb-6">Fiona Benguigui, sophrologue à Charenton-le-Pont</h1>
		<p class="text-lg text-on-surface-variant mb-8 max-w-xl">
			Sophrologue et passionnée par l'humain, j'aide les personnes à retrouver leur équilibre intérieur et à cultiver
			leur résilience face aux défis du quotidien. Mon approche mêle rigueur professionnelle et douceur bienveillante.
		</p>
		<ul class="flex flex-wrap gap-2.5">
			{#each topics as topic, i (topic)}
				<li class="px-4 py-2 rounded-full text-[15px] {i % 3 === 1 ? 'bg-primary-fixed text-on-primary-fixed-variant' : i % 3 === 2 ? 'bg-surface-container-low shadow-[inset_0_0_0_1px_var(--color-outline-variant)]' : 'bg-secondary-container text-secondary'}">{topic}</li>
			{/each}
		</ul>
	</div>
</section>

<section class="bg-surface-container-low py-20">
	<!-- All quotes share one grid cell: the block keeps the tallest quote's height, so nothing below jumps.
	     The leaving quote drifts up while the next one rises in; they cross-fade under a light blur. -->
	<div class="grid max-w-3xl mx-auto px-margin-mobile text-center">
		{#each citations as quote, i (i)}
			<figure
				aria-hidden={i !== quoteIndex}
				class="[grid-area:1/1] self-center transition-[opacity,transform,filter,visibility] ease-(--ease-sophro) {i === quoteIndex
					? 'opacity-100 translate-y-0 blur-none duration-700 delay-200'
					: `invisible opacity-0 blur-[3px] duration-500 ${i === previousIndex ? '-translate-y-2' : 'translate-y-2'}`}"
			>
				<blockquote class="font-headline-lg text-headline-lg text-on-primary-fixed-variant mb-5">« {quote.text} »</blockquote>
				<figcaption class="text-secondary">{quote.author}</figcaption>
			</figure>
		{/each}
	</div>
</section>

<section class="py-24">
	<div class="max-w-container-max mx-auto px-margin-mobile md:px-gutter">
		<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant mb-14">Ma philosophie et mes valeurs</h2>
		<ul class="grid md:grid-cols-3 gap-12">
			{#each values as v, i (v.title)}
				<li class="border-t border-outline-variant pt-7">
					<span class="block size-3.5 rounded-full mb-5 {i === 1 ? 'bg-tertiary-container' : 'bg-primary-container'}" aria-hidden="true"></span>
					<h3 class="font-headline-md text-headline-md text-on-primary-fixed-variant mb-3">{v.title}</h3>
					<p class="text-on-surface-variant">{v.description}</p>
				</li>
			{/each}
		</ul>
	</div>
</section>

<section class="pb-24">
	<div class="max-w-container-max mx-auto px-margin-mobile md:px-gutter grid md:grid-cols-[1fr_1.6fr] gap-16">
		<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant">Mon parcours</h2>
		<ol class="border-t border-outline-variant">
			{#each timeline as item (item.title)}
				<li class="py-8 border-b border-outline-variant">
					<p class="text-secondary mb-2">{item.period}</p>
					<h3 class="font-headline-md text-headline-md text-on-primary-fixed-variant mb-2">{item.title}</h3>
					<p class="text-on-surface-variant max-w-xl">{item.description}</p>
				</li>
			{/each}
		</ol>
	</div>
</section>

<section class="pb-24">
	<div class="mx-auto w-[min(1320px,100%-1.5rem)] bg-primary text-on-primary rounded-[5rem] py-20 px-margin-mobile">
		<div class="max-w-2xl mx-auto text-center">
			<h2 class="font-headline-lg text-headline-lg mb-5">Faisons connaissance</h2>
			<p class="text-lg text-primary-fixed mb-9">
				Chaque séance est un pas de plus vers une vie plus sereine. Prenons le temps d'échanger sur vos besoins.
			</p>
			<Button href="/rendez-vous" variant="secondary">Prendre rendez-vous en ligne</Button>
		</div>
	</div>
</section>
