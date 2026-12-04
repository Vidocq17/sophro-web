<script lang="ts">
	import { enhance } from '$app/forms';
	import Seo from '$lib/components/Seo.svelte';
	import { site } from '$lib/data/site';
	import type { PageData, ActionData } from './$types';

	let { data, form }: { data: PageData; form: ActionData } = $props();

	const sessionTypeInfo = {
		individuelle: { label: 'Séance Individuelle', description: 'Accompagnement personnalisé', price: '60€', duration: '1 heure' },
		collective: { label: 'Séance Collective', description: 'Énergie et partage de groupe', price: '20€', duration: '1h15' }
	} as const;

	const formatInfo = {
		visio: { label: 'Visioconférence' },
		présentiel: { label: 'À domicile' }
	} as const;

	let selectedType = $state<'individuelle' | 'collective'>('individuelle');
	let selectedFormat = $state<'visio' | 'présentiel'>('visio');
	let selectedSlotId = $state<string | null>(null);
	let submitting = $state(false);

	function enhanceBooking() {
		submitting = true;
		return async ({ update }: { update: () => Promise<void> }) => {
			try {
				await update();
			} finally {
				submitting = false;
			}
		};
	}

	const slotsByDate = $derived(
		data.slots
			.reduce<Record<string, typeof data.slots>>((acc, slot) => {
				(acc[slot.date] ??= []).push(slot);
				return acc;
			}, {})
	);

	let selectedDate = $state<string | null>(null);
	$effect(() => {
		const dates = Object.keys(slotsByDate);
		if (!selectedDate || !dates.includes(selectedDate)) {
			selectedDate = dates[0] ?? null;
		}
	});

	function previousMonth() {
		const [y, m] = data.month.split('-').map(Number);
		const d = new Date(y, m - 2, 1);
		return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`;
	}
	function nextMonth() {
		const [y, m] = data.month.split('-').map(Number);
		const d = new Date(y, m, 1);
		return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`;
	}
</script>

<Seo
	title="Rendez-vous sophrologie à Charenton-le-Pont | La Bulle Calme"
	description="Réservez votre séance avec Fiona Benguigui, sophrologue à Charenton-le-Pont : rendez-vous en soirée la semaine, à Charenton ou en visio le week-end."
	path="/rendez-vous"
/>

<section class="max-w-container-max mx-auto px-margin-mobile md:px-gutter pt-16 pb-14 grid md:grid-cols-[1.3fr_1fr] gap-16 items-end">
	<h1 class="font-headline-display text-headline-display text-on-primary-fixed-variant">Prenez rendez-vous avec votre sophrologue à Charenton</h1>
	<p class="text-lg text-on-surface-variant max-w-md">
		Choisissez votre créneau pour une séance à Charenton-le-Pont ou en visioconférence selon les disponibilités.
	</p>
</section>

