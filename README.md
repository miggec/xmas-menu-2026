# xmas-menu-2026

Christmas Day 2026 at Šejla & Miguel's.

| File | What it is |
|---|---|
| `index.html` | The guest menu: courses, cocktails, the full wine list, and the almond game |
| `prep.html` | Private prep page: shopping list, day-by-day to-do list, and the Christmas Day oven plan (ticks are saved in the browser) |
| `PLAN.md` | Master plan: who's bringing what, dietary needs, open questions |

Open either HTML file in a browser. Neither needs a build step.

## Languages

The guest menu is in English and Norwegian (Bokmål). Translations live in `i18n-no.js`, keyed by the English text, so anything without a Norwegian entry simply stays in English. The page picks a language in this order:

1. a `?lang=no` or `?lang=en` link, which is then remembered;
2. the choice made earlier with the English / Norsk switch at the top of the page, on that device;
3. the browser's language list, in the user's own order (whichever of Norwegian or English comes first);
4. a Norwegian time zone (Europe/Oslo) if neither language is listed;
5. otherwise English.

## Recipes

`recipes.html` holds every recipe for the day (not linked from the menu; `noindex`). The prep page's to-do and "The Day" rows link straight to the relevant recipe.
