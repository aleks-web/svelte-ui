# `@aleks-web/ui` component reference

This file is the canonical human- and AI-readable API reference. Update it whenever an exported component, prop, type, default value, variant or behavior changes.

## Conventions

Import public APIs from the package root:

```svelte
<script lang="ts">
  import { Button, DataTable, toast, type DataTableColumn } from '@aleks-web/ui';
</script>
```

Most components accept `class` for root-level additions. Classes are merged with component styles. Visual variants are implemented with Tailwind Variants; their public values are listed below. Components using `$bindable` support Svelte's `bind:` syntax.

## Actions and compact indicators

### `ActionMenu`

Compact accessible overflow menu for contextual actions.

- Required `options: ActionMenuOption[]`; every option has `id`, `label` and optional `description`, `disabled`, `icon`, `tone` (`default | warning | danger`).
- `ariaLabel='Действия'`, `disabled=false`, `class?`, `onSelect?(option)`, `onOpenChange?(open)`.

```svelte
<ActionMenu options={actions} onSelect={(action) => runAction(action.id)} />
```

### `Button`

Standard action or form button. It forwards ordinary HTML button attributes and can render a loading spinner.

- `variant`: `primary` (default), `secondary`, `soft`, `danger`, `success`, `warning`, `ghost`, `link`.
- `size`: `default` (default), `inline`, `xs`, `compact`, `icon`.
- `fullWidth=false`, `loading=false`, `disabled=false`, `children?`, `class?`.

```svelte
<Button variant="success" loading={saving} onclick={save}>Сохранить</Button>
<Button variant="ghost" size="icon" aria-label="Закрыть"><CloseOutline /></Button>
```

### `Badge`

Compact status, count or label. `circle` is intended for short counts.

- `variant`: `neutral` (default), `primary`, `info`, `success`, `warning`, `danger`, `violet`.
- `size`: `small` (default), `default`.
- `shape`: `pill` (default), `circle`.
- `children` is required; `title?`, `style?`, `class?`.

```svelte
<Badge variant="success">Активен</Badge>
<Badge variant="info" shape="circle">3</Badge>
```

### `FilterButton`

Composite button for opening a filter drawer and resetting active filters without shifting surrounding layout.

- `activeCount=0`, `label='Фильтры'`, `resetLabel='Сбросить'`, `class?`.
- `onOpen()` and `onReset()` are required.

```svelte
<FilterButton activeCount={filterCount} onOpen={() => filtersOpen = true} onReset={resetFilters} />
```

### `ExportMenu`

Reusable export action with a dropdown of formats.

- `label='Экспорт'`, `options=defaultExportOptions`, `variant='secondary'`, `size='default'`.
- `fullWidth=false`, `disabled=false`, `loading=false`, `class?`, `buttonClass?`.
- `onExport(format)` receives `xlsx` or `csv` by default.
- Exports: `ExportFormat`, `ExportMenuOption`, `defaultExportOptions`.

```svelte
<ExportMenu loading={exporting} onExport={(format) => exportRows(format)} />
```

## Form controls

### `TextField` and `TextArea`

Labeled, bindable text controls that forward native input/textarea attributes.

- Both require `label`, support bindable `value`, `description?`, `name?`, `id?`, `class?` and native attributes.
- `TextField`: `type` is `text | url | email | password | date`; `inputClass?`.
- `TextArea`: `rows=8`, `textareaClass?`, bindable `element` reference.

```svelte
<TextField label="Название" name="title" bind:value={title} required />
<TextArea label="Описание" name="description" bind:value={description} rows={6} />
```

### `Select`

Accessible Melt-based single select. Use instead of native `<select>` in application UI.

- `options: SelectOption[]` is required; each option has `value`, `label`, optional `disabled` and search-only `keywords`.
- `value` is bindable; `name?`, `placeholder='Выберите значение'`, `ariaLabel?`.
- `disabled=false`, `required=false`.
- `searchable=false` switches the trigger to a Melt combobox; `searchPlaceholder='Поиск…'` and `emptyText='Ничего не найдено'` configure its text.
- The open menu always matches the full visual trigger width, including the searchable trigger button.
- `size`: `default` (default), `compact`.
- `class?`, `triggerClass?`, `menuClass?`, `onChange(value)?`.

