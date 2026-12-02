<script lang="ts">
  import type { ResultEntry, VideoPayload } from '$lib/types';
  import { formatDate, formatDuration, formatTime, isToggleClick } from '$lib/utils';
  import ChannelTag from './ChannelTag.svelte';
  import Drawer from './Drawer.svelte';
  import Icon from './Icon.svelte';
  import VideoActions from './VideoActions.svelte';

  let { entry, onPlayVideo, isDetailsOpen, onToggleDetails } = $props<{
    entry: ResultEntry;
    onPlayVideo: (payload: VideoPayload) => void;
    isDetailsOpen: boolean;
    onToggleDetails: (id: string) => void;
  }>();

  function toggleDetails(event: MouseEvent) {
    if (isToggleClick(event)) {
      onToggleDetails(entry.id);
    }
  }

  let metubeStatus = $state<'idle' | 'sending' | 'success' | 'error'>('idle');

  async function sendToMeTube(event: MouseEvent) {
    event.stopPropagation();
    const url = entry.url_video_hd || entry.url_video || entry.url_video_low;
    if (!url || metubeStatus === 'sending') return;

    metubeStatus = 'sending';
    try {
      const res = await fetch('/api/metube', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          url,
          channel: entry.channel,
          topic: entry.topic,
          title: entry.title,
        }),
      });
      if (!res.ok) throw new Error();
      metubeStatus = 'success';
    } catch {
      metubeStatus = 'error';
    }
    setTimeout(() => {
      metubeStatus = 'idle';
    }, 3000);
  }

  function cleanTitleForImdb(rawTitle: string): string {
    return rawTitle
      .replace(/\((?:OV|OmU|AD|Audiodeskription|Hörfassung|Originalversion)\)/gi, '')
      .replace(/[«»„“"]/g, '')
      .replace(/\s+[–-]\s+.*$/, '')
      .trim();
  }

  let imdbQuery = $state(cleanTitleForImdb(entry.title));

  function searchImdb(event: Event) {
    event.preventDefault();
    event.stopPropagation();
    const q = imdbQuery.trim();
    if (!q) return;
    window.open('https://www.imdb.com/de/find/?q=' + encodeURIComponent(q), '_blank', 'noopener,noreferrer');
  }

  function searchTmdb(event: Event) {
    event.preventDefault();
    event.stopPropagation();
    const q = imdbQuery.trim();
    if (!q) return;
    window.open('https://www.themoviedb.org/search?query=' + encodeURIComponent(q), '_blank', 'noopener,noreferrer');
  }

</script>

<tr class="result-row" onclick={toggleDetails}>
  <td class="p-2 text-nowrap"><ChannelTag href={entry.url_website} target="_blank" rel="noopener noreferrer" channel={entry.channel} /></td>
  <td class="p-2 truncate" title={entry.topic}>{entry.topic}</td>
  <td class="p-2 truncate" title={entry.title}>{entry.title}</td>
  <td class="p-2 text-center">
    <button type="button" class="result-details-row-toggle" aria-expanded={isDetailsOpen} aria-label={isDetailsOpen ? 'Details zuklappen' : 'Details aufklappen'} onclick={() => onToggleDetails(entry.id)}>
      <Icon icon="chevron-down" class="relative top-0.5 transition-transform {isDetailsOpen ? 'rotate-180' : ''}" />
    </button>
  </td>
  <td class="p-2">{formatDate(entry.timestamp)}</td>
  <td class="p-2">{formatTime(entry.timestamp)}</td>
  <td class="p-2 text-nowrap text-right">{formatDuration(entry.duration)}</td>
  <td class="p-2">
    <div class="grid grid-cols-[repeat(4,1fr)] gap-x-2">
      <VideoActions {entry} {onPlayVideo} view="table-inline" />
    </div>
  </td>
</tr>
<tr class="group result-details-row">
  <td colspan="8" class="p-0 align-top">
    <Drawer isOpen={isDetailsOpen}>
      {#snippet children()}
        <div class="p-4">
          <div class="cursor-default p-4 bg-gray-500/5 dark:bg-gray-500/15 rounded-md not-dark:shadow-md">
            <div class="flex flex-col sm:flex-row items-start gap-4">
              <div class="flex-1 min-w-0">
                <div class="text-neutral-900/80 dark:text-neutral-50/90">{entry.topic}</div>
                <div class="mb-2 text-lg font-bold">{entry.title}</div>
                <p class="text-neutral-900/80 dark:text-neutral-50/80">{entry.description}</p>
                <form class="mt-3 flex items-center gap-2 max-w-lg" onsubmit={searchImdb} onclick={(e) => e.stopPropagation()}>
                  <input
                    type="text"
                    bind:value={imdbQuery}
                    aria-label="Titel für IMDb/TMDB-Suche bearbeiten"
                    class="flex-1 min-w-0 rounded border border-gray-300 dark:border-gray-600 bg-white dark:bg-gray-800 px-2.5 py-1 text-sm text-gray-900 dark:text-gray-100 focus:outline-none focus:ring-2 focus:ring-amber-500"
                  />
                  <button
                    type="submit"
                    class="shrink-0 rounded bg-amber-400 hover:bg-amber-500 text-black font-bold text-xs px-3 py-1.5 cursor-pointer transition-colors"
                    title="Auf IMDb suchen">
                    IMDb ↗
                  </button>
                  <button
                    type="button"
                    onclick={searchTmdb}
                    class="shrink-0 rounded bg-sky-500 hover:bg-sky-600 text-white font-bold text-xs px-3 py-1.5 cursor-pointer transition-colors"
                    title="Auf TMDB suchen">
                    TMDB ↗
                  </button>
                </form>
              </div>
              <div class="shrink-0 w-full sm:w-auto border-t sm:border-t-0 sm:border-l border-gray-500/30 pt-4 sm:pt-0 sm:pl-4">
                <VideoActions {entry} {onPlayVideo} view="drawer" {isDetailsOpen} />
              </div>
            </div>
          </div>
        </div>
      {/snippet}
    </Drawer>
  </td>
</tr>

<style>
  @reference "../../app.css";

  .result-row,
  .result-details-row {
    @apply text-gray-900 dark:text-gray-100 transition-[color,background-color];
  }

  .result-row {
    @apply cursor-pointer text-sm;
  }

  tr > td {
    @apply bg-white dark:bg-gray-800;
  }

  .result-row:not(:first-of-type) {
    @apply border-t border-gray-300/75 dark:border-gray-700/75;
  }

  tr:first-child > td:first-child {
    @apply rounded-tl-md;
  }

  tr:first-child > td:last-child {
    @apply rounded-tr-md;
  }

  tr:last-child > td:first-child {
    @apply rounded-bl-md;
  }

  tr:last-child > td:last-child {
    @apply rounded-br-md;
  }

  tr:nth-child(even of .result-row) > td,
  tr:nth-child(even of .result-details-row) > td {
    @apply bg-gray-50 dark:bg-gray-800/50;
  }

  tr.result-row:hover > td {
    @apply bg-gray-200/70 dark:bg-gray-700/70;
  }

  .result-details-row-toggle {
    @apply inline-flex items-center justify-center w-full cursor-pointer text-gray-500 hover:text-gray-800 dark:text-gray-400 dark:hover:text-white;
  }
</style>
