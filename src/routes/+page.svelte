<script lang="ts">
	import { resolve } from '$app/paths';
</script>

<h1>Home</h1>

<a href={resolve('/a')}>a</a>
<a href="{resolve('/a')}#one">a, at one</a>

<ol>
	<li>Rest the pointer on "a, at one" for a moment, without clicking.</li>
	<li>Click "a": the page A opens.</li>
	<li>Click "a, at one" there: nothing happens.</li>
</ol>

<p>Reload this page and skip the first step: the last click works.</p>