```svelte
<Select bind:value={status} options={statusOptions} name="status" ariaLabel="Статус" />
<Select bind:value={projectId} options={projects} searchable searchPlaceholder="Найти проект…" />
```

### `TagInput`

Accessible bindable list of short string values with keyboard entry and removal.

- Bindable `value: string[]`; optional `name`, `label`, `description`, `placeholder`, `ariaLabel`.
- `disabled=false`, `required=false`, `unique=true`, `maxTags=Infinity`.
- `separators=[',', ';']`; Enter, configured separators, blur and separator-containing paste commit values. Backspace on an empty input removes the final tag.
- `normalize?(value)` and `validate?(value)` customize accepted values; `invalidText`, `class`, `inputClass`, `onChange?(values)` are optional.
- `actions?` renders compact actions at the right edge of the label row without coupling the component to a particular reset or restore behavior.

```svelte
<TagInput
  bind:value={extensions}
  name="allowedExtensions"
  label="Разрешённые расширения"
  normalize={(value) => value.startsWith('.') ? value.toLowerCase() : `.${value.toLowerCase()}`}
/>
```

### `Checkbox`

Accessible independent boolean/multiple-choice control. Do not use for mutually exclusive choices.

- `checked` is bindable and accepts `boolean | 'indeterminate'`.
- `children?`, `name?`, `value?`, `disabled=false`, `required=false`, `ariaLabel?`.
- `class?`, `labelClass?`, `onChange(state)?`, `onclick?`.

```svelte
<Checkbox bind:checked={enabled} name="enabled">Активен</Checkbox>
```

### `RadioGroup` and `Radio`

Visible single-choice control. Place `Radio` children inside `RadioGroup`.

- `RadioGroup`: bindable `value`; required `children`; `name?`, `disabled?`, `required?`, `orientation?`, `loop?`, `ariaLabel?`, `class?`, `onChange?`.
- `Radio`: required `value`; `children?`, `disabled?`, `ariaLabel?`, `class?`, `indicatorClass?`, `labelClass?`.

```svelte
<RadioGroup bind:value={mode} name="mode" ariaLabel="Режим">
  <Radio value="delivery">Доставка</Radio>
  <Radio value="pickup">Самовывоз</Radio>
</RadioGroup>
```

### `Switch`

Compact bindable boolean toggle.

- Bindable `checked`; `name?`, `disabled=false`, `ariaLabel='Переключатель'`, `class?`, `onChange?(checked)`.
- Uses `role="switch"`, exposes `aria-checked` and visibly moves the thumb when its value changes.

```svelte
<Switch bind:checked={notificationsEnabled} />
```

### `ColorPicker`

Popover color selector with presets and optional custom color input.

- Bindable `value`; `options=defaultColorOptions`, `name?`, `ariaLabel?`.
- `disabled=false`, `required=false`, `allowCustom=true`, `class?`, `onChange(value)?`.
- Exports: `ColorPickerOption`, `defaultColorOptions`.

```svelte
<ColorPicker bind:value={statusColor} name="color" ariaLabel="Цвет статуса" />
```

### `SearchForm`

Styled search field with search and reset behavior.

- Required `onSearch(value)`; bindable `value`.
- `name='search'`, `label?`, `placeholder?`, `searchLabel?`, `resetLabel?`.
- `disabled=false`, `loading=false`, `canReset?`, `onReset?`, `class?`.

```svelte
<SearchForm bind:value={query} onSearch={applySearch} onReset={clearSearch} />
```

### `EditLineText`

Inline display-to-edit field. In display mode it looks like regular text; editing is explicitly activated.

- Bindable `text`; `blurCallback?(value)` for persistence.
- `maskOptions?` (IMask), `name?`, `placeholder?`, `maxlength?`, `ariaLabel?`, `emptyLabel?`.
- `class?`, `inputClass?`.

```svelte
<EditLineText bind:text={title} ariaLabel="Название" blurCallback={saveTitle} />
```

## Data presentation

### `DataTable`

Canonical table for all application data. It supports sorting, resizable/reorderable/hideable columns, persisted layout, loading isolation, row selection, action columns and scroll fades.

Required props:

- `rows: T[]`, `columns: DataTableColumn<T>[]`, `rowKey(row)`, `ariaLabel`.

