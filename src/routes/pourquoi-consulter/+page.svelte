<script lang="ts">
	import Button from '$lib/components/Button.svelte';
	import Seo from '$lib/components/Seo.svelte';

	const pillars = [
		{
			title: 'La respiration',
			description: 'Apprendre à utiliser votre souffle comme une ancre pour apaiser instantanément votre système nerveux.'
		},
		{
			title: 'La détente musculaire',
			description: "Pratiquez des contractions musculaires pour libérer les tensions du corps."
		},
		{
			title: 'La visualisation',
			description: 'Sollicitez vos ressources positives pour améliorer votre quotidien.'
		}
	];

	const steps = [
		{ title: "L'accueil", description: "Un moment d'échange pour définir vos besoins du jour." },
		{ title: 'Relaxation', description: 'Exercices de respiration contrôlée et de détente musculaire douce.' },
		{ title: 'Visualisation', description: "Suggestion d'images positives guidées par ma voix." },
		{ title: 'Partage', description: 'Libération de la parole sur vos ressentis de la séance.' }
	];

	const audiences = [
		{ href: '/accompagnements#stress-anxiete', label: "Gestion du stress et de l'anxiété" },
		{ href: '/accompagnements#sommeil-fatigue', label: 'Amélioration du sommeil' },
		{ href: '/accompagnements#preparation-examens', label: 'Préparer une échéance : examen, permis, réunion' }
	];

	const faq = [
		{
			q: 'Combien de séances sont nécessaires ?',
			a: "Le nombre de séances varie selon votre objectif. En général, un protocole complet s'étale sur 8 à 12 séances, mais des bénéfices se font ressentir dès la première rencontre."
		},
		{
			q: 'Est-ce remboursé par la Sécurité sociale ?',
			a: "La sophrologie n'est pas remboursée par la Sécurité sociale, mais de plus en plus de mutuelles prennent en charge tout ou partie des séances. N'hésitez pas à vous renseigner auprès de la vôtre."
		},
		{
			q: 'Faut-il une tenue particulière ?',
			a: "Non, une tenue de ville confortable suffit. La sophrologie se pratique debout ou assis, rarement allongé, sans besoin de se changer ou d'utiliser de matériel spécifique."
		},
		{
			q: 'Quels sont les résultats attendus ?',
			a: 'Une meilleure gestion des émotions, une réduction du stress physique, un sommeil plus réparateur et une plus grande clarté mentale face aux défis quotidiens.'
		}
	];

	const faqJsonLd = {
		'@context': 'https://schema.org',
		'@type': 'FAQPage',
		mainEntity: faq.map((f) => ({
			'@type': 'Question',
			name: f.q,
			acceptedAnswer: { '@type': 'Answer', text: f.a }
		}))
	};
</script>

<Seo
	title="Pourquoi consulter une sophrologue à Charenton-le-Pont ? | La Bulle Calme"
	description="Découvrez la sophrologie, ses exercices de respiration et de détente, le déroulement d'une séance à Charenton-le-Pont et les réponses aux questions fréquentes."
	path="/pourquoi-consulter"
/>
<svelte:head>
	{@html `<script type="application/ld+json">${JSON.stringify(faqJsonLd)}</script>`}
</svelte:head>

<section class="max-w-container-max mx-auto px-margin-mobile md:px-gutter pt-16 pb-24 grid md:grid-cols-[1.3fr_1fr] gap-16 items-end">
	<h1 class="font-headline-display text-headline-hero text-on-primary-fixed-variant">Pourquoi consulter une sophrologue ?</h1>
	<p class="text-lg text-on-surface-variant max-w-md">
		La sophrologie est une méthode psychocorporelle conçue pour harmoniser le corps et l'esprit. Elle s'appuie sur la
		respiration, la détente musculaire et la visualisation positive.
	</p>
</section>

