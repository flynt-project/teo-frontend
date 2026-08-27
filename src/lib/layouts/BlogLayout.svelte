<script lang="ts">
	let { children } = $props();
</script>

<svelte:head>
	<meta name="color-scheme" content="dark" />
</svelte:head>

<div class="page">
	<main class="container">
		<article class="markdown">
			{@render children()}
		</article>
	</main>
</div>

<style>
	.page {
		min-height: 100vh;
		background: #1e293b;
		color: #f8fafc;
		padding: 5rem 1.5rem;
	}

	.container {
		width: min(100%, 760px);
		margin: 0 auto;
	}

	.markdown {
		font-size: 1.075rem;
		/*line-height: 1.85;*/
		line-height: 1.3;
		letter-spacing: 0.01em;
	}

	/* Headings */

	.markdown :global(h1),
	.markdown :global(h2),
	.markdown :global(h3),
	.markdown :global(h4) {
		color: #ffffff;
		line-height: 1.3;
		letter-spacing: -0.02em;
	}

	.markdown :global(h1) {
		font-size: 2.5rem;
		margin: 0 0 2rem;
	}

	.markdown :global(h2) {
		font-size: 1.75rem;
		margin: 3.5rem 0 1.25rem;
	}

	.markdown :global(h3) {
		font-size: 1.35rem;
		margin: 2.5rem 0 1rem;
	}

	.markdown :global(h4) {
		font-size: 1.15rem;
		margin: 2rem 0 0.75rem;
	}

	/* Paragraphs */

	.markdown :global(p) {
		margin: 1.5rem 0;
	}

	/* Links */

	.markdown :global(a) {
		color: #93c5fd;
		text-decoration: underline;
		text-decoration-thickness: 1px;
		text-underline-offset: 3px;
	}

	.markdown :global(a:hover) {
		color: #bfdbfe;
	}

	/* Lists */

	.markdown :global(ul),
	.markdown :global(ol) {
		margin: 1.5rem 0;
		padding-left: 1.75rem;
	}

	.markdown :global(li) {
		margin: 0.6rem 0;
		padding-left: 0.25rem;
	}

	/* Blockquotes */

	.markdown :global(blockquote) {
		margin: 2rem 0;
		padding: 0.75rem 1.5rem;
		border-left: 3px solid #64748b;
		color: #cbd5e1;
	}

	.markdown :global(blockquote p) {
		margin: 0.5rem 0;
	}

	/* Horizontal rules */

	.markdown :global(hr) {
		margin: 3rem 0;
		border: 0;
		border-top: 1px solid #475569;
	}

	/* Images */

	.markdown :global(img) {
		display: block;
		max-width: 100%;
		height: auto;
		margin: 2.5rem auto;
		border-radius: 0.5rem;
	}

	/* Inline code */

	.markdown :global(:not(pre) > code) {
		padding: 0.2em 0.4em;
		border-radius: 0.3rem;
		background: #0f172a;
		color: #e2e8f0;
		font-family:
			ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas,
			"Liberation Mono", "Courier New", monospace;
		font-size: 0.9em;
	}

	/* Code blocks */

	.markdown :global(pre) {
		overflow-x: auto;
		margin: 2rem -2rem;
		padding: 1.5rem 2rem;
		border-radius: 0.5rem;
		background: #0f172a;
		color: #e2e8f0;
		font-size: 0.9rem;
		line-height: 1.6;
	}

	/* Tables */

	.markdown :global(table) {
		width: 100%;
		margin: 2rem 0;
		border-collapse: collapse;
	}

	.markdown :global(th),
	.markdown :global(td) {
		padding: 0.75rem 1rem;
		border: 1px solid #475569;
		text-align: left;
	}

	.markdown :global(th) {
		background: #334155;
		color: #ffffff;
	}

	/* Strong/emphasis */

	.markdown :global(strong) {
		color: #ffffff;
	}

	.markdown :global(em) {
		color: #e2e8f0;
	}

	@media (max-width: 640px) {
		.page {
			padding: 3rem 1.25rem;
		}

		.markdown {
			font-size: 1rem;
			line-height: 1.8;
		}

		.markdown :global(h1) {
			font-size: 2rem;
		}

		.markdown :global(h2) {
			font-size: 1.5rem;
			margin-top: 2.75rem;
		}

		.markdown :global(pre) {
			margin-left: -0.5rem;
			margin-right: -0.5rem;
			padding: 1.25rem;
		}
	}
</style>
