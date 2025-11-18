<script lang="ts">
	let { children } = $props();
</script>

<svelte:head>
	<title>Tic Tac Toe - SvelteKit Game</title>
	<meta name="description" content="Simple Tic Tac Toe game built with SvelteKit" />
</svelte:head>

{@render children()}

<style>
	:global(*) {
		margin: 0;
		padding: 0;
		box-sizing: border-box;
	}

	:global(body) {
		margin: 0;
		padding: 0;
	}
</style>
