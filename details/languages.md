## Languages

The API and most calendar content are available in 27 languages:

| Code | Language | Code | Language |
|---|---|---|---|
| `ar` | Arabic | `ms` | Malay |
| `cs` | Czech | `nl` | Dutch |
| `da` | Danish | `no` | Norwegian |
| `de` | German | `pl` | Polish |
| `el` | Greek | `pt` | Portuguese |
| `en` | English | `ro` | Romanian |
| `es` | Spanish | `ru` | Russian |
| `fi` | Finnish | `sv` | Swedish |
| `fr` | French | `tr` | Turkish |
| `hu` | Hungarian | `uk` | Ukrainian |
| `id` | Indonesian | `vi` | Vietnamese |
| `it` | Italian | `zh` | Chinese (Simplified) |
| `ja` | Japanese | `zh-Hant` | Chinese (Traditional) |
| `ko` | Korean |  | |

The current list:

```
GET /languages
```

returns an array of (shortened):

```json
[
  {"language_id": 1, "name": "Français", "iso_639_1": "fr"},
  {"language_id": 15, "name": "Norsk bokmål", "iso_639_1": "no"}
]
```

`name` is the language's own name, not its English name. How the API picks the response language is described in the [README](https://github.com/schedjoules/calendar-store-api#language).

If a language that matters to you or your users is missing, please contact us.
