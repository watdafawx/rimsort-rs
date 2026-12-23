<script module lang="ts">
  // Shared by both lists so moving from one list's row to the other's also counts as "warm".
  let cardShown = false
  let cardHiddenAt = 0
  // Shared between the two list instances so a drag can cross lists.
  let dragging: { from: string; ids: string[] } | null = null
</script>

<script lang="ts">
  import type { ModRow, Warning } from '../bindings'
  import Icon, { type IconName } from './Icon.svelte'
  import { t, T } from './i18n.svelte'
  import { prefs, ROW_HEIGHT } from './prefs.svelte'
  import { tip } from './tip'
  import { prefetch } from './hovercache'
  import { inactiveSort, isError, setInactiveSort, type SortKey } from './store.svelte'

  /** Row height in px; the virtual scroll maths and the CSS both follow the density preference. */
  const ROW = $derived(ROW_HEIGHT[prefs.density])
  // Rest for a moment before the card shows; once one has shown, moving to the next row is near-instant.
  let hoverTimer: ReturnType<typeof setTimeout> | undefined
  function hoverIn(r: ModRow, e: MouseEvent) {
    clearTimeout(hoverTimer)
    void prefetch(r) // warm the card's data while the delay runs
    const rect = (e.currentTarget as HTMLElement).getBoundingClientRect()
    const warm = Date.now() - cardHiddenAt < 500
    hoverTimer = setTimeout(
      () => {
        onhover?.(r, rect)
        cardShown = true
      },
      warm ? 40 : 220,
    )
  }
  function hoverOut() {
    clearTimeout(hoverTimer)
    if (cardShown) cardHiddenAt = Date.now()
    cardShown = false
    onhoverend?.()
  }
  const isRecent = (r: ModRow) => r.modified > Date.now() / 1000 - prefs.recentDays * 86400

  let {
    title,
    listId,
    rows,
    warnings = {},
    saveIds = null,
    onhover,
    onhoverend,
    focus = null,
    onbulk,
    onlyWarn = $bindable(false),
    onmove,
    onactivate,
    onselect,
    oncontext,
  }: {
    title: string
    listId: 'active' | 'inactive'
    rows: ModRow[]
    /** Warnings by mod id (active list only). */
    warnings?: Record<string, Warning[]>
    /** Package ids of the latest save game; null when there is none (no markers then). */
    saveIds?: Set<string> | null
    /** Pointer rested on a row (hover card); `onhoverend` when it should go away. */
    onhover?: (row: ModRow, rect: DOMRect) => void
    onhoverend?: () => void
    /** Ask the list to scroll to and select a mod (command palette). `n` changes on every request. */
    focus?: { id: string; n: number } | null
    /** Colour / tag every selected mod (multi-select bar). */
    onbulk?: (ids: string[], patch: { color?: string | null; addTag?: string }) => void
    /** Warnings-only filter; bindable so the status chips can switch it on. */
    onlyWarn?: boolean
    /** Rows dropped on this list; `beforeId` is the row they were dropped above (null = end). */
    onmove: (from: string, ids: string[], beforeId: string | null) => void
    /** Double-click / Enter / Delete on the selection. */
    onactivate: (ids: string[]) => void
    onselect: (row: ModRow) => void
    /** Right-click: the clicked row, the (possibly updated) selection, and screen position. */
    oncontext?: (row: ModRow, ids: string[], x: number, y: number) => void
  } = $props()

  let query = $state('')
  let typeFilter = $state('')
  let scroller: HTMLDivElement
  let scrollTop = $state(0)
  let viewH = $state(400)
  let sel = $state(new Set<string>())
  let anchor = -1
  let cursor = -1
  let dropAt = $state<number | null>(null)

  const shown = $derived.by(() => {
    const q = query.trim().toLowerCase()
    const typed = typeFilter ? rows.filter((r) => r.mod_type === typeFilter) : rows
    const base = onlyWarn ? typed.filter((r) => warnings[r.id] || r.unsupported_version) : typed
    if (!q) return base
    return base.filter(
      (r) =>
        r.name.toLowerCase().includes(q) ||
        r.authors.toLowerCase().includes(q) ||
        r.package_id.includes(q) ||
        r.tags.some((t) => t.toLowerCase().includes(q)) ||
        r.published_file_id === q,
    )
  })
  const start = $derived(Math.max(0, Math.floor(scrollTop / ROW) - 6))
  const end = $derived(Math.min(shown.length, Math.ceil((scrollTop + viewH) / ROW) + 6))
  const visible = $derived(shown.slice(start, end))

  /** Text badges used when source icons are switched off. */
  const TYPE: Record<string, [string, string]> = {
    Ludeon: ['LUD', 'ludeon'],
    SteamWorkshop: ['WS', 'workshop'],
    Local: ['LOC', 'local'],
    SteamCmd: ['CMD', 'cmd'],
    Git: ['GIT', 'git'],
    Unknown: ['?', 'unknown'],
  }

  /** Source icon and its accessible label; Git and SteamCMD mods are local mods with their own glyph. */
  const SOURCE: Record<string, { icon: IconName; label: string; name: string }> = {
    Ludeon: { icon: 'crown', label: T('RimWorld / official expansion'), name: 'Ludeon' },
    SteamWorkshop: { icon: 'workshop', label: T('Steam Workshop mod'), name: 'Workshop' },
    Local: { icon: 'folder', label: T('Local mod'), name: 'Local' },
    Git: { icon: 'branch', label: T('Contains a git repository'), name: 'Git' },
    SteamCmd: { icon: 'terminal', label: T('Downloaded with SteamCMD'), name: 'SteamCMD' },
    Unknown: { icon: 'unknown', label: T('Unknown source'), name: '?' },
  }

  /** "New" on active mods the latest save doesn't know; "in save" on inactive ones it does. */
  const saveMark = (r: ModRow): 'new' | 'insave' | null => {
    if (!saveIds || !prefs.saveMarks) return null
    const known = saveIds.has(r.package_id)
    if (listId === 'active') return known ? null : 'new'
    return known ? 'insave' : null
  }

  function selectedIds(): string[] {
    return shown.filter((r) => sel.has(r.id)).map((r) => r.id)
  }

  function ensureVisible(i: number) {
    const top = i * ROW
    if (top < scroller.scrollTop) scroller.scrollTop = top
    else if (top + ROW > scroller.scrollTop + viewH) scroller.scrollTop = top + ROW - viewH
  }

  function pick(i: number, e: { shiftKey: boolean; ctrlKey: boolean; metaKey: boolean }) {
    const id = shown[i].id
    if (e.shiftKey && anchor >= 0) {
      const [a, b] = [Math.min(anchor, i), Math.max(anchor, i)]
      const range = shown.slice(a, b + 1).map((r) => r.id)
      sel = e.ctrlKey || e.metaKey ? new Set([...sel, ...range]) : new Set(range)
    } else if (e.ctrlKey || e.metaKey) {
      const next = new Set(sel)
      if (!next.delete(id)) next.add(id)
      sel = next
      anchor = i
    } else {
      sel = new Set([id])
      anchor = i
    }
    cursor = i
    onselect(shown[i])
  }

  const PALETTE = [
    '#e53e3e',
    '#ed8936',
    '#ecc94b',
    '#48bb78',
    '#38b2ac',
    '#4299e1',
    '#9f7aea',
    '#ed64a6',
  ]
  let bulkTag = $state('')
  function addBulkTag() {
    const tag = bulkTag.trim()
    if (!tag) return
    onbulk?.(selectedIds(), { addTag: tag })
    bulkTag = ''
  }

  let lastFocus = 0
  $effect(() => {
    const f = focus
    if (!f || f.n === lastFocus) return
    if (!rows.some((r) => r.id === f.id)) return
    lastFocus = f.n
    // A filter could hide the row; the palette asked for it explicitly, so clear them.
    query = ''
    typeFilter = ''
    onlyWarn = false
    const i = shown.findIndex((r) => r.id === f.id)
    if (i < 0) return
    pick(i, { shiftKey: false, ctrlKey: false, metaKey: false })
    queueMicrotask(() => {
      ensureVisible(i)
      scroller.scrollTop = Math.max(0, i * ROW - viewH / 2 + ROW)
    })
  })

  function onkeydown(e: KeyboardEvent) {
    if (e.key === 'ArrowDown' || e.key === 'ArrowUp') {
      e.preventDefault()
      const i = Math.max(
        0,
        Math.min(shown.length - 1, (cursor < 0 ? -1 : cursor) + (e.key === 'ArrowDown' ? 1 : -1)),
      )
      if (shown.length) {
        pick(i, e)
        ensureVisible(i)
      }
    } else if (e.key === 'Home' || e.key === 'End') {
      e.preventDefault()
      const i = e.key === 'Home' ? 0 : shown.length - 1
      if (shown.length) {
        pick(i, e)
        ensureVisible(i)
      }
    } else if (e.key === 'Enter' || e.key === 'Delete') {
      e.preventDefault()
      const ids = selectedIds()
      if (ids.length) onactivate(ids)
    } else if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'a') {
      e.preventDefault()
      sel = new Set(shown.map((r) => r.id))
    }
  }

  function dragstart(e: DragEvent, i: number) {
    if (!sel.has(shown[i].id)) pick(i, { shiftKey: false, ctrlKey: false, metaKey: false })
    dragging = { from: listId, ids: selectedIds() }
    e.dataTransfer?.setData('text/plain', `${dragging.ids.length} mods`)
    if (e.dataTransfer) e.dataTransfer.effectAllowed = 'move'
  }

  function dragover(e: DragEvent) {
    if (!dragging) return
    e.preventDefault()
    const rect = scroller.getBoundingClientRect()
    const y = e.clientY - rect.top
    if (y < 28)
      scroller.scrollTop -= 14 // edge autoscroll
    else if (y > rect.height - 28) scroller.scrollTop += 14
    dropAt = Math.max(0, Math.min(shown.length, Math.round((y + scroller.scrollTop) / ROW)))
  }

  function drop(e: DragEvent) {
    e.preventDefault()
    const d = dragging
    const at = dropAt
    dropAt = null
    dragging = null
    if (!d || at === null) return
    if (d.from === listId && listId === 'inactive') return // order there is fixed (by name)
    onmove(d.from, d.ids, at < shown.length ? shown[at].id : null)
  }
