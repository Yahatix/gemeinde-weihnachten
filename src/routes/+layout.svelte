<script>
	import '../app.pcss';
	import { injectSpeedInsights } from '@vercel/speed-insights/sveltekit';

	$effect(() => {
		injectSpeedInsights();
	});
</script>

<slot />
