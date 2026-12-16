<script lang="ts">
	import { ArcaneButton } from '#lib/components/arcane-button/index.js';
	import { AlertIcon } from '#lib/icons/index.js';
	import { m } from '#lib/paraglide/messages.js';
	import type { VulnerabilitySeveritySummary } from '#lib/types/vulnerability.js';
	import { getSeveritySegments } from '#lib/utils/vulnerability.js';

	let {
		summary,
		total,
		active,
		onToggle
	}: {
		summary: VulnerabilitySeveritySummary;
		total: number;
		active: boolean;
		onToggle: () => void;
	} = $props();

	const segments = $derived(getSeveritySegments(summary));
</script>

<section
	class="mt-4 flex flex-wrap items-center gap-x-6 gap-y-3 rounded-xl border border-purple/30 bg-purple/10 p-4"
	data-testid="unfixed-highlight"
>
	<div class="flex min-w-0 items-center gap-3">
		<span class="flex size-10 shrink-0 items-center justify-center rounded-full bg-purple/15 text-purple">
			<AlertIcon class="size-5" aria-hidden="true" />
		</span>
		<div>
			<h3 class="flex items-baseline gap-2 text-sm font-medium">
				<span class="text-2xl font-semibold text-purple tabular-nums">{summary.total}</span>
				{m.security_unfixed_title()}
			</h3>
			<p class="text-xs text-muted-foreground">{m.security_unfixed_description({ total })}</p>
		</div>
	</div>
	<ul class="flex flex-wrap items-center gap-2">
		{#each segments as segment (segment.key)}
			<li class="flex items-center gap-1.5 rounded-md border border-border/50 bg-background/60 px-2 py-1 text-xs">
				<span class="{segment.barClass} size-2 shrink-0 rounded-full" aria-hidden="true"></span>
				<span class="font-semibold tabular-nums">{segment.count}</span>
				<span class="text-muted-foreground">{segment.label}</span>
			</li>
		{/each}
	</ul>
	<div class="sm:ml-auto">
		<ArcaneButton
			action="base"
			customLabel={active ? m.security_unfixed_show_all() : m.security_unfixed_show()}
			onclick={onToggle}
		/>
	</div>
</section>
