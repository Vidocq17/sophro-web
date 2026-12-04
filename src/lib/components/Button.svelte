<script lang="ts">
	let {
		href = undefined,
		variant = 'primary',
		type = 'button',
		class: extraClass = '',
		children,
		...rest
	}: {
		href?: string;
		variant?: 'primary' | 'secondary' | 'ghost';
		type?: 'button' | 'submit';
		class?: string;
		children: import('svelte').Snippet;
		onclick?: (event: MouseEvent) => void;
		disabled?: boolean;
	} = $props();

	const base =
		'inline-flex items-center justify-center min-h-12 px-6 rounded-full font-label-md text-label-md whitespace-nowrap transition-[background-color,box-shadow,transform] duration-200 ease-out active:scale-[0.97] active:duration-100';
	const variants = {
		primary: 'bg-primary text-on-primary hover:bg-on-primary-fixed-variant',
		secondary: 'bg-secondary-container text-secondary hover:bg-tertiary-container',
		ghost: 'text-on-primary-fixed-variant shadow-[inset_0_0_0_1.5px_var(--color-primary-container)] hover:bg-primary-fixed'
	};
</script>

{#if href}
	<a {href} {...rest} class="{base} {variants[variant]} {extraClass}">
		{@render children()}
	</a>
{:else}
	<button {type} {...rest} class="{base} {variants[variant]} {extraClass}">
		{@render children()}
	</button>
{/if}