Important optional props:

- Rendering: `cells?` snippet map, optional `toolbar` snippet, `emptyText`, `minWidth`, `class`, `rowClass?`, `density='default'` (`compact | default | comfortable`). The toolbar is rendered inside `DataTable` above the bordered table frame; built-in column settings stay aligned at its right edge.
- Sorting: `sort?`, `onSortChange?`; directions are `ASC | DESC`.
- Widths: `resizableColumns=true`, `resizeMode='fit'` (`fit | overflow`), min/max width, step and `onColumnResize?`.
- Persistence: `persistColumnWidths?`, `persistColumnLayout?`, `storageKey?`, `columnSettings?`,
  `defaultHiddenColumnIds?`, order/visibility callbacks. Default-hidden columns remain available in
  settings; resetting the layout restores this initial visibility set.
- Selection: `selectableRows?`, bindable `selectedRowKeys`, `isRowSelectable?`, `onSelectionChange?`, `selectionColumnWidth?`.
- Interaction: `onRowClick?`, `rowLabel?`.
- Loading and scrolling: `loadingSpinnerSize?`, `topFade?`, `bottomFade?` and fade heights.

Column fields: required `id`, `title`; optional `kind: 'data' | 'actions'`, `actionPlacement: 'start' | 'end'`, `width`, `align`, classes, sort settings, `resizable`, `hideable`, min/max width and `value(row)`. Action columns can be placed at either edge and resized when explicitly enabled. The resize handle of the last visible column stays inside the table, including resizable action columns. It does not add horizontal overflow to fitted or empty tables; horizontal scrolling remains available when the table or its contents exceed the viewport. In fit mode the final visible data column consumes free space so the header background reaches the table edge.

```svelte
<script lang="ts">
	import { DataTable, Button, SearchForm, type DataTableColumn } from '@aleks-web/ui';

	let query = $state('');
	const columns: DataTableColumn<Customer>[] = [
		{ id: 'name', title: 'Клиент', value: (row) => row.name, resizable: true },
		{ id: 'actions', title: '', kind: 'actions', hideable: false }
	];
</script>

<DataTable
	rows={customers}
	{columns}
	rowKey={(row) => row.id}
	ariaLabel="Клиенты"
	selectableRows
	bind:selectedRowKeys
	persistColumnLayout
	defaultHiddenColumnIds={['email']}
	storageKey="customers"
	cells={{ actions: actionsCell }}
>
	{#snippet toolbar()}
		<SearchForm
			bind:value={query}
			placeholder="Найти клиента…"
			onSearch={(value) => (query = value)}
		/>
	{/snippet}
</DataTable>

{#snippet actionsCell(row: Customer)}
	<Button size="compact" variant="secondary">Подробнее</Button>
{/snippet}
```

### `DataTableColumnSettings`

Low-level column visibility/order popover used with `DataTable` integrations.

- Required: `items: DataTableColumnSettingsItem[]`, `onReorder`, `onVisibilityChange`, `onReset`.
- Optional `ariaLabel`, `triggerText='Колонки'`.
- Opens from the bottom-right when space allows, stays inside the viewport, and limits scrolling to the column list. The header and footer remain visible.
- Reserves space for its scrollbar so column labels and controls are not covered. Opening and closing are animated unless reduced motion is requested by the operating system.

Prefer `DataTable`'s built-in `columnSettings` API unless building a specialized wrapper.

### `Pagination`, `PageSizeSelect`, `PaginationFooter`

- `Pagination`: `total`, `count`, `page`, `defaultPage`, `size`, `perPage`, `onPageChange`, `class?`.
- `PageSizeSelect`: bindable `value`; `options=[10,20,50,100]`, `name`, `label`, `disabled`, `onChange`, `class?`.
- `PaginationFooter`: required `total`, `page`, `pageSize`, `onPageChange`; optional `onPageSizeChange`, `pageSizeLabel`, `hideOnSinglePage`, `class`.

Use `PaginationFooter` for the standard combined table footer.

```svelte
<PaginationFooter {total} {page} {pageSize} onPageChange={setPage} onPageSizeChange={setSize} />
```

### `StatCard` and `StatsGrid`

`StatCard` renders one KPI; `StatsGrid` lays out and optionally collapses KPI cards.