{#if data.slotsUnavailable}
	<section class="max-w-2xl mx-auto px-margin-mobile md:px-gutter pb-24">
		<div role="alert" class="bg-secondary-container rounded-[3rem] p-12 text-center">
			<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant mb-4">Créneaux momentanément indisponibles</h2>
			<p class="text-on-surface-variant mb-7">
				Envoyez un message au <a class="font-semibold text-primary hover:underline" href={site.phoneHref.replace('tel:', 'sms:')}>{site.phoneDisplay}</a>
				pour prendre rendez-vous.
			</p>
			<a class="inline-flex items-center justify-center min-h-12 px-6 rounded-full bg-primary text-on-primary font-semibold hover:bg-on-primary-fixed-variant" href={site.phoneHref.replace('tel:', 'sms:')}>
				Envoyer un SMS
			</a>
		</div>
	</section>
{:else}
<section class="max-w-container-max mx-auto px-margin-mobile md:px-gutter">
	<div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
		<div class="lg:col-span-5 space-y-6">
			<fieldset class="bg-primary-fixed p-8 rounded-[2.5rem]">
				<legend class="float-left w-full font-headline-md text-headline-md text-on-primary-fixed-variant mb-5">Type de séance</legend>
				{#each Object.entries(sessionTypeInfo) as [value, info] (value)}
					<label
						class="flex items-center p-5 mb-3 last:mb-0 bg-surface rounded-[1.5rem] cursor-pointer transition-shadow duration-200 has-focus-visible:outline-2 has-focus-visible:outline-primary {selectedType === value
							? 'shadow-[inset_0_0_0_2px_var(--color-primary)]'
							: 'shadow-[inset_0_0_0_1px_var(--color-outline-variant)]'}"
					>
						<input class="sr-only" type="radio" name="sessionTypeChoice" value={value} bind:group={selectedType} />
						<span class="flex-1">
							<span class="block font-headline-md text-xl text-on-surface">{info.label}</span>
							<span class="block text-sm text-on-surface-variant mt-1">{info.description}</span>
						</span>
						<span class="text-right">
							<span class="block font-headline-md text-xl text-on-primary-fixed-variant tabular-nums">{info.price}</span>
							<span class="block text-xs text-on-surface-variant">{info.duration}</span>
						</span>
					</label>
				{/each}
			</fieldset>

			<fieldset class="bg-primary-fixed p-8 rounded-[2.5rem]">
				<legend class="float-left w-full font-headline-md text-headline-md text-on-primary-fixed-variant mb-5">Format</legend>
				{#each Object.entries(formatInfo) as [value, info] (value)}
					<label
						class="flex items-center p-5 mb-3 last:mb-0 bg-surface rounded-[1.5rem] cursor-pointer transition-shadow duration-200 has-focus-visible:outline-2 has-focus-visible:outline-primary {selectedFormat === value
							? 'shadow-[inset_0_0_0_2px_var(--color-primary)]'
							: 'shadow-[inset_0_0_0_1px_var(--color-outline-variant)]'}"
					>
						<input class="sr-only" type="radio" name="formatChoice" value={value} bind:group={selectedFormat} />
						<span class="flex-1 font-headline-md text-xl text-on-surface">{info.label}</span>
					</label>
				{/each}
			</fieldset>
		</div>

		<div class="lg:col-span-7 bg-surface-container-lowest shadow-[inset_0_0_0_1px_var(--color-outline-variant)] rounded-[2.5rem] overflow-hidden">
			<div class="p-8 border-b border-outline-variant flex items-center justify-between">
				<div>
					<h2 class="font-headline-md text-headline-md text-on-primary-fixed-variant">Choisir une date</h2>
					<p class="text-sm text-on-surface-variant">Disponibilités pour {data.month}</p>
				</div>
				<div class="flex gap-2">
					<a href="?mois={previousMonth()}" class="grid place-items-center size-11 rounded-full hover:bg-primary-fixed transition-colors" aria-label="Mois précédent">
						<span class="material-symbols-outlined" aria-hidden="true">chevron_left</span>
					</a>
					<a href="?mois={nextMonth()}" class="grid place-items-center size-11 rounded-full hover:bg-primary-fixed transition-colors" aria-label="Mois suivant">
						<span class="material-symbols-outlined" aria-hidden="true">chevron_right</span>
					</a>
				</div>
			</div>
			<div class="p-8">
				{#if Object.keys(slotsByDate).length === 0}
					<p class="text-on-surface-variant">Aucun créneau disponible pour ce mois. Essayez le mois suivant.</p>
				{:else}
					<div class="flex flex-wrap gap-3 mb-8" role="list" aria-label="Dates disponibles">
						{#each Object.keys(slotsByDate) as date (date)}
							<button
								type="button"
								class="px-4 py-2.5 rounded-full font-medium transition-colors duration-200 {selectedDate === date
									? 'bg-primary text-on-primary'
									: 'shadow-[inset_0_0_0_1px_var(--color-outline-variant)] text-on-surface-variant hover:bg-primary-fixed'}"
								onclick={() => (selectedDate = date)}
								aria-pressed={selectedDate === date}
							>
								{new Date(date).toLocaleDateString('fr-FR', { weekday: 'short', day: 'numeric', month: 'short' })}
							</button>
						{/each}
					</div>

					{#if selectedDate}
						<p class="text-on-surface mb-4">
							Créneaux disponibles pour le {new Date(selectedDate).toLocaleDateString('fr-FR', {
								weekday: 'long',
								day: 'numeric',
								month: 'long'
							})}
						</p>
						<div class="flex flex-wrap gap-3" role="radiogroup" aria-label="Heure du rendez-vous">
							{#each slotsByDate[selectedDate] as slot (slot.id)}
								<button
									type="button"
									class="px-6 py-2.5 rounded-full font-medium tabular-nums transition-colors duration-200 {selectedSlotId === slot.id
										? 'bg-secondary-container text-secondary shadow-[inset_0_0_0_2px_var(--color-secondary)]'
										: 'shadow-[inset_0_0_0_1px_var(--color-outline-variant)] text-on-surface-variant hover:bg-primary-fixed'}"
									onclick={() => (selectedSlotId = slot.id)}
									aria-pressed={selectedSlotId === slot.id}
								>
									{slot.start_time.slice(0, 5)}
								</button>
							{/each}
						</div>
					{/if}
				{/if}
			</div>
		</div>
	</div>
</section>

<section class="max-w-container-max mx-auto px-margin-mobile md:px-gutter mt-16 mb-24">
	<div class="bg-surface-container-low p-12 rounded-[3rem] max-w-2xl mx-auto">
		<h2 class="font-headline-lg text-headline-lg text-on-primary-fixed-variant mb-8">Informations personnelles</h2>

		{#if form?.success}
			<p role="status" class="p-5 rounded-[1.5rem] bg-primary-container text-on-primary-container">
				{#if form.emailSent}
					Merci ! Votre demande de rendez-vous a bien été enregistrée, un email de confirmation vous a été envoyé.
				{:else}
					Votre demande de rendez-vous a bien été enregistrée. L'email n'a pas pu être envoyé, mais Fiona a bien reçu votre demande.
				{/if}
			</p>
		{:else}
			<form method="POST" action="?/book" use:enhance={enhanceBooking} aria-busy={submitting}>
				{#if form?.bookingUnavailable}
					<div role="alert" class="p-5 rounded-[1.5rem] bg-secondary-container text-on-secondary-container mb-6">
						La réservation en ligne est momentanément indisponible. Envoyez un message au
						<a class="font-semibold underline" href={site.phoneHref.replace('tel:', 'sms:')}>{site.phoneDisplay}</a>.
					</div>
				{/if}
				<input type="hidden" name="slotId" value={selectedSlotId ?? ''} />
				<input type="hidden" name="sessionType" value={selectedType} />
				<input type="hidden" name="format" value={selectedFormat} />
				{#if form?.errors?.slotId}
					<p role="alert" class="text-error text-sm mb-4">{form.errors.slotId}</p>
				{/if}

				<div class="grid grid-cols-2 gap-4 mb-6">
					<div>
						<label class="block text-sm font-medium text-secondary mb-1.5" for="firstName">Prénom</label>
						<input id="firstName" name="firstName" value={form?.values?.firstName ?? ''} class="w-full bg-surface rounded-2xl px-4 py-3 shadow-[inset_0_0_0_1px_var(--color-outline-variant)] focus:outline-2 focus:outline-primary" type="text" autocomplete="given-name" required />
						{#if form?.errors?.firstName}<p role="alert" class="text-error text-sm mt-1">{form.errors.firstName}</p>{/if}
					</div>
					<div>
						<label class="block text-sm font-medium text-secondary mb-1.5" for="lastName">Nom</label>
						<input id="lastName" name="lastName" value={form?.values?.lastName ?? ''} class="w-full bg-surface rounded-2xl px-4 py-3 shadow-[inset_0_0_0_1px_var(--color-outline-variant)] focus:outline-2 focus:outline-primary" type="text" autocomplete="family-name" required />
						{#if form?.errors?.lastName}<p role="alert" class="text-error text-sm mt-1">{form.errors.lastName}</p>{/if}
					</div>
				</div>

				<div class="mb-6">
					<label class="block text-sm font-medium text-secondary mb-1.5" for="email">Email</label>
					<input id="email" name="email" value={form?.values?.email ?? ''} class="w-full bg-surface rounded-2xl px-4 py-3 shadow-[inset_0_0_0_1px_var(--color-outline-variant)] focus:outline-2 focus:outline-primary" type="email" autocomplete="email" required />
					{#if form?.errors?.email}<p role="alert" class="text-error text-sm mt-1">{form.errors.email}</p>{/if}
				</div>

				<div class="mb-6">
					<label class="block text-sm font-medium text-secondary mb-1.5" for="phone">Téléphone</label>
					<input id="phone" name="phone" value={form?.values?.phone ?? ''} class="w-full bg-surface rounded-2xl px-4 py-3 shadow-[inset_0_0_0_1px_var(--color-outline-variant)] focus:outline-2 focus:outline-primary" type="tel" autocomplete="tel" required />
					{#if form?.errors?.phone}<p role="alert" class="text-error text-sm mt-1">{form.errors.phone}</p>{/if}
				</div>

				<div class="mb-6">
					<label class="block text-sm font-medium text-secondary mb-1.5" for="message">Message ou besoins spécifiques (facultatif)</label>
					<textarea id="message" name="message" class="w-full bg-surface rounded-2xl px-4 py-3 shadow-[inset_0_0_0_1px_var(--color-outline-variant)] focus:outline-2 focus:outline-primary" rows="3">{form?.values?.message ?? ''}</textarea>
				</div>

				<button class="w-full min-h-14 bg-primary text-on-primary rounded-full font-label-md text-label-md hover:bg-on-primary-fixed-variant transition-[background-color,transform] duration-200 active:scale-[0.98] disabled:opacity-60 disabled:cursor-wait" type="submit" disabled={submitting}>
					{submitting ? 'Confirmation en cours…' : 'Confirmer le rendez-vous'}
				</button>
			</form>
		{/if}
	</div>
</section>
{/if}
