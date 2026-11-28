---
name: web-i18n
description: Design, implement, audit and migrate internationalization in any web application. Use when adding a language, extracting hardcoded strings, separating locale catalogs, reviewing whether all UI text is translatable, handling interpolation, plurals, dates, numbers, RTL, locale persistence, accessibility language attributes, or building a translation workflow. Framework-agnostic, with practical React/TypeScript examples.
---

# Web internationalization

A framework-agnostic baseline for making a web UI fully translatable and keeping it that way. If the
repository already has an i18n policy, that policy wins; use this document for what is not decided
and as a review checklist.

## Non-negotiable rules

1. **Every user-visible string goes through translation.** Labels, buttons, titles, hints,
   placeholders, empty states, validation errors, notifications, dialogs, `aria-label`, `alt`,
   `title`, loading labels and table captions. No literals in components.
2. **One catalog per language, in its own file.** Never mix languages in the same file and never
   keep translations inline in the provider or the components.
3. **The source language is explicit.** Either use stable semantic keys (`auth.signIn`) or the
   source-language string as the key. Pick one convention per project and document it.
4. **Missing keys fail visibly in development.** Fall back to the key or the source locale in
   production, but make missing entries detectable in tests or CI.
5. **Translate at render time, not at module load.** The active locale can change without a reload.
6. **Locale is application state.** Persist it, restore it, and expose it through one provider or
   service. Components never read `navigator.language` directly.
7. **Format with the locale, not with string concatenation.** Dates, times, numbers, currency,
   relative time and lists use `Intl` or the platform equivalent.
8. **Do not translate technical identifiers.** Client IDs, scope names, protocol values, table
   names, log messages, CSS classes and code identifiers stay as they are.
9. **No secrets or internal details in catalogs.** Catalogs are shipped to the browser.
10. **The document language must match the UI language.** Update `<html lang>` (and `dir` for RTL)
    whenever the locale changes.

## Recommended layout

Adapt names to the stack, but keep the separation:

```text
src/
  i18n/
    index.ts          # provider, context, locale detection, persistence
    locales/
      es.ts           # Spanish catalog
      en.ts           # English catalog
```

```ts
// src/i18n/index.ts
import { en } from './locales/en.js';
import { es } from './locales/es.js';

const catalogs = { en, es } as const;
export type Locale = keyof typeof catalogs;

export function translate(locale: Locale, key: string): string {
  return catalogs[locale][key] ?? key;
}
```

The provider only owns locale state, the active catalog and `t()`. It does not contain strings.

## Adding a string

1. Choose the key using the project convention.
2. Add it to **every** catalog, including the source language.
3. Use it through `t()` in the component.
4. Verify interpolation, pluralization and formatting.
5. Run the i18n audit and the UI tests.

Never add a key to only one language. A key that exists only in the source catalog is a bug.

## Interpolation and plurals

Prefer named placeholders over concatenation, because word order changes between languages:

```ts
t('greeting', { name: user.displayName }); // "Hola, {name}"
```

For plurals, use the platform plural API (`Intl.PluralRules`) or the i18n library. Do not encode
plurals as `count === 1 ? ... : ...` in application code; some languages have more than two forms.

```ts
t('items', { count }); // handles zero/one/other per locale
```

## Formatting

Use locale-aware formatters. Do not hardcode `dd/mm/yyyy`, `,` as decimal separator or `$`.

```ts
new Intl.DateTimeFormat(locale, { dateStyle: 'medium' }).format(date);
new Intl.NumberFormat(locale, { style: 'currency', currency }).format(amount);
new Intl.RelativeTimeFormat(locale, { numeric: 'auto' }).format(-2, 'day');
```

Keep the time zone separate from the locale; they are different preferences.

## Accessibility

- Set `<html lang="es">` / `<html lang="en">` from the active locale.
- Set `dir="rtl"` when the locale requires it; use logical CSS properties
  (`margin-inline-start`, `padding-inline-end`, `inset-inline`) instead of left/right.
- Translate `aria-label`, `alt`, `title` and visually hidden text.
- Do not rely on the language of an icon or a color alone.
- Test the longest language and the RTL layout.

## Errors and API messages

User-facing errors are UI text and must be translated. Do not surface raw server messages or stack
traces.

Choose one of these patterns:

- The API returns stable error codes; the UI maps codes to catalog keys.
- The API returns a message; the UI translates it with `t(message)` and falls back to a generic
  translated message when the key is unknown.

```tsx
notify({
  title: t('No se pudo guardar'),
  description: cause instanceof Error ? t(cause.message) : t('Inténtalo de nuevo'),
});
```

Logs and developer errors stay in the source language and never go to the catalog.

## Audit

Before declaring the UI translated, grep the source for candidates and review each one:

- JSX/HTML text nodes: `>Some text<`
- Attributes: `label="..."`, `title="..."`, `placeholder="..."`, `aria-label="..."`
- String literals in components and client services that may reach the UI
- `throw new Error('...')` in the browser client
- Hardcoded dates, numbers, currencies and language names

Then verify:

1. Every key used by `t()` exists in every catalog.
2. Every catalog has the same key set (or an explicit allowlist for unfinished locales).
3. No component contains translatable literals.
4. `document.documentElement.lang` changes with the locale.
5. Switching language without reload updates the UI.
6. Tests cover at least one non-source locale.

A useful CI check is a small script that extracts `t('...')` keys and compares them with each
catalog. Keep it in the repository rather than relying on review.

## Migration of an existing UI

1. Inventory strings by screen and component.
2. Extract the source language into a catalog; keep the source strings as keys if that reduces risk.
3. Introduce the provider and `t()` without changing behavior.
4. Replace literals screen by screen, starting with layout, navigation and auth.
5. Add the second language and test the full flow in both languages.
6. Add the audit script and CI check.
7. Remove dead keys and duplicated catalogs.

Do not attempt a single massive rewrite. Small, reviewable batches keep the fallback path working.

## Review checklist

- [ ] No translatable literal remains in components.
- [ ] Every visible text, attribute and error uses `t()`.
- [ ] Catalogs are separated per language and have the same keys.
- [ ] Interpolation uses named placeholders.
- [ ] Plurals use the platform or library plural rules.
- [ ] Dates, numbers and currency use locale-aware formatting.
- [ ] `<html lang>` and `dir` follow the active locale.
- [ ] Locale is persisted and restored.
- [ ] Missing keys are detectable in development/CI.
- [ ] Technical identifiers and developer logs are not translated.
- [ ] The non-source language and RTL layout have been tested.