`StatCard`:

- Required `label`; `value?`, `description?`.
- Snippets: `valueContent?`, `descriptionContent?`, `icon?`.
- `tone`: `default` (default), `primary`, `subtle`.
- `size`: `compact` (default), `default`; `valueSize`: `default`, `large`.
- `gradient?`, `border?` override backgrounds; class props target root/value/description/icon.

`StatsGrid`:

- Required `children`.
- `columns`: `two`, `three` (default), `four`; `gap`: `compact` (default), `default`.
- `collapsible=false`, `storageKey?`, `initiallyCollapsed=false`, `class?`, `wrapperClass?`.
- Server-safe preference helpers are exported from `@aleks-web/ui/stats-grid/persistence`.

```svelte
<StatsGrid columns="four" collapsible storageKey="catalog-stats">
  <StatCard label="Товары" value={productsCount} icon={productIcon} />
</StatsGrid>
```

### `OverflowReveal`

Reveals or loops horizontally clipped text.

- `children?`, `value?`, `class?`, `contentClass?`, `fadeWidth?`, `speed?`, `delay?`.
- `focusable?`, `title?`, `ariaLabel?`, `active?`.
- `trigger`: `self | external | both`; `externalBehavior`: `reveal | loop`.

### `Avatar`

User avatar with ordered fallback sources and an initials placeholder.

- Required `name`; `src?`, `fallbackSrcs?`, `size: small | default | large`, `class?`.
- Failed image sources are skipped automatically in the supplied order.

### `LinkifiedText`

Renders plain text while turning `http(s)` and `www.` URLs into safe links opened in a new tab.

- Required `text`; `class?`, `linkClass?`.

## Structure, navigation and scrolling

### `Tabs`

Pointer selection updates `value` and calls `onValueChange`, including controlled usage where the active value comes from URL state or another external source. Tab triggers are non-submitting buttons and are safe to place inside forms.

Accessible tab list with optional badges.

- Required `items: TabItem[]`, `children` snippet receiving the active item/value.
- Bindable `value`; `defaultValue?`, `orientation?`, `loop?`, `activateOnFocus?`, `ariaLabel?`.
- `class?`, `listClass?`, `triggerClass?`, `contentClass?`, `keepMounted?`, `onValueChange?`.
- Tab item: required `value`, `label`; optional `disabled`, `badge`, `badgeVariant`.
- A long horizontal tab list scrolls inside its own row and does not expand the page width.

```svelte
<Tabs items={tabs} bind:value={activeTab}>
  {#snippet children(value)}
    {#if value === 'general'}<GeneralTab />{:else}<HistoryTab />{/if}
  {/snippet}
</Tabs>
```

### `Spoiler`

Animated disclosure panel with a reusable gradient header.

- Required `children`; `summary?` snippet or `title?` text.
- Bindable `open`; `disabled?`, `ariaLabel?`, `class?`, `triggerClass?`, `contentClass?`.
- `animationDuration?`, `onOpenChange?`.
- Expanded content has `p-4` by default; use `contentClass` to override the spacing when needed.

```svelte
<Spoiler title="Категория" bind:open><CategoryFields /></Spoiler>
```

### `ScrollArea`

Custom scroll area with narrow hover-aware scrollbars and optional fades.

- Required `children`; `class?`, `contentClass?`, `contentStyle?`, `contentId?`.
- `horizontal=false`, `scrollbarSize?`, `scrollbarVisibility: 'always' | 'hover'`.
- `verticalStartOffset?`, axis labels, `onScrollStateChange?(state)`.

```svelte
<ScrollArea class="min-h-0 flex-1" scrollbarVisibility="hover">{content}</ScrollArea>
```

### `PageHeader`

На узких экранах заголовок, хлебные крошки и действия автоматически переносятся без
горизонтального переполнения. Компонент рассчитан на рабочую ширину от 320 px.

Compact page title row with breadcrumbs and actions. It can keep the semantic page heading while visually showing only breadcrumbs.

- Required `title`.
- `showTitle=true`; set it to `false` for a breadcrumbs-only layout. The title remains available to assistive technologies and `titleAfter` is hidden with it.
- `breadcrumbs?`, `titleAfter?` snippet, `actions?` snippet, `class?`.
- Breadcrumbs and actions align to the top edge, including in breadcrumbs-only layouts.

