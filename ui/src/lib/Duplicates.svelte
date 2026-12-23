<script lang="ts">
  import { dialogFocus } from './actions'
  import { t } from './i18n.svelte'
  import { revealItemInDir } from '@tauri-apps/plugin-opener'
  import { onMount } from 'svelte'
  import type { DupGroup } from '../bindings'
  import { call, commands } from './ipc.svelte'
  import { app, useCopy } from './store.svelte'

  let { onclose }: { onclose: () => void } = $props()
  let groups = $state<DupGroup[]>([])

  const load = async () => (groups = await call(commands.getDuplicates()))
  onMount(load)

  const LABEL: Record<string, string> = {
    Ludeon: 'Ludeon',
    SteamWorkshop: 'Steam Workshop',
    Local: 'Local',
    SteamCmd: 'SteamCMD',
    Git: 'Git',
    Unknown: 'Unknown',
  }

  async function use(id: string) {
    await useCopy(id)
    await load()
  }
</script>

<div class="backdrop" role="presentation" onclick={onclose}>
  <div
    class="dialog"
    role="dialog"
    aria-modal="true"
    aria-label={t('Duplicate mods')}
    tabindex="-1"
    use:dialogFocus
    onclick={(e) => e.stopPropagation()}
    onkeydown={(e) => e.key === 'Escape' && onclose()}
  >
    <h2>{t('Duplicate mods')}</h2>
    {#if !groups.length}
      <p class="dim">{t('No package id is installed more than once.')}</p>
    {:else}
      <p class="dim">
        {t(
          'RimWorld identifies mods by package id only, so exactly one copy of each can be active.',
        )}
        {app.dirty ? t('Changes are unsaved until you press Save.') : ''}
      </p>
      <div class="groups">
        {#each groups as g (g.package_id)}
          <section>
            <strong>{g.name}</strong> <span class="dim">{g.package_id}</span>
            {#each g.copies as c (c.id)}
              <div class="copy" class:active={c.active}>
                <div class="what">
                  <span class="src">{LABEL[c.mod_type] ?? c.mod_type}</span>
                  {#if c.mod_version}<span class="dim">v{c.mod_version}</span>{/if}
                  <div class="path dim">{c.path}</div>
                </div>
                <div class="acts">
                  {#if c.active}<span class="using">{t('in use')}</span>
                  {:else}<button class="small" onclick={() => use(c.id)}
                      >{t('Use this copy')}</button
                    >{/if}
                  <button class="small ghost" onclick={() => revealItemInDir(c.path)}
                    >{t('Open folder')}</button
                  >
                </div>
              </div>
            {/each}
          </section>
        {/each}
      </div>
    {/if}
    <footer><button onclick={onclose}>{t('Close')}</button></footer>
  </div>
</div>

<style>
  .dialog {
    width: min(820px, 94vw);
  }
  .groups {
    overflow: auto;
    display: grid;
    gap: 1.1rem;
  }
  section {
    display: grid;
    gap: 0.3rem;
  }
  .copy {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
    padding: 0.45rem 0.7rem;
    border-radius: var(--radius-sm);
    border: 1px solid var(--line);
    background: var(--bg);
  }
  .copy.active {
    border-color: var(--sel-line);
    background: var(--sel);
  }
  .what {
    min-width: 0;
  }
  .path {
    font-family: var(--mono);
    font-size: 0.8em;
    word-break: break-all;
  }
  .src {
    font-weight: 600;
  }
  .acts {
    display: flex;
    gap: 0.4rem;
    align-items: center;
    flex: none;
  }
  .using {
    color: var(--accent);
    font-weight: 600;
    padding: 0 0.5rem;
  }
</style>
