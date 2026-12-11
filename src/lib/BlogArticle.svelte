<script lang="ts" module>
	export declare interface AudioChapter {
		index: number;
		start: number;
		end: number;
		duration: number;
	}
</script>

<script lang="ts">
	import type { Snippet } from 'svelte';

	declare interface Props {
		audioChapters: AudioChapter[];
		id: string;
		title: string;
		subtitle: string;
		meme: Snippet;
		content: Snippet;
	}

	let { audioChapters, id, title, subtitle, meme, content }: Props = $props();

	let currentVoiceElement: HTMLElement | null = $state(null);

	function handleTimeUpdate(event: Event) {
		const time = (event.currentTarget as HTMLAudioElement).currentTime;
		const chapter = audioChapters.find((c) => time >= c.start && time < c.end);
		if (!chapter) return;

		const foundVoiceElement = document.querySelector(
			`[data-voice-index="${chapter.index}"]`
		) as HTMLElement;
		if (foundVoiceElement == currentVoiceElement) return; // Don't move the blip.
		currentVoiceElement = foundVoiceElement;
	}
</script>

<svelte:head>
	<title>{title} | e3ndr.xyz</title>
</svelte:head>

<article class="relative mx-auto max-w-3xl space-y-8 px-4 py-8 text-gray-11">
	{#if currentVoiceElement}
		{@const middleY =
			currentVoiceElement.offsetTop + currentVoiceElement.getBoundingClientRect().height / 2 - 4}

		<div
			class="absolute top-0 -left-4 h-2 w-2 rounded-full bg-gray-12 transition-transform duration-300 ease-in-out"
			style:transform="translateY({middleY}px)"
		></div>
	{/if}

	<header class="space-y-4">
		<h1 class="text-4xl font-semibold tracking-tight text-gray-12" data-voice-index="1">
			{title}
		</h1>

		<p class="text-xl text-gray-10 italic" data-voice-index="2">
			{subtitle}
		</p>

		{@render meme()}

		{#if audioChapters.length > 0}
			<audio class="mt-8" controls ontimeupdate={handleTimeUpdate}>
				<source src="/blog/{id}/article.mp3" type="audio/mpeg" />
				Your browser does not support the audio element.
			</audio>
		{/if}
	</header>

	{@render content()}
</article>
