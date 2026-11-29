<script module>
  let isSyncingScroll = false;
</script>

<script>
  import { onDestroy, untrack } from 'svelte';

  import DisabledLocaleState from '$lib/components/contents/details/disabled-locale-state.svelte';
  import EntryEditor from '$lib/components/contents/details/editor/entry-editor.svelte';
  import EntryPreview from '$lib/components/contents/details/preview/entry-preview.svelte';
  import { getEntryDraftContext } from '$lib/services/contents/draft/state.svelte';
  import { entryEditorSettings } from '$lib/services/contents/editor/settings';

  /**
   * @import { EntryEditorPane, InternalLocaleCode } from '$lib/types/private';
   */

  /**
   * @typedef {object} Props
   * @property {string} id The wrapper element’s `id` attribute.
   * @property {{ current: ?EntryEditorPane }} thisPane This pane’s mode and locale.
   * @property {HTMLElement} [thisPaneContentArea] This pane’s content area, bound for the parent.
   * @property {HTMLElement} [thatPaneContentArea] Another pane’s content area.
   */

  const entryDraft = getEntryDraftContext();

  /** @type {Props} */
  let {
    id,
    thisPane,
    thisPaneContentArea = $bindable(),
    thatPaneContentArea = undefined,
  } = $props();

  const { syncScrolling } = $derived(entryEditorSettings.current ?? {});
  const locale = $derived(thisPane.current?.locale);
  const mode = $derived(thisPane.current?.mode);
  // A pane in the edit mode always has a locale
  const editLocale = $derived(/** @type {InternalLocaleCode} */ (locale));

  /** @type {HTMLElement | undefined} */
  let contentArea = $state();
  /** @type {MutationObserver | undefined} */
  let mutationObserver;
  /** @type {HTMLIFrameElement | null} */
  let trackedIframe = null;

  /** @type {number | null} */
  let rafId = null;

  /**
   * Sync the scroll position with the other edit/preview pane.
   */
  const syncScrollPosition = () => {
    if (!syncScrolling || !contentArea || !thisPaneContentArea || !thatPaneContentArea) {
      return;
    }

    const { scrollTop, scrollHeight, clientHeight } = thisPaneContentArea;
    const thisMax = scrollHeight - clientHeight;

    if (thisMax <= 0) return;

    const thatMax = thatPaneContentArea.scrollHeight - thatPaneContentArea.clientHeight;

    if (thatMax <= 0) return;

    const scrollRatio = scrollTop / thisMax;
    const targetTop = Math.round(thatMax * scrollRatio);

    if (Math.abs(thatPaneContentArea.scrollTop - targetTop) >= 1) {
      isSyncingScroll = true;
      thatPaneContentArea.scrollTop = targetTop;
      requestAnimationFrame(() => {
        isSyncingScroll = false;
      });
    }
  };

  /**
   * Throttled scroll listener handler.
   * @param {Event} [event]
   */
  const onScrollTrigger = (event) => {
    if (isSyncingScroll || !syncScrolling || !thisPaneContentArea || !thatPaneContentArea) {
      return;
    }

    if (event?.target && event.target !== thisPaneContentArea) {
      return;
    }

    if (rafId) {
      cancelAnimationFrame(rafId);
    }

    rafId = requestAnimationFrame(() => {
      rafId = null;
      syncScrollPosition();
    });
  };

  /**
   * Detach scroll and interaction listeners from a target element.
   * @param {HTMLElement | undefined | null} target Target element.
   */
  const detachListeners = (target) => {
    if (!target) return;
    target.removeEventListener('wheel', onScrollTrigger);
    target.removeEventListener('touchmove', onScrollTrigger);
    target.removeEventListener('scroll', onScrollTrigger);
  };

  /**
   * Attach scroll and interaction listeners to a target element.
   * @param {HTMLElement | undefined | null} target Target element.
   */
  const attachListeners = (target) => {
    if (!target) return;
    target.addEventListener('wheel', onScrollTrigger, { passive: true });
    target.addEventListener('touchmove', onScrollTrigger, { passive: true });
    target.addEventListener('scroll', onScrollTrigger, { passive: true });
  };

  /**
   * Setup scroll synchronization for an iframe (preview mode).
   * @param {HTMLIFrameElement} iframe
   */
  const setupIframe = (iframe) => {
    trackedIframe = iframe;

    const onIframeReady = () => {
      try {
        const doc = iframe.contentDocument;

        if (!doc) return;

        const scrollEl = doc.scrollingElement || doc.documentElement || doc.body;

        if (scrollEl) {
          detachListeners(thisPaneContentArea);
          thisPaneContentArea = /** @type {HTMLElement} */ (scrollEl);
          attachListeners(thisPaneContentArea);

          // Restore scroll position to match the other pane
          if (thatPaneContentArea) {
            const thatMax = thatPaneContentArea.scrollHeight - thatPaneContentArea.clientHeight;

            if (thatMax > 0) {
              const ratio = thatPaneContentArea.scrollTop / thatMax;
              const thisMax = scrollEl.scrollHeight - scrollEl.clientHeight;

              if (thisMax > 0) {
                scrollEl.scrollTop = Math.round(thisMax * ratio);
              }
            }
          }
        }
      } catch {
        // Ignore potential cross-origin error
      }
    };

    iframe.removeEventListener('load', onIframeReady);
    iframe.addEventListener('load', onIframeReady);

    if (iframe.contentDocument?.readyState === 'complete') {
      onIframeReady();
    }
  };

  /**
   * Initialize the scroll synchronization by setting up event listeners and ensuring the content
   * area is ready.
   */
  const initializeScrollSync = () => {
    if (!contentArea) {
      return;
    }

    detachListeners(thisPaneContentArea);

    // Look for either standard preview iframe or Hugo preview iframe
    const iframe = /** @type {HTMLIFrameElement | null} */ (
      contentArea.querySelector('iframe.preview, iframe.hugo-preview-iframe')
    );

    if (iframe) {
      setupIframe(iframe);
    } else {
      thisPaneContentArea = contentArea;
      attachListeners(thisPaneContentArea);
    }

    // Observe changes to contentArea to detect if an iframe is dynamically added or swapped
    mutationObserver?.disconnect();
    mutationObserver = new MutationObserver(() => {
      const newIframe = /** @type {HTMLIFrameElement | null} */ (
        contentArea?.querySelector('iframe.preview, iframe.hugo-preview-iframe')
      );

      if (newIframe && newIframe !== trackedIframe) {
        setupIframe(newIframe);
      } else if (!newIframe && trackedIframe) {
        trackedIframe = null;
        detachListeners(thisPaneContentArea);
        thisPaneContentArea = contentArea;
        attachListeners(thisPaneContentArea);

        // Restore scroll position to match the other pane
        if (thatPaneContentArea) {
          const thatMax = thatPaneContentArea.scrollHeight - thatPaneContentArea.clientHeight;

          if (thatMax > 0) {
            const ratio = thatPaneContentArea.scrollTop / thatMax;
            const thisMax = contentArea.scrollHeight - contentArea.clientHeight;

            if (thisMax > 0) {
              contentArea.scrollTop = Math.round(thisMax * ratio);
            }
          }
        }
      }
    });

    mutationObserver.observe(contentArea, { childList: true, subtree: true });
  };

  onDestroy(() => {
    mutationObserver?.disconnect();

    if (rafId) {
      cancelAnimationFrame(rafId);
    }

    detachListeners(thisPaneContentArea);
  });

  $effect(() => {
    void [thisPane.current?.mode, contentArea];
    // The initialization writes `thisPaneContentArea`, which it also reads, so it’s left out of
    // the dependencies to keep the effect from running again on its own account
    untrack(() => initializeScrollSync());
  });
</script>

<div role="none" {id} class="wrapper">
  {#if locale && entryDraft.current?.currentLocales[locale]}
    <div role="none" class="content" bind:this={contentArea}>
      {#if mode === 'preview'}
        <EntryPreview
          {locale}
          onFrameLoad={(iframe) => {
            setupIframe(iframe);
          }}
        />
      {:else}
        <EntryEditor {locale} />
      {/if}
    </div>
  {:else if mode === 'edit'}
    <DisabledLocaleState locale={editLocale} />
  {/if}
</div>

<style>
  .wrapper {
    display: contents;
  }

  .content {
    --field-editor-padding: 16px;
    flex: auto;
    overflow-y: auto;
    scroll-behavior: auto; /* Don’t use smooth scroll for syncing */
    overscroll-behavior-y: contain;

    @media (width < 768px) {
      --field-editor-padding: 12px;
    }
  }
</style>

