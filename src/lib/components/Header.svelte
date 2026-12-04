<script lang="ts">
	import Button from '$lib/components/Button.svelte';
	import Logo from '$lib/components/Logo.svelte';

	const links = [
		{ href: '/', label: 'Accueil' },
		{ href: '/pourquoi-consulter', label: 'Pourquoi consulter ?' },
		{ href: '/accompagnements', label: 'Accompagnements' },
		{ href: '/a-propos', label: 'À propos' },
		{ href: '/contact', label: 'Contact' }
	];
	let { currentPath = '' }: { currentPath?: string } = $props();
</script>

<header class="site-header fixed top-0 w-full z-50 bg-surface/85 backdrop-blur-md">
	<nav
		aria-label="Navigation principale"
		class="max-w-container-max mx-auto px-margin-mobile md:px-gutter flex items-center justify-between gap-6 h-20"
	>
		<Logo />
		<ul class="hidden md:flex items-center gap-7 text-[15px]">
			{#each links as link (link.href)}
				<li>
					<a
						href={link.href}
						aria-current={currentPath === link.href ? 'page' : undefined}
						class="relative text-on-surface-variant hover:text-on-primary-fixed-variant aria-[current=page]:text-on-primary-fixed-variant"
					>
						{link.label}
						{#if currentPath === link.href}
							<!-- One shared view-transition-name: the browser slides this bar from the old link to the new one. -->
							<span class="nav-indicator absolute inset-x-0 -bottom-2 h-[3px] rounded-full bg-tertiary-container" aria-hidden="true"></span>
						{/if}
					</a>
				</li>
			{/each}
		</ul>
		<div class="flex items-center gap-2">
			<Button href="/rendez-vous">Prendre rendez-vous</Button>
			<details class="relative md:hidden">
				<summary class="list-none cursor-pointer p-2 rounded-full text-primary hover:bg-primary-fixed" aria-label="Ouvrir le menu">
					<span class="material-symbols-outlined block" aria-hidden="true">menu</span>
				</summary>
				<div class="absolute right-0 top-12 w-64 bg-surface rounded-2xl shadow-lg border border-outline-variant/40 p-3">
					{#each links as link (link.href)}
						<a
							href={link.href}
							aria-current={currentPath === link.href ? 'page' : undefined}
							class="block px-4 py-3 rounded-xl text-on-surface-variant hover:bg-surface-container-low aria-[current=page]:text-on-primary-fixed-variant aria-[current=page]:font-semibold"
						>
							{link.label}
						</a>
					{/each}
				</div>
			</details>
		</div>
	</nav>
</header>
