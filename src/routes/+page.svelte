<script lang="ts">
	import Button from '$lib/components/Button.svelte';
	import Seo from '$lib/components/Seo.svelte';
	import { accompagnements } from '$lib/data/accompagnements';
	import { site } from '$lib/data/site';

	const highlights = accompagnements.slice(0, 4);
	const cities = [site.city, ...site.nearbyCities];

	const steps = [
		{ title: 'Vous choisissez un créneau', text: 'En ligne, en soirée la semaine. Vous recevez une confirmation par e-mail.' },
		{ title: 'On pratique ensemble', text: "Une heure chez vous ou en visio : respiration, détente musculaire, visualisation." },
		{ title: 'Vous gagnez en autonomie', text: 'Vous repartez avec des exercices simples à refaire seul, quand vous en avez besoin.' }
	];

	// Guided breathing: about one minute of 4 s inhale / 6 s exhale, matching the CSS `breathe` rhythm.
	const CYCLE = 10000;
	const INHALE = 4000;
	let guideWord = $state('');
	let pacer: HTMLDivElement;
	let timers: ReturnType<typeof setTimeout>[] = [];
	const guiding = $derived(guideWord !== '' && guideWord !== 'Merci. Comment vous sentez-vous ?');

	function stopGuide(message = '') {
		timers.forEach(clearTimeout);
		timers = [];
		guideWord = message;
	}

	function toggleGuide() {
		if (timers.length) return stopGuide();
		// Follow the bubble that is already breathing instead of restarting it: no jump.
		const phase = (pacer.getAnimations()[0]?.effect?.getComputedTiming().progress ?? 0) * CYCLE;
		let inhale = phase < INHALE;
		guideWord = inhale ? 'Inspirez…' : 'Expirez…';
		let at = (inhale ? INHALE : CYCLE) - phase;
		inhale = !inhale;
		// Stop at the end of an exhale, once a minute has passed.
		while (!(inhale && at >= 60000)) {
			const word = inhale ? 'Inspirez…' : 'Expirez…';
			timers.push(setTimeout(() => (guideWord = word), at));
			at += inhale ? INHALE : CYCLE - INHALE;
			inhale = !inhale;
		}
		timers.push(setTimeout(() => stopGuide('Merci. Comment vous sentez-vous ?'), at));
	}

	$effect(() => () => stopGuide());
</script>

<Seo
	title="Sophrologue à Charenton-le-Pont (94220) | La Bulle Calme"
	description="Fiona Benguigui, sophrologue à Charenton-le-Pont, vous accompagne pour le stress, le sommeil et les émotions. Séances en soirée et en visio le week-end."
/>

<section class="max-w-container-max mx-auto px-margin-mobile md:px-gutter grid md:grid-cols-[1.05fr_1fr] items-center gap-12 pt-16 pb-24">
	<div>
		<h1 class="font-medium text-secondary mb-5">{site.practitioner}, sophrologue à {site.city}</h1>
		<p class="font-headline-display text-headline-hero text-on-primary-fixed-variant mb-7">
			Retrouver le calme, une respiration à la fois.
		</p>
		<p class="text-lg text-on-surface-variant max-w-[34rem] mb-9">
			Stress, sommeil, émotions : je vous accompagne chez vous, dans l'est parisien, ou en visioconférence. Les
			séances ont lieu en soirée, de 18 h à 22 h.
		</p>
		<div class="flex flex-wrap gap-3">
			<Button href="/rendez-vous">Prendre rendez-vous</Button>
			<Button href="/pourquoi-consulter" variant="ghost">Découvrir la sophrologie</Button>
		</div>
	</div>

	<div class="relative grid place-items-center aspect-square w-full max-w-[560px] justify-self-center" class:guiding>
		<div class="breath-follow absolute inset-0 rounded-full bg-secondary-container opacity-50 animate-breathe" aria-hidden="true"></div>
		<div bind:this={pacer} class="absolute inset-[6%] rounded-full animate-breathe bg-primary-fixed [animation-delay:-0.4s]" aria-hidden="true"></div>
		<div class="breath-follow absolute inset-[13%] rounded-full bg-primary-container opacity-60 animate-breathe [animation-delay:-0.8s]" aria-hidden="true"></div>
		<div class="breath-follow relative w-[64%] aspect-square rounded-full overflow-hidden animate-breathe [animation-delay:-1.2s]">
				<img
					src="/fiona-benguigui-sophrologue-charenton.jpg"
					alt="Portrait de Fiona Benguigui, sophrologue"
					width="869"
					height="1390"
					fetchpriority="high"
					class="size-full object-cover object-[50%_18%]"
				/>
			</div>
		<div class="absolute -bottom-2 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2.5">
			<p class="font-headline-md text-headline-md text-on-primary-fixed-variant min-h-9" aria-live="polite">{guideWord}</p>
			<Button variant="secondary" onclick={toggleGuide}>
				{guiding ? 'Arrêter' : 'Respirer une minute avec moi'}
			</Button>
		</div>
	</div>
