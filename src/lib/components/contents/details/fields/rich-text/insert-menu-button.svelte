<script>
  import { Icon, Menu, MenuButton, MenuItem } from '@sveltia/ui';
  import {
    $createParagraphNode as createParagraphNode,
    $insertNodes as insertNodes,
  } from 'lexical';
  import { getContext } from 'svelte';

  /**
   * @import { TextEditorComponent, TextEditorStore } from '@sveltia/ui';
   */

  /**
   * @typedef {object} Props
   * @property {TextEditorComponent[]} components Editor components.
   */

  /** @type {Props} */
  let {
    /* eslint-disable prefer-const */
    components,
    /* eslint-enable prefer-const */
  } = $props();

  /** @type {TextEditorStore} */
  const editorStore = getContext('editorStore');
</script>

<MenuButton disabled={!editorStore.useRichText} label="Shortcut">
  {#snippet endIcon()}
    <Icon name="arrow_drop_down" class="small-arrow" />
  {/snippet}
  {#snippet popup()}
    <Menu>
      {#each components as { id, label, icon, createNode } (id)}
        <MenuItem
          {label}
          onclick={() => {
            editorStore.editor?.update(() => {
              // Add an additional paragraph for easier editing
              insertNodes([createNode(), createParagraphNode()]);
            });
          }}
        >
          {#snippet startIcon()}
            {#if icon}
              <Icon name={icon} />
            {/if}
          {/snippet}
        </MenuItem>
      {/each}
    </Menu>
  {/snippet}
</MenuButton>
