<script lang="ts">
    import "#lib/css/main.css";

    import type { LayoutProps } from './$types';
    import { openNav, closeNav } from '#lib/index';

    let { children }: LayoutProps = $props();

</script>

<svelte:head>
    <link rel="icon" href="/m/Columbina_Avatar.webp"/>
    <title>Ari</title>
</svelte:head>

<div class="backdrop"></div>

<div class="header">
    <a href="/" class="logo">
        <img src="/m/Columbina_Avatar.webp" alt="Home">
    </a>

    <button class="hamburger" type="button" onclick={openNav} aria-label="Open navigation">
        &#9776;
    </button>
</div>

<div id="mySidenav" class="sidenav">
    <button class="closebtn" type="button" onclick={closeNav} aria-label="Close navigation">
        &times;
    </button>

    <a href="/" class="active">Index</a>
    <a href="/projects/">Projects</a>
    <a href="/dev-info/">Dev Info</a>
    <a href="/hardware/">Hardware</a>
    <a href="/cv/">Curriculum Vitae</a>
    <a href="/socials/">Socials</a>
    <a href="/guestbook/">Guestbook</a>
</div>

<main>
    {@render children()}
</main>

<footer>
    <div class="copyright">
        © 2026 Ari. All rights reserved.
    </div>

    <div class="ai">
        <img src="/m/ai.png" alt="Developed by a human, not AI">
    </div>
</footer>