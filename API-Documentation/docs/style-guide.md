# Writing conventions

These conventions apply to every page in the Device Operations API portal. They keep the content clear for engineers integrating the sample API and make the editorial decisions repeatable.

## Style guide precedence

Use the *Microsoft Manual of Style*, fourth edition (2012), as the primary style guide for this portfolio. Use the [Google Developer Documentation Style Guide](https://developers.google.com/style) for API and developer-documentation topics that the Microsoft guide does not cover. When the guides conflict, follow the Microsoft fourth edition for this portal and record the project decision here. Do not treat a rule from one guide as a universal rule when the other guide defines it differently.

The supplied Microsoft edition predates current online guidance, so this portal records its terminology conflicts. The Microsoft edition says *dialog box*; Google says *dialog*. Use *dialog box* for a UI window in this portal, and do not call it a `pop-up window`. The Microsoft edition spells the UI control *check box*; Google spells it *checkbox*. Use *check box* here. For UI actions, use *select* for text, cells, check boxes, and items in a list box or combo box list. Use *click* for other dialog options and buttons. Never write `click on`. Current Google guidance uses *select* for a broader set of UI actions; the supplied Microsoft edition controls here.

## Write for a task

Use sentence case for page titles, headings, and table headers. Give task pages goal-oriented headings, such as **Register a device** or **Resolve an alert**. Put the reader's goal or condition before the action when that order helps the reader act. Start procedural steps with an imperative verb, and include prerequisites, expected results, and recovery actions when they help the reader complete the task.

Use numbered lists only for steps that must happen in sequence. Use bullets for independent items. Keep list items grammatically parallel.

## Grammar and tone

- Prefer active voice when the actor matters. Name the actor that performs an API action.
- Use present tense to describe current contract behavior. Use future tense only for a genuinely future or conditional event.
- Address the reader as **you** in instructions. Use neutral descriptions for API behavior when a direct instruction would be awkward or inaccurate.
- Remove filler such as `please`, `simply`, `easily`, and `in order to`. Avoid `just`, `note that`, and `etc.`; retain a word only when it carries necessary meaning or reproduces an exact UI label or code value.
- Use *verify* when the reader checks a result. Use *ensure* only when the sentence means to make a condition certain. Prefer a direct instruction over `make sure`.

## Use terms precisely

| Term | Use |
|---|---|
| **device ID** | The API-assigned `id` used in device and child-resource paths. |
| **external ID** | The caller-supplied `external_id`, which is unique and immutable in this sample. |
| **access token** | The short-lived credential returned by `POST /auth/token` and sent with the `Bearer` scheme. |
| **fictional API or value** | The invented API, identifier, credential, or example value in this portfolio sample. Use *fictional* to describe invented content. |
| **local mock** | The Prism server that returns documented examples. It does not persist changes, validate credentials, or simulate production behavior. |
| **synthetic data** | Data generated to represent test or example data. Use this term only when the source establishes that the data is generated. It is not a synonym for *fictional API* or *mock server*. |

Use *sign in* and *sign out* for Internet accounts and services. Use *log on* and *log off* for computer or intranet accounts, unless the product's exact UI text uses another term. Use *type* when the user types text into a field. Use *enter* when the UI accepts more than one input method, such as typing a value or selecting one from a list. Use *choose* for a general decision and *select* only for a UI action covered by the Microsoft rule above. In API instructions, use *specify*, *provide*, or *set* when those verbs describe the request more precisely.

Use *parameter* for an input described by the OpenAPI contract. Use *argument* for a value passed to a command-line program when that is the command's terminology. Follow the source terminology when a tool or API defines its own labels. Use *endpoint*, *request*, *response*, *request body*, *response body*, and *schema* for their API meanings; use *payload* only when it adds clarity about data carried in a request or response.

## Format API content

- Format HTTP methods, status codes, endpoint paths, query and header names, JSON keys, command names, and literal values as code in prose. Do not add inline code formatting inside code blocks.
- Keep request examples consistent with the OpenAPI schema, including required fields, data types, enum values, and status codes.
- Use RFC 3339 UTC date-time values with a `Z` suffix in examples.
- Present the request before its matching success response.
- Document errors with the status code, stable error code, cause, and corrective action when the contract provides them.
- Label fictional examples and proposed policy clearly. Do not imply that the sample describes a production service.

## Numbers, dates, and examples

Spell out numbers from one through nine in general prose. Use numerals for 10 and above, measurements, time, and technical values. Preserve the exact spelling and formatting of identifiers, API values, dates, commands, and UI labels. Use examples that engineers can copy without guessing, and identify sample credentials and URLs as examples.

## Sources

- *Microsoft Manual of Style*, fourth edition, Microsoft Corporation, 2012. Supplied as the primary reference for this portfolio; relevant word-list entries include *dialog box* (p. 277), *ensure* and *enter* (p. 288), *sign in* and *sign out* (p. 382), and *select* (p. 377).
- [Google Developer Documentation Style Guide](https://developers.google.com/style), supplementary guidance for API and developer content when the primary reference does not define a rule.
- [Google word list](https://developers.google.com/style/word-list), used for terminology checks where it does not conflict with the primary reference.
