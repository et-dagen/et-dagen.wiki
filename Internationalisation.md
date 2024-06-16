
Our project utilised i18n for translation of content on the website. These languages, or locales, are located in the `locales/` directory. Here, files are named after their language code and country code (separated by hyphon). An example will be `en-US.json` for US English.

When using `i18n` in templates, we utilise the imported function `t()` where you pass in a string, which will map to the corresponding translation/language in your json file. An example is shown below.

## Example of usage of `t()` in template
```jsonc
// locales/en-US.json
index: {
  banner: {
    title: "Hello World!",
  }
}
```

```vue
<template>
  {{ $t('index.banner.title') }} // renders "Hello World!" for english locales.
</template>
```

**NB!** Note that when the string passed to the `t()` does not correspond to a route in the current language's json file, the output will be the literal string passed to the function.

In addition, it is wise to structure the json files in a logical manner. To some extent, this has been attempted by mimicing the hierarchy of the pages for the website. Therefore, the "main children" of the object will be the primary routes found directly in `pages/`, and the child is then further divided down into different subroutes and/or categories depending on the usage case.