</script>

<section class="list">
  <header>
    <div class="hrow">
      <strong>{title}</strong>
      <span class="count"
        >{shown.length !== rows.length ? `${shown.length} / ` : ''}{rows.length}</span
      >
      <span class="grow"></span>
      <select
        class="small"
        bind:value={typeFilter}
        use:tip={{
          title: T('Filter by mod source'),
          text: T('Show only Ludeon, Steam Workshop, local, SteamCMD or git mods.'),
        }}
        aria-label="Filter by type"
      >
        <option value="">{t('All')}</option>
        {#each Object.entries(SOURCE) as [k, src] (k)}<option value={k}>{src.name}</option>{/each}
      </select>
      {#if listId === 'inactive'}
        <select
          class="small"
          use:tip={{ title: T('Sort'), text: T('How the inactive list is ordered.') }}
          aria-label="Sort by"
          value={inactiveSort.key}
          onchange={(e) => setInactiveSort(e.currentTarget.value as SortKey, inactiveSort.desc)}
        >
          <option value="name">{t('Name')}</option>
          <option value="author">{t('Author')}</option>
          <option value="modified">{t('Modified')}</option>
          <option value="type">{t('Type')}</option>
        </select>
        <button
          class="ghost icon small"
          use:tip={{
            title: inactiveSort.desc ? T('Descending') : T('Ascending'),
            text: T('Click to reverse the order.'),
          }}
          aria-label="Toggle sort direction"
          onclick={() => setInactiveSort(inactiveSort.key, !inactiveSort.desc)}
          ><span class:flip={!inactiveSort.desc}><Icon name="sort" size={15} /></span></button
        >
      {/if}
      <button
        class="ghost icon small toggle"
        class:on={onlyWarn}
        use:tip={{
          title: T('Show only mods with warnings'),
          text: T('Hides every mod that has no warning or error.'),
        }}
        aria-label="Show only mods with warnings"
        aria-pressed={onlyWarn}
        onclick={() => (onlyWarn = !onlyWarn)}><Icon name="alert" size={15} /></button
      >
    </div>
    <label class="search">
      <Icon name="search" size={14} />
      <input type="search" placeholder={t('Search name, author, package id…')} bind:value={query} />
    </label>
  </header>
  <div
    class="scroll"
    role="listbox"
    aria-label={title}
    aria-multiselectable="true"
    tabindex="0"
    bind:this={scroller}
    bind:clientHeight={viewH}
    onscroll={(e) => {
      hoverOut()
      scrollTop = e.currentTarget.scrollTop
    }}
    {onkeydown}
    ondragover={dragover}
    ondragleave={() => (dropAt = null)}
    ondrop={drop}
  >
    <div class="spacer" style:height="{shown.length * ROW}px" style:--row-h="{ROW}px">
      {#each visible as r, k (r.id)}
        {@const i = start + k}
        {@const w = warnings[r.id]}
        {@const [tag, cls] = TYPE[r.mod_type] ?? TYPE.Unknown}
        <div
          class="row"
          class:selected={sel.has(r.id)}
          class:invalid={!r.valid}
          role="option"
          aria-selected={sel.has(r.id)}
          tabindex="-1"
          style:transform="translateY({i * ROW}px)"
          onmouseenter={(e) => hoverIn(r, e)}
          onmouseleave={hoverOut}
          draggable="true"
          onclick={(e) => pick(i, e)}
          ondblclick={() => onactivate(selectedIds())}
          oncontextmenu={(e) => {
            e.preventDefault()
            hoverOut()
            if (!sel.has(r.id)) pick(i, { shiftKey: false, ctrlKey: false, metaKey: false })
            oncontext?.(r, selectedIds(), e.clientX, e.clientY)
          }}
          onkeydown={() => {}}
          ondragstart={(e) => {
            hoverOut()
            dragstart(e, i)
          }}
          ondragend={() => {
            dragging = null
            dropAt = null
          }}
        >
          {#if r.color}<span class="mark" style:background={r.color}></span>{/if}
          {#if prefs.sourceIcons}
            {@const src = SOURCE[r.mod_type] ?? SOURCE.Unknown}
            <span class="src" title={src.label}><Icon name={src.icon} size={16} /></span>
          {:else}
            <span class="tag {cls}">{tag}</span>
          {/if}
          {#if prefs.typeIcons}<span class="kind" class:cs={r.csharp}
              >{r.csharp ? 'C#' : 'XML'}</span
            >{/if}
          <span class="name">{r.name}</span>
          <span class="author">{r.authors}</span>
          {#if saveMark(r) === 'new'}<span class="new">{t('New')}</span
            >{:else if saveMark(r) === 'insave'}<span class="upd"
              ><Icon name="save" size={14} /></span
            >{/if}
          {#if prefs.recentDays && isRecent(r)}<span class="upd"
              ><Icon name="download" size={14} /></span
            >{/if}
          {#if !r.valid}<span class="badge err"><Icon name="error" size={16} /></span
            >{:else if w}<span class="badge" class:err={w.some(isError)}
              ><Icon name={w.some(isError) ? 'error' : 'alert'} size={16} /></span
            >{:else if r.unsupported_version}<span class="badge"
              ><Icon name="alert" size={16} /></span
            >{/if}
        </div>
      {/each}
      {#if dropAt !== null}<div
          class="drop"
          style:transform="translateY({dropAt * ROW - 1}px)"
        ></div>{/if}
    </div>
    {#if !shown.length}
      <p class="empty">{rows.length ? t('No matches.') : t('Nothing here.')}</p>
    {/if}
  </div>
  {#if sel.size > 1}
    <div class="bulk" role="toolbar" aria-label={t('Selected mods')}>
      <strong>{t('{n} selected', { n: sel.size })}</strong>
      <button class="small" onclick={() => onactivate(selectedIds())}
        >{listId === 'active' ? t('Disable') : t('Enable')}</button
      >
      <span class="sw">
        {#each PALETTE as c (c)}
          <button
            class="dot"
            style:background={c}
            aria-label={c}
            onclick={() => onbulk?.(selectedIds(), { color: c })}
          ></button>
        {/each}
        <button
          class="dot none"
          aria-label={t('No color')}
          title={t('No color')}
          onclick={() => onbulk?.(selectedIds(), { color: null })}
        ></button>
      </span>
      <input
        class="tagin"
        placeholder={t('Add tag…')}
        aria-label={t('Add tag…')}
        bind:value={bulkTag}
        onkeydown={(e) => e.key === 'Enter' && addBulkTag()}
      />
      <span class="grow"></span>
      <button
        class="ghost icon small"
        aria-label={t('Clear selection')}
        onclick={() => (sel = new Set())}><Icon name="close" size={14} /></button
      >
    </div>
  {/if}
</section>

<style>
  .list {
    display: flex;
    flex-direction: column;
    min-width: 0;
    min-height: 0;
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: var(--radius);
    overflow: hidden;
  }
  header {
    display: grid;
    gap: 0.5rem;
    padding: 0.6rem 0.65rem 0.65rem;
    border-bottom: 1px solid var(--line);
  }
  .hrow {
    display: flex;
    align-items: center;
    gap: 0.35rem;
    min-width: 0;
  }
  .hrow strong {
    font-size: 1.1rem;
    font-weight: 650;
    letter-spacing: -0.012em;
    padding-left: 0.15rem;
    white-space: nowrap;
  }
  .grow {
    flex: 1;
  }
  .count {
    color: var(--dim);
    font-variant-numeric: tabular-nums;
    margin-left: 0.15rem;
    white-space: nowrap;
  }
  header select {
    min-height: var(--control-h-sm);
    flex: 0 1 auto;
    min-width: 3.6rem;
    max-width: 7rem;
    padding-left: 0.55rem;
    padding-right: 1.6rem;
    text-overflow: ellipsis;
    font-size: 0.93em;
  }
  .toggle.on {
    background: color-mix(in srgb, var(--warn) 18%, transparent);
    color: var(--warn);
    border-color: color-mix(in srgb, var(--warn) 45%, transparent);
  }
  .flip {
    display: inline-flex;
    transform: scaleY(-1);
  }
  .search {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    min-height: var(--control-h);
    background: var(--panel-2);
    border: 1px solid var(--line);
    border-radius: var(--radius-sm);
    padding: 0 0.65rem;
    color: var(--dim);
  }
  .search:focus-within {
    border-color: var(--accent);
    outline: 2px solid color-mix(in srgb, var(--accent) 35%, transparent);
  }
  .search input {
    flex: 1;
    min-width: 0;
    min-height: 0;
    align-self: stretch;
    border: 0;
    outline: none;
    background: transparent;
    padding: 0;
    color: var(--fg);
  }

  .scroll {
    position: relative;
    flex: 1;
    overflow-y: auto;
    outline: none;
  }
  .scroll:focus-visible {
    box-shadow: inset 0 0 0 2px color-mix(in srgb, var(--accent) 60%, transparent);
  }
  .spacer {
    position: relative;
  }
  .row {
    position: absolute;
    left: 0;
    right: 0;
    height: var(--row-h);
    display: flex;
    align-items: center;
    gap: 0.6rem;
    padding: 0 0.8rem;
    user-select: none;
    cursor: default;
    white-space: nowrap;
  }
  .row::after {
    content: '';
    position: absolute;
    inset: auto 0.6rem 0;
    border-bottom: 1px solid color-mix(in srgb, var(--line) 55%, transparent);
  }
  .row:hover {
    background: var(--hover);
  }
  .row.selected {
    background: var(--sel);
  }
  .row.selected::after {
    border-color: var(--sel-line);
  }
  .row.invalid .name,
  .row.invalid .author,
  .row.invalid .src {
    opacity: 0.55;
  }
  /* The user's own colour label. */
  .mark {
    position: absolute;
    left: 3px;
    top: 5px;
    bottom: 5px;
    width: 3px;
    border-radius: 3px;
  }
  .src {
    display: inline-flex;
    flex: none;
    color: var(--dim);
  }
  .kind {
    flex: none;
    width: 1.9rem;
    font: 600 0.68rem/1.5 var(--mono);
    text-align: center;
    color: var(--dim);
    border: 1px solid transparent;
    border-radius: 4px;
  }
  .kind.cs {
    color: var(--fg);
    background: var(--panel-2);
    border-color: var(--line);
  }
  .name {
    overflow: hidden;
    text-overflow: ellipsis;
    flex: 0 1 auto;
    min-width: 0;
    font-weight: 550;
  }
  .author {
    color: var(--dim);
    overflow: hidden;
    text-overflow: ellipsis;
    flex: 1 1 0;
    min-width: 0;
    font-size: 0.9em;
  }
  .new {
    flex: none;
    font-size: 0.72rem;
    font-weight: 650;
    padding: 0 0.4rem;
    border-radius: 4px;
    color: var(--accent);
    background: color-mix(in srgb, var(--accent) 16%, transparent);
  }
  .upd {
    display: inline-flex;
    color: var(--accent);
    flex: none;
  }
  .badge {
    display: inline-flex;
    color: var(--warn);
    flex: none;
  }
  .badge.err {
    color: var(--err);
  }
  .tag {
    font-size: 0.66rem;
    font-weight: 700;
    letter-spacing: 0.02em;
    line-height: 1.5;
    width: 2.3rem;
    flex: none;
    text-align: center;
    color: var(--dim);
    background: var(--panel-2);
    border: 1px solid var(--line);
    border-radius: 4px;
  }
  .ludeon {
    color: var(--warn);
  }
  .workshop {
    color: var(--accent);
  }
  .local {
    color: var(--ok);
  }
  .drop {
    position: absolute;
    left: 0;
    right: 0;
    height: 2px;
    background: var(--accent);
    pointer-events: none;
  }
  .empty {
    color: var(--dim);
    text-align: center;
    margin: 0;
    padding: 2.5rem 1rem;
  }

  .bulk {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.5rem 0.65rem;
    border-top: 1px solid var(--line-strong);
    background: var(--panel-2);
    flex-wrap: wrap;
    animation: rise 0.14s ease-out;
  }
  .sw {
    display: inline-flex;
    align-items: center;
    gap: 0.25rem;
  }
  .dot {
    width: 1.15rem;
    height: 1.15rem;
    min-height: 0;
    padding: 0;
    border-radius: 50%;
    border: 2px solid transparent;
  }
  .dot:hover:not(:disabled) {
    border-color: var(--fg);
  }
  .dot.none {
    background: transparent;
    border: 2px dashed var(--line-strong);
  }
  .tagin {
    width: 7rem;
    min-height: var(--control-h-sm);
  }
</style>
