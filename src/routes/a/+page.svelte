<script lang="ts">
	import { resolve } from '$app/paths';
	import { page } from '$app/state';
</script>

<h1>A</h1>

<a href="{resolve('/a')}#one">a, at one</a>

<p>page.url.hash: "{page.url.hash}"</p>

<h2 id="one">One</h2>