<section class="bg-surface-container-low py-24">
	<div class="max-w-container-max mx-auto px-margin-mobile md:px-gutter">
		<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant mb-14">Qu'est-ce que la sophrologie ?</h2>
		<ul class="grid md:grid-cols-3 gap-12">
			{#each pillars as p, i (p.title)}
				<li class="border-t border-outline-variant pt-7">
					<span class="block size-3.5 rounded-full mb-5 {i === 1 ? 'bg-tertiary-container' : 'bg-primary-container'}" aria-hidden="true"></span>
					<h3 class="font-headline-md text-headline-md text-on-primary-fixed-variant mb-3">{p.title}</h3>
					<p class="text-on-surface-variant">{p.description}</p>
				</li>
			{/each}
		</ul>
	</div>
</section>

<section class="py-24">
	<div class="max-w-container-max mx-auto px-margin-mobile md:px-gutter grid md:grid-cols-[1fr_1.4fr] gap-16 items-center">
		<div>
			<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant mb-4">Pour qui est-ce fait ?</h2>
			<p class="text-on-surface-variant max-w-md">
				La sophrologie est accessible à tous : enfant, adolescent, adulte ou senior. Les exercices s'adaptent à vos
				capacités et à vos besoins.
			</p>
		</div>
		<ul class="flex flex-wrap gap-3">
			{#each audiences as a, i (a.href)}
				<li>
					<a
						class="block px-5 py-3 rounded-full transition-colors duration-200 {i === 0
							? 'bg-primary text-on-primary hover:bg-on-primary-fixed-variant'
							: 'bg-surface-container-low shadow-[inset_0_0_0_1px_var(--color-outline-variant)] hover:bg-primary-fixed'}"
						href={a.href}>{a.label}</a
					>
				</li>
			{/each}
		</ul>
	</div>
</section>

<section class="mx-auto w-[min(1320px,100%-1.5rem)] bg-primary text-on-primary rounded-[5rem] py-24">
	<div class="max-w-container-max mx-auto px-margin-mobile md:px-gutter">
		<h2 class="font-headline-lg text-headline-lg">Le déroulement d'une séance</h2>
		<p class="text-primary-fixed mt-4">Un temps pour vous, d'environ une heure, structuré pour votre progression.</p>
		<ol class="grid md:grid-cols-4 gap-10 mt-14">
			{#each steps as s, i (s.title)}
				<li>
					<span class="grid place-items-center size-13 rounded-full bg-primary-fixed text-on-primary-fixed-variant font-headline-md text-headline-md mb-5" aria-hidden="true">{i + 1}</span>
					<h3 class="font-headline-md text-headline-md mb-2">{s.title}</h3>
					<p class="text-primary-fixed">{s.description}</p>
				</li>
			{/each}
		</ol>
	</div>
</section>

<section class="py-24">
	<div class="max-w-container-max mx-auto px-margin-mobile md:px-gutter grid md:grid-cols-[1fr_1.6fr] gap-16 items-start">
		<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant">Vos questions fréquentes</h2>
		<div class="border-t border-outline-variant">
			{#each faq as f (f.q)}
				<details class="faq group border-b border-outline-variant">
					<summary class="flex items-center justify-between gap-6 py-6 list-none cursor-pointer font-headline-md text-headline-md text-on-surface">
						{f.q}
						<span class="grid place-items-center size-9 shrink-0 rounded-full bg-secondary-container text-secondary text-xl transition-transform duration-300 ease-out group-open:rotate-45" aria-hidden="true">+</span>
					</summary>
					<p class="pb-7 pr-14 text-on-surface-variant">{f.a}</p>
				</details>
			{/each}
		</div>
	</div>
</section>

<section class="pb-24">
	<div class="max-w-2xl mx-auto px-margin-mobile grid justify-items-center gap-6 text-center">
		<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant">Envie d'essayer&nbsp;?</h2>
		<p class="text-on-surface-variant max-w-[26rem]">
			Réservez une première séance de découverte : nous définirons ensemble ce dont vous avez besoin.
		</p>
		<Button href="/rendez-vous">Prendre rendez-vous</Button>
	</div>
</section>