```svelte
<PageHeader title="Команда" breadcrumbs={[{ label: 'Настройки', href: '/settings' }, { label: 'Команда' }]}>
  {#snippet actions()}<Button>Пригласить</Button>{/snippet}
</PageHeader>

<PageHeader title="Команда" showTitle={false} breadcrumbs={[{ label: 'Настройки', href: '/settings' }, { label: 'Команда' }]} />
```

### `ResizableDrawer`

При ширине viewport меньше 640 px панель занимает всю доступную ширину, а изменение размера
отключается визуально. Внутреннее содержимое должно использовать адаптивные отступы.

Stack-friendly right drawer with shared overlay, enter/exit animation, optional resize handle and persisted width.

- Required `open`, `onClose`, `children`.
- Accessibility: provide `ariaLabel` or `ariaLabelledby`; optional `backdropLabel`.
- Width: `defaultWidth?`, `minWidth?`, `minViewportWidth?`, `maxWidth?`, `storageKey?`, `resizable=true`. `minViewportWidth` can enforce a viewport-relative minimum for wide detail drawers.
- Behavior: `closeOnBackdrop=true`, `zIndex?`, `showOverlay=true`. When several drawers are open,
  a backdrop click closes only the top drawer and preserves the rest of the stack.
- Styling: `panelClass?`, `overlayClass?`; bindable `panelElement`.

```svelte
<ResizableDrawer open={drawerOpen} onClose={() => drawerOpen = false} ariaLabel="Карточка клиента" storageKey="customer-drawer">
  <CustomerDetails />
</ResizableDrawer>
```

### `UrlState`

Router-neutral URL-state controller for shareable overlay stacks, tabs, filters, sorting and pagination.

- `createUrlState(adapter)` requires `getUrl()` and `navigate(url, options)`; the consumer connects its router.
- Readers: `getString`, `getStrings`, `getBoolean`, `getNumber`, `overlays`.
- Writers: atomic `update`, `setOverlays`, `openOverlay`, `closeOverlay`.
- `openOverlay` uses a repeated `overlay=kind:id` parameter and preserves stack order.
- Writes use `replace` history by default; opening an overlay uses `push` by default.
- Empty strings, `false`, `null` and `undefined` remove a parameter. Arrays become repeated parameters.
- Overlay identifiers accept only URL-safe identifier characters. Sensitive data must never be placed in URL state.

```ts
import { createUrlState } from "@aleks-web/ui";

const state = createUrlState({
  getUrl: () => page.url,
  navigate: (url, options) =>
    goto(url, {
      replaceState: options.history === "replace",
      keepFocus: options.keepFocus,
      noScroll: options.noScroll,
    }),
});

state.openOverlay({ kind: "task", id: "4711" });
state.update({ "task.tab": "comments", "filter.status": "active" });
```

### `TreeView`

Melt-based accessible single-selection tree for hierarchical navigation and lazy-loaded directory browsers.

- Required `items: TreeViewItem[]`; each item has `id`, `label` and optional `description`, `children`, `hasChildren`, `disabled`.
- Bindable `selected` and `expanded`; `loadingIds` marks expanded nodes whose children are loading.
- `ariaLabel`, `emptyText`, `loadingText`, `class`, `onSelect?(item)`, `onExpandedChange?(ids)`.
- `hasChildren=true` keeps the expander visible before lazy children arrive. Set it to `false` after loading an empty branch.

```svelte
<TreeView
  items={directories}
  bind:selected={selectedPath}
  bind:expanded={expandedPaths}
  {loadingIds}
  onExpandedChange={loadExpandedDirectories}
/>
```

## Files and media

### `FileDropzone` and `FileDropzoneItem`

Drag-and-drop file staging. Selection is local; the consumer decides when to upload.

`FileDropzone`:

- Bindable `files`; HTML-like `name?`, `accept?`, `multiple?`, `required?`, `disabled?`.
- Limits: `maxSize?`, `maxFiles?`.
- `size`: `default` (default), `compact`.
- Labels: `label?`, `description?`, `buttonLabel?`; `class?`.
- Extensibility: `trigger?` and `item?` snippets; `onFilesChange?(files)`.