</section>

<section class="py-24 md:py-30">
	<div class="max-w-container-max mx-auto px-margin-mobile md:px-gutter grid md:grid-cols-[1fr_1.6fr] gap-16 items-start">
		<div class="md:sticky md:top-30">
			<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant">Pour quoi venir me voir&nbsp;?</h2>
			<p class="text-on-surface-variant max-w-[30rem] mt-4 mb-8">
				Chaque accompagnement part de ce que vous vivez aujourd'hui. On avance à votre rythme, séance après séance.
			</p>
			<Button href="/accompagnements" variant="ghost">Tous les accompagnements</Button>
		</div>
		<ul class="border-t border-outline-variant">
			{#each highlights as item, i (item.slug)}
				<li>
					<a href="/accompagnements#{item.slug}" class="group grid grid-cols-[18px_1fr] gap-5 py-7 px-2 border-b border-outline-variant transition-colors duration-200 hover:bg-surface-container-low">
						<span class="size-3.5 mt-2.5 rounded-full transition-transform duration-200 group-hover:scale-150 {i % 2 ? 'bg-tertiary-container' : 'bg-primary-container'}" aria-hidden="true"></span>
						<div>
							<h3 class="font-headline-md text-headline-md text-on-primary-fixed-variant mb-1.5">{item.title}</h3>
							<p class="text-on-surface-variant max-w-xl">{item.description}</p>
						</div>
					</a>
				</li>
			{/each}
		</ul>
	</div>
</section>

<section class="bg-primary text-on-primary rounded-[5rem] mx-3 md:mx-auto md:w-[min(1320px,100%-1.5rem)] py-24">
	<div class="max-w-container-max mx-auto px-margin-mobile md:px-gutter">
		<h2 class="font-headline-lg text-headline-lg">Comment se passe un accompagnement</h2>
		<p class="text-primary-fixed mt-4">Pas besoin de savoir méditer ni d'être souple. Il suffit d'être là.</p>
		<ol class="grid md:grid-cols-3 gap-10 mt-14">
			{#each steps as step, i (step.title)}
				<li>
					<span class="grid place-items-center size-13 rounded-full bg-primary-fixed text-on-primary-fixed-variant font-headline-md text-headline-md mb-5" aria-hidden="true">{i + 1}</span>
					<h3 class="font-headline-md text-headline-md mb-2">{step.title}</h3>
					<p class="text-primary-fixed">{step.text}</p>
				</li>
			{/each}
		</ol>
	</div>
</section>

<section class="py-24 md:py-30">
	<div class="max-w-container-max mx-auto px-margin-mobile md:px-gutter grid md:grid-cols-[1.2fr_1fr] gap-16 items-center">
		<div>
			<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant">Je viens jusqu'à vous</h2>
			<p class="text-on-surface-variant max-w-[30rem] mt-4">
				Séances à domicile à Charenton-le-Pont et dans les communes voisines. Le week-end, en visioconférence ou à
				domicile, sur rendez-vous.
			</p>
			<ul class="flex flex-wrap gap-2.5 mt-8">
				{#each cities as city, i (city)}
					<li class="px-4 py-2 rounded-full text-[15px] {i === 0 ? 'bg-primary text-on-primary font-semibold' : 'bg-surface-container-low shadow-[inset_0_0_0_1px_var(--color-outline-variant)]'}">{city}</li>
				{/each}
			</ul>
		</div>
		<div class="bg-secondary-container rounded-[3rem] p-12">
			<dl class="grid gap-5">
				<div><dt class="text-sm text-secondary">En semaine</dt><dd class="text-lg">{site.weekdayHours}</dd></div>
				<div><dt class="text-sm text-secondary">Téléphone</dt><dd class="text-lg"><a class="underline underline-offset-4 decoration-secondary" href={site.phoneHref}>{site.phoneDisplay}</a></dd></div>
				<div><dt class="text-sm text-secondary">E-mail</dt><dd class="text-lg"><a class="underline underline-offset-4 decoration-secondary" href={site.emailHref}>{site.email}</a></dd></div>
				<div><dt class="text-sm text-secondary">Instagram</dt><dd class="text-lg"><a class="underline underline-offset-4 decoration-secondary" href={site.instagramUrl} target="_blank" rel="noopener noreferrer">@labullecalme</a></dd></div>
			</dl>
		</div>
	</div>
</section>

<section class="py-24 md:py-30">
	<div class="max-w-2xl mx-auto px-margin-mobile grid justify-items-center gap-6 text-center">
		<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant">Prêt à prendre soin de vous&nbsp;?</h2>
		<p class="text-on-surface-variant max-w-[26rem]">Choisissez un créneau en soirée. Vous recevez une confirmation par e-mail.</p>
		<Button href="/rendez-vous">Prendre rendez-vous</Button>
	</div>
</section>
