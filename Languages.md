# Languages

Every message, GUI text, button, rule name, bossbar title and scoreboard label in Vanish++ comes from a language file, so you can change or translate all of it.

## Choosing a Language

> 📁 `plugins/Vanishpp/config.yml` → `language: en-us`  
> 🔄 Apply: `/vreload`

Included languages:

| Code | Language |
| :--- | :--- |
| `en-us` | English (default) |
| `zh-cn` | Simplified Chinese |

## Where the Files Are

```
plugins/Vanishpp/languages/
├── messages_en-us.yml      ← chat messages, GUI text, buttons
├── messages_zh-cn.yml
├── scoreboards_en-us.yml   ← scoreboard labels
└── scoreboards_zh-cn.yml
```

The layout of the vanish scoreboard (which lines show up) is in `plugins/Vanishpp/scoreboards.yml`. See [[Scoreboard Configuration]].

## Editing Messages

Open the file for your language, change the text and run `/vreload`. Color codes (`&a`) and MiniMessage tags both work. Your changes are kept when you update the plugin: missing keys are added automatically, but existing ones are never overwritten.

## Adding Your Own Language

1. Copy `messages_en-us.yml` to `messages_<code>.yml` (for example `messages_de-de.yml`). Do the same for `scoreboards_en-us.yml` if you want translated scoreboard labels.
2. Translate the values. Keep the keys and placeholders like `%player%` as they are.
3. Set `language: <code>` in `config.yml` and run `/vreload`.

Any key your file is missing falls back to the English text, so a partial translation still works. Translations are welcome as a pull request on [GitHub](https://github.com/TheCommandCraft/Vanishpp).