`FileDropzoneItem` requires `file` and `onRemove`; optional `children` snippet.

```svelte
<FileDropzone bind:files accept="image/*" multiple maxFiles={8} onFilesChange={validateFiles} />
```

### `ImageViewer`

Lightbox for a full-size image.

- Required `src` and `trigger` snippet.
- `alt?`, `title?`, `triggerLabel?`, `class?`, bindable `open`, `onOpenChange?`.

```svelte
<ImageViewer src={image.url} alt={image.alt}>
  {#snippet trigger()}<img src={image.url} alt={image.alt} />{/snippet}
</ImageViewer>
```

### `ImageGallery`

Responsive Splide thumbnail gallery. Every thumbnail opens the full image in `ImageViewer`.

- Required `images: ImageGalleryItem[]`; each item has `src` and optional `alt`, `title`, `sourceUrl`.
- `label='Галерея изображений'`, `class?`.
- Images stay remote; the component does not download or persist them.

## Feedback and confirmation

### `ProgressBar`

Determinate or indeterminate accessible progress indicator.

- `value=null` renders indeterminate progress; otherwise it is clamped between zero and `max=100`.
- `tone: primary | success | danger | warning`, `ariaLabel='Прогресс'`, `class?`.

### `ToastViewport`, `toast`, `showFormResultToast`

Mount one viewport near the application root. Toasts are queued through exported functions.

- `ToastViewport`: `position='bottom-right'`; options `bottom-right`, `top-right`, `top-center`; `class?`.
- `toast({ title, description?, variant?, duration?, action? })`; variants are `info`, `success`, `warning`, `error`.
- `showFormResultToast` maps standard form results to toast feedback.

```svelte
<ToastViewport />
<Button onclick={() => toast({ title: 'Сохранено', variant: 'success' })}>Сохранить</Button>
```

### `ConfirmDialog`

Отступы и вертикальное расположение кнопок адаптированы для экранов от 320 px.

Melt-based confirmation dialog for destructive or consequential actions.

- Required `title`; optional `trigger` snippet. Omitting the trigger supports externally controlled `bind:open` dialogs.
- `children?`, `description?`, `confirmLabel?`, `cancelLabel?`.
- `variant`: `default`, `warning`, `danger`; trigger button variant/size/class can be configured.
- Long titles and descriptions remain centered and scroll safely within the viewport.
- The description flows directly into optional content and actions without decorative horizontal separators.
- `confirmForm?`, `disabled?`, `loading?`, bindable `open`, `closeOnOutsideClick?`.
- `onConfirm?`, `onOpenChange?`.

```svelte
<ConfirmDialog title="Удалить запись?" variant="danger" onConfirm={remove}>
  {#snippet trigger()}<Button variant="danger">Удалить</Button>{/snippet}
  Действие нельзя отменить.
</ConfirmDialog>
```

### `CopyLinkButton`

Copies the current browser URL or an explicitly supplied value and temporarily exposes the result through its visible label and accessible name.

- `value?: string | (() => string)` defaults to `window.location.href` at click time.
- `label='Скопировать ссылку'`, `copiedLabel='Ссылка скопирована'`, `errorLabel='Не удалось скопировать ссылку'`.
- `variant='secondary'`, `size='compact'`, `iconOnly=false`, `disabled=false`, `class?`.
- `resetAfter=2000`, `onCopied?(value)`, `onError?(error)`.
- Uses the Clipboard API when available and a synchronous browser fallback when the API is missing or denied by a sandboxed webview.

```svelte
<CopyLinkButton />
<CopyLinkButton iconOnly value={() => canonicalUrl()} />
```

### `Spinner`

Accessible loading indicator. `size` accepts `xs | sm | md | lg | xl` or a numeric pixel size; default is `md`. Also accepts `label?` and `class?`.

```svelte
<Spinner size="lg" label="Загружаем таблицу" />
```

## Ordering

### `SortableList`

Keyboard- and pointer-friendly reorderable list wrapper.

- Required `items`, `getKey(item)`, `children(item, index)`.
- `onReorder?(items)`, `itemLabel?(item)`, `ariaLabel?`, `disabled?`, `class?`, `itemClass?`.
- The component owns drag/reorder behavior; persistence remains the consumer's responsibility.

