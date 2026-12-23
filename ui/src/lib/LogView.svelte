<script lang="ts">
  import { t } from './i18n.svelte'
  import { revealItemInDir } from '@tauri-apps/plugin-opener'
  import { onMount, tick } from 'svelte'
  import { commands, toast } from './ipc.svelte'

  const MAX_LINES = 5000
  type Line = { text: string; level: 'err' | 'warn' | '' }

  let lines = $state<Line[]>([])
  let path = $state('')
  let problem = $state('')
  let follow = $state(true)
  let query = $state('')
  let problemsOnly = $state(false)
  let scroller = $state<HTMLDivElement>()
  let offset: number | null = null
  let prev: Line['level'] = ''

  /** Stack-trace continuation lines inherit the level of the line that started them. */
  const CONT = /^\s+at |^\(Filename:|^\s*$|^UnityEngine\.|^Verse\.|^System\./
  function classify(text: string): Line['level'] {
    if (CONT.test(text)) return prev
    if (/exception|\berror\b|failed to|could not|cannot |unable to/i.test(text)) return 'err'
    if (/\bwarning\b|\bwarn\b/i.test(text)) return 'warn'
    return ''
  }

  async function poll() {
    const r = await commands.readPlayerLog(offset)
    if (r.status === 'error') {
      problem = r.error.message
      return
    }
    problem = ''
    const c = r.data
    path = c.path
    offset = c.offset
    if (c.reset) {
      lines = []
      prev = ''
    }
    if (!c.text) return
    const added = c.text
      .split(/\r?\n/)
      .filter((t, i, a) => t !== '' || i < a.length - 1)
      .map((text): Line => ((prev = classify(text)), { text, level: prev }))
    lines = [...lines, ...added].slice(-MAX_LINES)
    if (follow) {
      await tick()
      if (scroller) scroller.scrollTop = scroller.scrollHeight
    }
  }

  onMount(() => {
    poll()
    const t = setInterval(poll, 1000)
    return () => clearInterval(t)
  })

  const shown = $derived.by(() => {
    const q = query.trim().toLowerCase()
    return lines.filter(
      (l) => (!problemsOnly || l.level) && (!q || l.text.toLowerCase().includes(q)),
    )
  })
  const counts = $derived({
    err: lines.filter((l) => l.level === 'err').length,
    warn: lines.filter((l) => l.level === 'warn').length,
  })

  async function copyAll() {
    await navigator.clipboard.writeText(shown.map((l) => l.text).join('\n'))
    toast(t('Copied {n} lines', { n: shown.length }), 2000)
  }
</script>

<section class="log">
  <header>
    <strong>Player.log</strong>
    <span class="err">{t('{n} errors', { n: counts.err })}</span>
    <span class="warn">{t('{n} warnings', { n: counts.warn })}</span>
    <label class="check"
      ><input type="checkbox" bind:checked={problemsOnly} /> {t('problems only')}</label
    >
    <label class="check"><input type="checkbox" bind:checked={follow} /> {t('follow')}</label>
    <input type="search" placeholder={t('Search log…')} bind:value={query} />
    <button class="small" onclick={copyAll}>{t('Copy')}</button>
    <button class="small" onclick={() => path && revealItemInDir(path)} disabled={!path}
      >{t('Open file')}</button
    >
    <button class="small" onclick={() => (lines = [])}>{t('Clear view')}</button>
  </header>
  {#if problem}
    <p class="empty">{problem}</p>
  {:else}
    <div
      class="scroll"
      bind:this={scroller}
      onscroll={() => {
        // Scrolling up pauses follow; reaching the bottom resumes it.
        const el = scroller!
        const atEnd = el.scrollHeight - el.scrollTop - el.clientHeight < 24
        if (!atEnd && follow) follow = false
        else if (atEnd && !follow) follow = true
      }}
    >
      {#each shown as l, i (i)}<div class="line {l.level}">{l.text}</div>{/each}
    </div>
  {/if}
</section>

<style>
  .log {
    display: flex;
    flex-direction: column;
    min-height: 0;
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: var(--radius);
    overflow: hidden;
  }
  header {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.75rem;
    padding: 0.55rem 0.7rem;
    border-bottom: 1px solid var(--line);
  }
  header strong {
    font-size: 1.1rem;
  }
  header input[type='search'] {
    flex: 1;
    min-width: 6rem;
  }
  label {
    color: var(--dim);
    white-space: nowrap;
  }
  .err {
    color: var(--err);
  }
  .warn {
    color: var(--warn);
  }
  .scroll {
    flex: 1;
    overflow: auto;
    background: var(--bg);
    font: 12px/1.55 var(--mono);
    padding: 0.6rem 0.8rem;
    user-select: text;
  }
  .line {
    white-space: pre-wrap;
    word-break: break-word;
  }
  .empty {
    color: var(--dim);
    text-align: center;
    margin-top: 2rem;
  }
</style>
