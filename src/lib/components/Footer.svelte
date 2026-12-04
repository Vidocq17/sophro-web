<script lang="ts">
	import Logo from '$lib/components/Logo.svelte';
	import { site } from '$lib/data/site';
</script>

<footer class="bg-surface-container-low w-full pt-16 pb-8 text-[15px] text-secondary">
	<div class="max-w-container-max mx-auto px-margin-mobile md:px-gutter grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-[1.4fr_1fr_1fr_1fr] gap-10">
		<div>
			<Logo />
			<p class="mt-4 max-w-xs">{site.practitioner}, sophrologue à {site.city} ({site.postalCode}).</p>
		</div>
		<div>
			<h2 class="font-semibold text-on-primary-fixed-variant mb-4">Le site</h2>
			<ul class="space-y-2">
				<li><a class="hover:text-on-primary-fixed-variant hover:underline" href="/pourquoi-consulter">Découvrir la sophrologie</a></li>
				<li><a class="hover:text-on-primary-fixed-variant hover:underline" href="/accompagnements">Mes accompagnements</a></li>
				<li><a class="hover:text-on-primary-fixed-variant hover:underline" href="/a-propos">À propos de Fiona</a></li>
				<li><a class="hover:text-on-primary-fixed-variant hover:underline" href="/rendez-vous">Prendre rendez-vous</a></li>
			</ul>
		</div>
		<div>
			<h2 class="font-semibold text-on-primary-fixed-variant mb-4">Contact</h2>
			<ul class="space-y-2">
				<li><a class="hover:text-on-primary-fixed-variant hover:underline" href={site.phoneHref}>{site.phoneDisplay}</a></li>
				<li><a class="hover:text-on-primary-fixed-variant hover:underline break-all" href={site.emailHref}>{site.email}</a></li>
				<li><a class="hover:text-on-primary-fixed-variant hover:underline" href="/contact">Accès et horaires</a></li>
			</ul>
		</div>
		<div>
			<h2 class="font-semibold text-on-primary-fixed-variant mb-4">Disponibilités</h2>
			<p class="mb-2">{site.weekdayHours}</p>
			<p>Week-end sur rendez-vous, à Charenton ou en visio.</p>
		</div>
	</div>
	<div class="max-w-container-max mx-auto px-margin-mobile md:px-gutter mt-12 pt-6 border-t border-outline-variant/60 text-sm space-y-1">
		<p>La sophrologie est une méthode d'accompagnement et ne se substitue pas à un avis ou à un traitement médical.</p>
		<p>© {new Date().getFullYear()} {site.name} · Sophrologue à Charenton-le-Pont</p>
	</div>
</footer>
