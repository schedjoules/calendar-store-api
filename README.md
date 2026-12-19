## SchedJoules Calendar Service API

Public calendars for your app: holidays, sports, TV, weather, financial events and more, about 138,000 calendars in 27 languages. Your app shows our catalogue, your user picks a calendar, and your app (or the user's calendar app) fetches its events from a feed that stays up to date.

**New here? Follow [Set Yourself Up](#set-yourself-up) below, then the [Integration Guide](https://github.com/schedjoules/calendar-store-api/blob/master/details/integration_guide.md).** Working with a coding agent? Give it [AGENTS.md](https://github.com/schedjoules/calendar-store-api/blob/master/AGENTS.md) and [llms-full.txt](https://github.com/schedjoules/calendar-store-api/blob/master/llms-full.txt), which holds every page in one file. Example responses and feeds are in [examples/](https://github.com/schedjoules/calendar-store-api/tree/master/examples).

## Set Yourself Up

Take a first look with our public test key. It gives the complete API, and every calendar returns its real events, limited to the next 5:
```
curl 'https://api.schedjoules.com/pages/115673' -H 'Authorization: Token token="0443a55244bb2b6224fd48e0416f0d9c"'
```

Then build with your own key, in four steps.

### 1. Request a key

Request it at [schedjoules.com/api-key](https://www.schedjoules.com/api-key). You confirm your email address and the key is shown at once. It works for 30 days, with the next 5 events per calendar, and you accept the [API Terms of Service](https://www.schedjoules.com/api-terms) when you request it. Send it on every request:
```
Authorization: Token token="{YOUR_API_KEY}"
```

### 2. Show the catalogue

```
curl 'https://api.schedjoules.com/pages?locale=de&location=de' -H 'Authorization: Token token="{YOUR_API_KEY}"'
```
This returns the home page for a user in Germany, in German. A page holds `page_sections` with `items`: an item with `item_class: "page"` opens another page, an item with `item_class: "calendar"` is a calendar the user can pick. See [Pages](#pages).

### 3. Register each user

Your key uses the account route: a user's feeds return events only while that user has an active license, and you register it. Create one random [user identifier](#unique-anonymous-user-identifier) `u` per user, and register it once, when the user first gets calendars:
```
curl -X POST 'https://api.schedjoules.com/accounts/{u}/licenses' -H 'Content-Type: application/json' -H 'Authorization: Token token="{YOUR_API_KEY}"' -d '{"product_id": "premium", "expiration_date": "2027-01-31T23:59:59Z"}'
```
Post a later date to extend a user, and a date in the past to stop their calendars. See [step 4 of the Integration Guide](https://github.com/schedjoules/calendar-store-api/blob/master/details/integration_guide.md#step-4-register-each-user) and [Accounts](https://github.com/schedjoules/calendar-store-api/blob/master/details/accounts.md).

### 4. Fetch a calendar

Take a calendar item's `url` as it is and append the same `u`:
```
curl '{url}&u={u}'
```
The feed is iCalendar ([RFC 5545](https://tools.ietf.org/html/rfc5545)); add `.jscalendar` to its path for JSON ([RFC 8984](https://www.rfc-editor.org/rfc/rfc8984)). A user who is not registered, or whose license ended, gets a placeholder event instead of the calendar. The [Integration Guide](https://github.com/schedjoules/calendar-store-api/blob/master/details/integration_guide.md) takes it from here: showing events in your app, syncing into the device calendar, and keeping it in sync.

Keys issued under a separate agreement keep working as they always have: step 3 applies to them only if we enabled the account route for that key.

## Licensing

The API is licensed per app. The price is **EUR 0.06 per active user per month, with a minimum of EUR 300 per month**. A user counts as active in a month when they have at least one SchedJoules calendar in your app that month; users who only browse are not counted. Instead of the per-user price, we can also agree a revenue share on the payments your users make for calendar content.

Trial and production keys follow the same [API Terms of Service](https://www.schedjoules.com/api-terms); a production key is paid and returns every event. To move your key to production, reply to the mail that brought your key, or write to support@schedjoules.com with your app name, platforms and expected number of users.

## Unique Anonymous User Identifier

Every feed URL ends in `&u={unique_anonymous_user_identifier}`:
* Create it once per user (or install): random, at least 20 characters. A UUID works.
* Use the same value for every feed of that user, and as the account id in the [Accounts API](https://github.com/schedjoules/calendar-store-api/blob/master/details/accounts.md) (step 3 above).
* It carries nothing about the person: no email address, name or device id.

It is used to count active users, for statistics, and to detect and prevent misuse of our content.

## Request Basics

| | |
|---|---|
| Base URL | `https://api.schedjoules.com/` |
| Authentication | Header `Authorization: Token token="{YOUR_API_KEY}"` |
| Format | JSON. Appending `.json` to a URL is not required |
| Transport | HTTPS. A plain HTTP request is redirected to HTTPS |
| Redirects | `GET /pages` answers with a `302` to the page it resolves to. Follow redirects |

A missing or unknown API key returns `401`:
```json
{"errors": {"status": 401, "title": "Invalid API key", "detail": "https://github.com/schedjoules/calendar-store-api#set-yourself-up"}}
```

### Versioning
There is one version, `v1`. You may send `Accept: application/vnd.schedjoules; version=1`, but it is optional and currently every request is served by v1.

Fields may be added to responses without a version change, so make sure your client ignores fields it does not know.

### Language
The response language is taken from, in this order:
1. the `locale` parameter
2. the `x-locale` header
3. the `Accept-Language` header

Only the first two letters are used, so `de_DE` and `de-AT` both mean `de`. `nb` is read as `no`. A language the API does not support falls back to English. See [Languages](https://github.com/schedjoules/calendar-store-api/blob/master/details/languages.md) for the list.

### Caching
Cache responses wherever possible.
* API responses carry an `ETag` and a `Last-Modified` header, and answer `304 Not Modified` to a matching `If-None-Match` or `If-Modified-Since`.
* They are sent with `Cache-Control: max-age=0, private, must-revalidate`: keep your copy, but revalidate it before using it again.

## Pages
The API is built around pages. A page represents a view in your app: a football page lists the teams in a league, so the user can pick a team and add its matches to their calendar.

* `GET /pages?locale={ISO 639-1}&location={ISO 3166-1 alpha-2}` starts from the user's country. Without `location`, or with an unknown one, you get the default catalogue of your key.
* `GET /pages/{page_id}?locale={ISO 639-1}` opens a page by its id.

See [Pages](https://github.com/schedjoules/calendar-store-api/blob/master/details/pages.md) for the full response format, and [Search](https://github.com/schedjoules/calendar-store-api/blob/master/details/search.md) for finding calendars by name.

## Rules

These summarise the [API Terms of Service](https://www.schedjoules.com/api-terms); the terms decide.

### Attribution
Every screen where users browse, search or pick SchedJoules calendars shows the line **Calendars by SchedJoules**, unless your agreement with us says otherwise.

* Plain text in your secondary text style is enough; a logo is not required. You may link it to `https://www.schedjoules.com`.
* Translate "Calendars by" with the rest of your app; keep "SchedJoules" as it is.
* It must be visible where the content is chosen: an About screen or a footer elsewhere in the app does not count.
* Where it goes on each screen: [A Basic UI](https://github.com/schedjoules/calendar-store-api/blob/master/details/ui.md#attribution) and [Embedding the Catalogue](https://github.com/schedjoules/calendar-store-api/blob/master/details/embedding.md#attribution).

### Data Usage and Restrictions
* Show calendar content only to the users of your app; do not use it for anything else.
* Do not store it in a database, other than on the user's own device for performance.
* Do not resell, redistribute or offer it through another API or feed.
* One key per app: do not share it or use it in another app.

### Rate Limits
There are currently no rate limits. Requests are monitored, and we may reach out if we see a way to make your integration more efficient.

## More Information

Building:
* [Integration Guide](https://github.com/schedjoules/calendar-store-api/blob/master/details/integration_guide.md)
* [Android](https://github.com/schedjoules/calendar-store-api/blob/master/details/android.md) · [iOS](https://github.com/schedjoules/calendar-store-api/blob/master/details/ios.md)
* [A Basic UI](https://github.com/schedjoules/calendar-store-api/blob/master/details/ui.md) · [Embedding the Catalogue in an Existing App](https://github.com/schedjoules/calendar-store-api/blob/master/details/embedding.md)
* [In-app Purchases and Accounts](https://github.com/schedjoules/calendar-store-api/blob/master/details/accounts.md)

Reference:
* [Pages](https://github.com/schedjoules/calendar-store-api/blob/master/details/pages.md) · [Calendars](https://github.com/schedjoules/calendar-store-api/blob/master/details/calendars.md) · [Search](https://github.com/schedjoules/calendar-store-api/blob/master/details/search.md) · [Top, New, Next](https://github.com/schedjoules/calendar-store-api/blob/master/details/top_new_next.md)
* [Countries](https://github.com/schedjoules/calendar-store-api/blob/master/details/countries.md) · [Languages](https://github.com/schedjoules/calendar-store-api/blob/master/details/languages.md)
* [Weather](https://github.com/schedjoules/calendar-store-api/blob/master/details/weather.md) · [Pregnancy and Countdown Calendars](https://github.com/schedjoules/calendar-store-api/blob/master/details/user_input_calendars.md) · [Alarms](https://github.com/schedjoules/calendar-store-api/blob/master/details/alarms.md)

Other:
* [FAQ](https://github.com/schedjoules/calendar-store-api/blob/master/details/faq.md)
* [Deprecations and Changes](https://github.com/schedjoules/calendar-store-api/blob/master/details/deprecation_and_changes.md)
* [SDKs](https://github.com/schedjoules/calendar-store-api/blob/master/details/sdks.md): the iOS and Android SDKs and the Swift client library are deprecated; integrate the REST API directly.

## Feedback and Support
If you have a feature request or have found a bug, open a GitHub issue or email support@schedjoules.com.
