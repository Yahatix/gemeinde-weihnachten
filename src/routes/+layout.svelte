<script lang="ts">
	import '../app.css';
	import { inject } from '@vercel/analytics';
	import { injectSpeedInsights } from '@vercel/speed-insights/sveltekit-next';
	import { dev } from '$app/env';

	let { children } = $props();

	inject({ mode: dev ? 'development' : 'production' });
	injectSpeedInsights();
</script>

{@render children?.()}