```svelte
<SortableList items={statuses} getKey={(item) => item.id} onReorder={saveOrder}>
  {#snippet children(status)}<StatusRow {status} />{/snippet}
</SortableList>
```

## Chat

### `ChatComposer`

Resizable multiline composer with Enter-to-send, Shift+Enter newline, emoji picker, character count, replies and optional staged attachments.

- Required `onSend(value, context)`; bindable `value`. The context includes `replyTo`.
- `onSendAttachments?(value, files, context)` enables combined file sending.
- `replyTo?`, `onCancelReply?` render and manage a reply preview.
- `confirmBeforeSend?(value, context)` can approve or reject a send before callbacks run.
- `id?`, `placeholder?`, `ariaLabel?`, `maxLength=4000`.
- `minHeight=112`, `maxHeight=320`, `resizable=true`, `disabled=false`.
- `attachments=false`, `attachmentAccept='*/*'`, `maxAttachmentSize=10 MiB`, `maxAttachments=5`, `class?`.
- With attachments enabled, pasting files from the clipboard stages them exactly like file-picker input.
- Send callbacks return `boolean | void` or a promise; `false` keeps the draft.

```svelte
<ChatComposer bind:value={draft} onSend={sendMessage} attachments onSendAttachments={sendWithFiles} />
```

### `ChatMessageList`

Scrollable chat transcript with channel metadata, sender avatars/fallbacks, clickable links, replies, attachments and optional deletion actions.

- Required `messages: ChatMessageListItem[]`.
- `loading=false`, `currentActorType='staff'`, `loadingText?`, `emptyText?`, `contentId?`.
- `attachmentUrl?(attachmentId)`, `autoScroll=true`.
- `canDeleteMessage?(message)`, `onDeleteMessage?`, `onDeleteAttachment?`, `class?`.
- `onReply?(message)` enables reply actions; `onNavigateReply?(messageId)` overrides navigation to the referenced message.
- Sender types are `customer | staff | system`; senders may provide ordered `avatarFallbackUrls`; attachments carry id, original name, MIME type and byte size.
- The viewport follows the newest message initially and after appends unless the reader has intentionally scrolled away.

```svelte
<ChatMessageList {messages} currentActorType="staff" attachmentUrl={(id) => `/api/chat/attachments/${id}`} />
```

## Choosing the correct component

- Data arranged in rows/columns: always start with `DataTable`.
- Many compact choices: `Select`; a small visible mutually exclusive set: `RadioGroup`; independent state: `Checkbox` or `Switch`.
- Destructive confirmation: `ConfirmDialog`, never browser `confirm()`.
- Page/feature-specific behavior belongs in a wrapper in the consuming application, not in this package.
- A component is universal only when its API makes sense without restaurant, order, customer, tenant or billing knowledge.

## Component laboratory

### `ComponentCatalog`

Complete two-scope component laboratory. It owns the registry, grouping, documentation and interactive examples
for all public package components. A consuming application contributes only its own catalog through a named snippet.

- `applicationGroups?: readonly ComponentCatalogGroup[]` — nested tabs for application-owned groups.
- `applicationCount?: number` — count shown on the top-level application tab.
- `applicationComponents?: Snippet<[activeGroup: string]>` — renders application entries for the active group.
- Package examples are lazy-mounted when an individual `ComponentShowcase` is expanded.

```svelte
<ComponentCatalog {applicationGroups} applicationCount={applicationEntries.length}>
  {#snippet applicationComponents(activeGroup)}
    {#each applicationEntries.filter((entry) => entry.group === activeGroup) as entry}
      <ComponentShowcase {...entry} scopeLabel="Компонент приложения">
        {#snippet demo()}<ApplicationDemo name={entry.name} />{/snippet}
      </ComponentShowcase>
    {/each}
  {/snippet}
</ComponentCatalog>
```

### `ComponentShowcase`

One lazily expanded documentation card used by `ComponentCatalog` and consuming applications.

- Required: `name`, `description`, `source`, `group`, `usage`, `importCode`.
- `props?: readonly string[]` lists the public component API.
- `scopeLabel='Компонент'` identifies the component source.
- `demo?: Snippet` renders a live or isolated example only while the card is open.

The package also exports read-only `packageComponentCatalog` and `packageComponentGroups` metadata for tooling.
