# Internationalisation

The site ships in Norwegian (`nb-NO`) and English (`en-US`) using
[`@nuxtjs/i18n`](https://i18n.nuxtjs.org/). No user-facing string is written
directly into a template.

## Where the files are

```
i18n/locales/nb-NO.json    Norwegian
i18n/locales/en-US.json    English
config/i18n.config.ts      runtime configuration
```

Locale files are named after language and country code, separated by a hyphen.

## Using a translation

Call `$t()` with the key path in a template, or `t()` from `useI18n()` in a
script:

```jsonc
// i18n/locales/en-US.json
{
  "index": {
    "banner": {
      "title": "Hello World!"
    }
  }
}
```

```vue
<template>
  {{ $t('index.banner.title') }}
</template>
```

**If the key does not exist, the key itself is rendered.** There is no error and
nothing fails — you get `index.banner.title` on the page. A literal dotted string
showing up in the UI almost always means a missing or misspelled key, or a key
added to one locale file and not the other.

## Adding a key

1. Add it to **both** locale files, in the same commit. Adding it to one leaves
   the other locale rendering raw key paths.
2. Put it where the page structure says it goes: the top-level keys mirror the
   routes in `pages/`, and nest down by subroute or section from there.
3. Use the key path to describe *where the string lives*, not what it says —
   `index.banner.title`, not `index.helloWorld`. Text changes; position does not.
4. Check the page in both locales before opening the pull request. Norwegian is
   usually the longer of the two, and it is where layout breaks first.

## Translating

Write the Norwegian yourself if you can. If you cannot, say so in the pull
request rather than committing a guess — a wrong translation is harder to catch
later than a missing one, because nothing renders as a raw key to give it away.
