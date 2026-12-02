# Nimbus – Privacy Policy

**Last updated:** December 2, 2026
**Extension:** Nimbus – Weather New Tab (Chrome extension)
**Developer:** Vallynor

Nimbus replaces Chrome's new tab page with a weather dashboard, a forecast, and a search bar for the web and AI assistants. It has **no accounts, no ads, no analytics, and no tracking**. The developer runs no servers and never receives, stores, sells, or shares any of your data.

## 1. Data stored only on your device

The following stays in your browser (`chrome.storage.local` and IndexedDB) and is never uploaded:

- Your settings: location mode, chosen city, units, language, clock format, layout, appearance, and forecast options
- Your search engine and AI assistant lists
- A cached copy of the latest weather response, so the new tab opens instantly
- Your last known position, reused for up to 30 minutes
- Any background image, GIF, or video you pick from your computer

You can delete all of it at any time by removing the extension.

## 2. Location and weather

To show the weather, Nimbus contacts **Open-Meteo** ([open-meteo.com](https://open-meteo.com)), a free weather service that needs no API key.

- **Automatic location:** Chrome asks for your permission first. If you allow it, Nimbus sends your coordinates, rounded to 4 decimal places, to `api.open-meteo.com` to get the forecast.
- **Manual city:** the city name you type is sent to `geocoding-api.open-meteo.com` to find it. Its coordinates are then used for the forecast.

Nothing else is sent: no name, no email, no browsing history, no identifiers. Open-Meteo's own [terms and privacy policy](https://open-meteo.com/en/terms) apply to those requests.

## 3. Search and AI questions

When you search or ask an AI assistant from the new tab, your text goes **directly to the site you chose** (for example Google, DuckDuckGo, ChatGPT, Claude, or Gemini), exactly as if you had typed it there yourself. The "Chrome default" option uses Chrome's own search engine through the `chrome.search` API.

Some AI sites (Claude, Gemini, Copilot, DeepSeek, and any you add without `%s` in the link) cannot take a question through a link. For those:

- Nimbus keeps your question in local storage for **at most 60 seconds**.
- When that site opens, a small script types the question into its chat box, sends it once, and deletes it right away.
- The script reads nothing else from the page.
- For sites you add yourself, Chrome asks for your permission first, and the script only runs on that site.

## 4. Site icons and background links

- If **"Real site icons"** is turned on, the icons for search engines and AI assistants are loaded from `icons.duckduckgo.com`, using only the site's domain name (for example `google.com`). You can turn this off in Settings → Search.
- If you set a **background from an internet link**, your browser loads that file directly from the site you entered.

## 5. Permissions and why they are needed

| Permission | Why |
| --- | --- |
| `storage`, `unlimitedStorage` | Save your settings and your own background file locally |
| `geolocation` | Show the weather for where you are, only if you choose automatic location |
| `search` | Send searches to the search engine set in Chrome |
| `scripting`, optional site access | Type your question into an AI site you added yourself, only after you allow it |
| Access to `api.open-meteo.com`, `geocoding-api.open-meteo.com` | Get weather forecasts and find cities |
| Scripts on `claude.ai`, `gemini.google.com`, `copilot.microsoft.com`, `chat.deepseek.com` | Type and send your question there, as described in section 3 |

## 6. Data sharing

Nimbus does **not** sell, rent, share, or transfer your data to anyone. It does not use your data for advertising, profiling, creditworthiness, or any purpose other than the features described above.

The use of information received from Google APIs follows the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements.

## 7. Children

Nimbus does not knowingly collect any personal information from anyone, including children under 13.

## 8. Changes to this policy

If this policy changes, the new version will be published on this page with a new "Last updated" date.

## 9. Contact

For questions about this policy, please [open an issue](../../issues) in this GitHub repository.
