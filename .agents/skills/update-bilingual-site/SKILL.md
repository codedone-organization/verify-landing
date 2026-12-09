---
name: update-bilingual-site
description: Apply when changing this website so the Russian and English versions remain consistent.
---

# Update both language versions

For every website change, apply the corresponding change to both the Russian and English versions in the same task. Keep the meaning, behavior, and presentation equivalent, adapting wording naturally for each language.

The site is in `index.html`. Most translated text uses paired `data-ru` and `data-en` attributes; language-dependent page metadata, accessibility labels, and interaction messages are also handled in the `setLanguage` function and other JavaScript. Update all relevant language-dependent content, including newly added text and dynamic states. Shared layout, styles, and functionality should work for both languages.

Check the affected content and behavior in both language modes, including the language switch where relevant. If a requested change cannot be applied to one version, explain the limitation rather than silently leaving the versions inconsistent.
