> [!WARNING]
> This page currently contains details on features not in the stable release yet. 

# AIOStreams Template Guide

This guide covers everything needed to create, understand and share AIOStreams configuration templates.

---

## Table of Contents

1. [What is a Template?](#what-is-a-template)
2. [Template JSON Structure](#template-json-structure)
3. [metadata Fields](#metadata-fields)
4. [Template Inputs (`inputs`)](#template-inputs)
5. [config Fields](#config-fields)
6. [Formatter Reference](#formatter-reference)
7. [Service ID Reference](#service-id-reference)
8. [Preset Structure](#preset-structure)
9. [Dynamic Expressions](#dynamic-expressions)
   - [`__if` — Conditional Array Items](#__if--conditional-array-items)
   - [`__switch` — Object Replacement](#__switch--object-replacement)
   - [`{{}}` — String Interpolation](#--string-interpolation)
10. [Template Placeholders](#template-placeholders)
11. [Full Example with Inputs](#full-example-with-inputs)
12. [Validation Rules](#validation-rules)

---

## What is a Template?

A template is a JSON file that describes a pre-configured AIOStreams setup. Templates can be loaded
from the frontend to apply a full or partial configuration to a user account. When loaded, the
template's `config` is merged into the user's existing data — fields present in the template
override, fields absent are left unchanged.

Templates can include **inputs** — user-defined options that are filled in by the user before the
template is applied. These allow a single template to be flexible (e.g. asking the user to choose a
formatter, or fill in an API key).

---

## Template JSON Structure

A template is a JSON object with exactly two top-level keys:

```json
{
  "metadata": { ... },
  "config": { ... }
}
```

`metadata` describes the template itself. `config` is a **partial** UserData object — every field is
optional. Only the keys you include will be applied.

---

## metadata Fields

| Field                  | Type                                      | Required | Description                                                                                                                 |
| ---------------------- | ----------------------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------- |
| `id`                   | `string` (1–100)                          | No       | Unique identifier. Auto-generated UUID if omitted. Use a namespaced form like `builtin.my-template` for built-in templates. |
| `name`                 | `string` (1–100)                          | **Yes**  | Display name shown in the template browser.                                                                                 |
| `description`          | `string` (1–1000)                         | **Yes**  | Short description of what the template does.                                                                                |
| `author`               | `string` (1–20)                           | **Yes**  | Author name or handle.                                                                                                      |
| `source`               | `"builtin"` \| `"custom"` \| `"external"` | No       | Origin of the template. Defaults to `"builtin"`.                                                                            |
| `version`              | semver string                             | No       | Template version. Defaults to `"1.0.0"`.                                                                                    |
| `category`             | `string` (1–20)                           | **Yes**  | Category shown in the template browser (e.g. `"Debrid"`, `"Usenet"`).                                                       |
| `services`             | `ServiceId[]`                             | No       | List of service IDs this template is relevant for. Used for filtering in the browser.                                       |
| `serviceRequired`      | `boolean`                                 | No       | Whether the user must have at least one matching service enabled before loading.                                            |
| `setToSaveInstallMenu` | `boolean`                                 | No       | Whether to switch the main menu to the save+install view after loading. Defaults to `true`.                                 |
| `sourceUrl`            | URL string                                | No       | The URL this template was fetched from (used for remote templates and auto-update).                                         |
| `inputs`               | `InputDefinition[]`                       | No       | User-fillable options shown in a dialog before the template is applied. See [Template Inputs](#template-inputs).            |


### Service Handling

The `services` and `serviceRequired` metadata fields control how debrid services are handled when the template is applied.

*   **`services` Undefined**: If the `services` array is not present in the `metadata`, all available debrid services will be shown in the service selection menu.  This is the default behavior.
*   **`serviceRequired` Absent/False**: If `serviceRequired` is not present or is set to `false`, the service selection screen will include a "Skip" button, allowing the user to apply the template without selecting a debrid service.
*   **`services` Defined**: If the `services` array is set to a specific array of `ServiceIds`, the service selection menu will be limited to only those services.
    *   **Empty Array `[]`**: If the `services` array is empty, the service selection screen is skipped entirely.
    *   **Single Service & `serviceRequired: true`**: If the `services` array contains a single `ServiceId` *and* `serviceRequired` is explicitly set to `true`, the service selection screen is skipped, and the template will automatically require the user to enter credentials for that specific service.


### Minimal metadata example

```json
{
  "metadata": {
    "id": "builtin.debrid-starter",
    "name": "Debrid Starter",
    "description": "A starter template for Debrid users.",
    "author": "Viren",
    "version": "1.0.1",
    "category": "Debrid",
    "serviceRequired": true,
    "services": [
      "realdebrid",
      "torbox",
      "premiumize",
      "alldebrid",
      "debridlink"
    ]
  }
}
```

---

## Template Inputs

`metadata.inputs` is an array of **InputDefinition** objects. Each one defines an option that the
user fills in before the template is loaded. The values the user provides are then available
throughout the template config via the `inputs.<id>` namespace in dynamic expressions and string
interpolation.

An InputDefinition has the same shape as a preset option (the `OptionDefinition` schema):

| Field              | Type                         | Required                    | Description                                                                      |
| ------------------ | ---------------------------- | --------------------------- | -------------------------------------------------------------------------------- |
| `id`               | `string`                     | **Yes**                     | Unique identifier within this template (used in `inputs.<id>` references).       |
| `name`             | `string`                     | **Yes**                     | Label shown in the UI.                                                           |
| `description`      | `string`                     | **Yes**                     | Explanatory text shown below the label.                                          |
| `type`             | See below                    | **Yes**                     | Input type.                                                                      |
| `required`         | `boolean`                    | No                          | Whether the user must fill in this option before proceeding.                     |
| `default`          | any                          | No                          | Pre-filled default value.                                                        |
| `options`          | `{ value, label }[]`         | For `select`/`multi-select` | List of choices.                                                                 |
| `showInSimpleMode` | `boolean`                    | No                          | Whether to show this input in simple/noob mode. Defaults to `true`.              |
| `advanced`         | `boolean`                    | No                          | If `true`, hidden in simple/noob mode (equivalent to `showInSimpleMode: false`). |
| `constraints`      | `{ min?, max?, forceInUi? }` | No                          | Value constraints (min/max length or numeric value).                             |

### Supported input types

| Type                 | Description                                             |
| -------------------- | ------------------------------------------------------- |
| `string`             | Free-text input                                         |
| `password`           | Masked text input (for API keys, credentials)           |
| `number`             | Numeric input                                           |
| `boolean`            | Toggle/checkbox                                         |
| `select`             | Single-choice dropdown                                  |
| `select-with-custom` | Single-choice dropdown with a free-text override option |
| `multi-select`       | Multi-choice selection                                  |
| `url`                | URL input with basic format validation                  |

### Input example

```json
[
  {
    "id": "formatter",
    "name": "Stream Formatter",
    "description": "Choose the visual style used to display streams.",
    "type": "select",
    "required": true,
    "default": "prism",
    "options": [
      { "value": "prism", "label": "Prism" },
      { "value": "gdrive", "label": "Google Drive" },
      { "value": "torrentio", "label": "Torrentio" }
    ]
  },
  {
    "id": "tmdbKey",
    "name": "TMDB API Key",
    "description": "Your TMDB API key for metadata lookups.",
    "type": "password",
    "required": false,
    "advanced": true
  }
]
```

---

## config Fields

`config` is a **partial** UserData object. Every field is optional — include only what you want to
set. Unrecognised keys are silently ignored.

## Dynamic Expressions

Templates support three kinds of dynamic expressions that are evaluated at load time using the
user's input values and enabled services. These let a single template adapt to different user
preferences.

All expressions are evaluated **before** the config is applied to the user's data.

---

### `__if` — Conditional Array Items

Add `"__if": "<condition>"` to any object inside an array. If the condition evaluates to **false**,
the entire object is removed from the array. If it passes, the `__if` key is stripped and the rest
of the object is kept as-is.

#### Condition syntax

| Form           | Example                               | Meaning                                                |
| -------------- | ------------------------------------- | ------------------------------------------------------ |
| Bare reference | `inputs.enableFeature`                | Truthy if value is not `false`/`null`/`""`/empty array |
| Negation       | `!inputs.enableFeature`               | Logical NOT of the bare reference                      |
| Equality       | `inputs.tier == premium`              | Value equals the string `premium`                      |
| Inequality     | `inputs.tier != basic`                | Value does not equal `basic`                           |
| Includes       | `inputs.services includes realdebrid` | Array value contains the element `realdebrid`          |
| Service check  | `services.realdebrid`                 | True if the user has `realdebrid` enabled              |

The left-hand side of an operator expression must begin with `inputs.` or `services.` followed by
the option/service ID. The right-hand side is treated as a plain string.

#### Example — conditionally include a preset

Input definition:

```json
{
  "id": "includeAnimeTosho",
  "name": "Include AnimeTosho",
  "description": "Add the AnimeTosho addon for anime content.",
  "type": "boolean",
  "default": true
}
```

Config:

```json
{
  "presets": [
    {
      "__if": "inputs.includeAnimeTosho",
      "type": "animetosho",
      "instanceId": "137",
      "enabled": true,
      "options": {
        "name": "AnimeTosho",
        "timeout": 7000,
        "mediaTypes": ["anime"]
      }
    }
  ]
}
```

#### Example — include a preset only if the user has Real-Debrid

```json
{
  "__if": "services.realdebrid",
  "type": "debridio",
  "instanceId": "abc",
  "enabled": true,
  "options": { "name": "Debridio" }
}
```

---

### `__switch` — Object Replacement

Use `__switch` to replace an **entire object** with a different object depending on the value of an
input. This is how you set a different formatter, a different preset option block, etc. based on
what the user chose.

```json
{
  "__switch": "inputs.<id>",
  "cases": {
    "<value1>": { ...replacement object... },
    "<value2>": { ...replacement object... }
  },
  "default": { ...fallback object... }
}
```

- `__switch` must reference `inputs.<id>` or `services.<id>`.
- `cases` maps the stringified option value to a replacement object.
- `default` is used when no case matches. Strongly recommended.
- Replacement objects are recursed into — nested `__if`, `__switch`, and `{{}}` inside `cases` all work.

#### Example — choose formatter based on user input

Input definition:

```json
{
  "id": "formatter",
  "name": "Formatter",
  "description": "Choose your preferred formatter style.",
  "type": "select",
  "required": true,
  "default": "prism",
  "options": [
    { "value": "prism", "label": "Prism" },
    { "value": "torrentio", "label": "Torrentio" },
    { "value": "custom", "label": "Custom" }
  ]
}
```

Config:

```json
{
  "formatter": {
    "__switch": "inputs.formatter",
    "cases": {
      "prism": { "id": "prism" },
      "torrentio": { "id": "torrentio" },
      "custom": {
        "id": "custom",
        "definition": {
          "name": "{{inputs.customFormatterName}}",
          "description": "{{inputs.customFormatterDesc}}"
        }
      }
    },
    "default": { "id": "prism" }
  }
}
```

---

### `{{}}` — String Interpolation

Use `{{inputs.<id>}}` or `{{services.<id>}}` inside any **string value** in the config to substitute
the user's input at load time.

```json
{
  "tmdbApiKey": "{{inputs.tmdbKey}}"
}
```

Multiple tokens can appear in a single string:

```json
{
  "someOption": "prefix_{{inputs.userId}}_{{inputs.region}}"
}
```

If the referenced value is `undefined`, the token is replaced with an empty string.

---

## Template Placeholders

If you want to mark a field as something the user should fill in themselves (without using the
`inputs` dialog), use the special string `"<template_placeholder>"` as the field value:

```json
{
  "tmdbApiKey": "<template_placeholder>",
  "rpdbApiKey": "<template_placeholder>"
}
```

This is a convention used in simple templates. When the template is loaded, these values are set in
the user's config as-is — the frontend will highlight them as fields that still need to be filled.

For a fully automated experience, prefer using `inputs` + `{{inputs.<id>}}` interpolation instead.

---

## Full Example with Inputs

A complete minimal template that asks the user for a formatter preference and an optional TMDB API
key before loading:

```json
{
  "metadata": {
    "id": "builtin.example-with-inputs",
    "name": "Example Template",
    "description": "Demonstrates the inputs system.",
    "author": "you",
    "version": "1.0.0",
    "category": "Example",
    "inputs": [
      {
        "id": "formatter",
        "name": "Formatter",
        "description": "Choose the visual style for streams.",
        "type": "select",
        "required": true,
        "default": "prism",
        "options": [
          { "value": "prism", "label": "Prism" },
          { "value": "torrentio", "label": "Torrentio" },
          { "value": "gdrive", "label": "Google Drive" }
        ]
      },
      {
        "id": "tmdbKey",
        "name": "TMDB API Key",
        "description": "Your TMDB API key (optional, for metadata).",
        "type": "password",
        "required": false,
        "advanced": true
      },
      {
        "id": "includeMediaFusion",
        "name": "Include MediaFusion",
        "description": "Add MediaFusion to the addon list.",
        "type": "boolean",
        "default": false
      }
    ]
  },
  "config": {
    "formatter": {
      "__switch": "inputs.formatter",
      "cases": {
        "prism": { "id": "prism" },
        "torrentio": { "id": "torrentio" },
        "gdrive": { "id": "gdrive" }
      },
      "default": { "id": "prism" }
    },
    "tmdbApiKey": "{{inputs.tmdbKey}}",
    "preferredResolutions": ["2160p", "1080p", "720p", "Unknown"],
    "excludedQualities": ["CAM", "SCR", "TS", "TC"],
    "presets": [
      {
        "type": "torrentio",
        "instanceId": "abc",
        "enabled": true,
        "options": {
          "name": "Torrentio",
          "timeout": 5000,
          "resources": ["stream"],
          "providers": [],
          "useMultipleInstances": false
        }
      },
      {
        "__if": "inputs.includeMediaFusion",
        "type": "mediafusion",
        "instanceId": "def",
        "enabled": true,
        "options": {
          "name": "MediaFusion",
          "timeout": 7000,
          "resources": ["stream", "catalog", "meta"],
          "useCachedResultsOnly": true,
          "mediaTypes": []
        }
      }
    ]
  }
}
```

---

## Validation Rules

When a template is imported or validated, the following checks are performed.

### Errors (block loading)

- `metadata.name`, `metadata.description`, `metadata.author`, `metadata.category` must be non-empty strings.
- `metadata.version` must be a valid semver string (e.g. `1.0.0`).
- `metadata.source` must be `"builtin"`, `"custom"`, or `"external"`.
- `__if` condition must be a non-empty string.
- `__if` namespace must be `inputs` or `services`.
- `__switch` reference must be a non-empty string starting with `inputs.` or `services.`.
- For `inputs.*` references in `__if`/`__switch`: the referenced ID must exist in `metadata.inputs`.

### Warnings (allowed but flagged)

- `{{inputs.<id>}}` tokens referencing an undeclared input ID.
- `__if` using `inputs.<id>` where `<id>` is not declared in `metadata.inputs`.
- `__switch` with no `cases` defined.
- `__switch` referencing an input ID not declared in `metadata.inputs`.

### Config validation

The `config` object is validated against the partial UserData schema. Fields with incorrect types
are rejected. Fields that are absent are simply not applied.


---

## Template Location and Import

Instance hosters place template files in the `templates` folder inside the data directory (`./data/templates` by default; `/app/data/templates` in Docker). Templates here appear above built-in templates in the browser.

Users can also import templates from:

- A URL pointing to a single template object or an array of template objects.
- A local `.json` file on their device.

## Exporting Templates

On the configuration export page, users can export their current configuration as a template file for sharing or backup.


## Template Location and Import

Instance hosters should upload their own templates to the `template` folder in the data directory. The data directory is `./data` by default but will change if you have your `DATABASE_URI` set to a different folder and are using SQLite. 

In the docker container, this will be at `/app/data/templates`. Templates provided here will show above the "built-in" templates. 

Users can then choose from these templates within the AIOStreams interface.  Additionally, users can import templates from:

*   A URL pointing to a template file or an array of template objects. 
*   A local template file on their device.

## Exporting Templates

On the configuration export page, users have the option to export their current configuration as a template file. This allows them to easily share their settings with others or back them up for future use.