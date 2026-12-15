<script lang="ts">
	import favicon from '#lib/assets/favicon.svg';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="backdrop"></div>

<div class="header">
  <!-- svelte-ignore a11y_consider_explicit_label -->
  <!-- svelte-ignore a11y_missing_attribute -->
  <a href="/" class="logo"> <img src="m/Columbina_Avatar.webp"> </a>
  <div class="header-right">
    <a class="active" href="#home">One</a>
    <a href="#contact">Two</a>
    <a href="#about">Three</a>
  </div>
</div>

<main>
{@render children()}
</main>

<footer>
<div class="copyright">
© 2026 Ari. All rights reserved.
</div>
<div class="ai">
	<img src="m/ai.png" alt="Developed by a human, not Ai"> 
</div>
</footer>