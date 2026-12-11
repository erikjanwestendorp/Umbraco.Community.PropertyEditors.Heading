# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Umbraco backoffice property editor (`Umbraco.Community.PropertyEditors.Heading`) that stores a heading text plus a chosen size (H1–H6). Targets Umbraco 19 / .NET 11. Package major version tracks the Umbraco major version.

## Commands

Backoffice client (run in `src/Umbraco.Community.PropertyEditors.Heading.Client/TextboxHeading`):

```bash
npm install
npm run build   # tsc + vite build; writes the bundle into ../../Umbraco.Community.PropertyEditors.Heading.Assets/wwwroot
```

.NET:

```bash
dotnet build Umbraco.Community.PropertyEditors.Heading.sln
dotnet run --project examples/Umbraco.Community.PropertyEditors.Heading.Site.16.x   # example site with uSync content
```

There are no tests or linters configured.

## Architecture

Three projects work together:

- **`src/Umbraco.Community.PropertyEditors.Heading.Client/TextboxHeading`** — Vite + Lit + TypeScript source for the backoffice UI. Entry is `src/bundle.manifests.ts`, which exports the extension manifests:
  - `propertyEditorSchema` `Umbraco.Community.Heading` with an `allowedHeadings` setting (edited via the `HeadingSize` property editor UI).
  - `propertyEditorUi` `Umb.Community.PropertyEditorUi.Heading` — the editor; value shape is `{ text, size }`, size options are filtered by `allowedHeadings`.
  - `ufmComponent` `umbHeadingValue` — renders heading values in UFM labels (e.g. block labels).
  - `@umbraco/*` imports are externals; the bundle is served from `/App_Plugins/Heading/`.
- **`src/Umbraco.Community.PropertyEditors.Heading.Assets`** — Razor class library that ships the **committed build output** in `wwwroot` (`StaticWebAssetBasePath` = `App_Plugins/Heading`) plus `umbraco-package.json` (copied from the client's `public/`). After changing client code, run `npm run build` and commit the regenerated `wwwroot` files (vite empties the folder, so hashed chunk names change).
- **`src/Umbraco.Community.PropertyEditors.Heading`** — server side, references the Assets project:
  - `HeadingPropertyEditor` registers the `DataEditor` with alias `Constants.PropertyEditors.Aliases.Heading` (`Umbraco.Community.Heading`, must match the client schema alias), JSON value type.
  - `HeadingValueConverter` deserializes the stored JSON into `Models.HtmlHeading` (`Text`, `Size` as `HeadingSize` enum via string enum converter).
  - `HeadingTagHelper` renders `<umb-community-heading heading="@Model.X" class/id/aria-label="..." />` as the matching `<h1>`–`<h6>` element.

The example site (`examples/...Site.16.x`, despite the name it runs Umbraco 19) references the main project, uses uSync (`uSync/v19`) for its data types/content and ModelsBuilder-generated models in `ContentTypes/`.

## Releases and version bumps

- Pushing a git tag triggers `.github/workflows/nuget-publish.yml`, which builds and packs both `Heading` and `Heading.Assets` and pushes them to NuGet.
- When upgrading Umbraco versions, update in sync: `<TargetFramework>` in all three csproj files and `dotnet-version` in the publish workflow (when the Umbraco major moves to a new .NET), `<Version>` in both package csproj files, the `Umbraco.Cms.Core` range, `version` in `package.json` and `public/umbraco-package.json` (and the built copy in Assets `wwwroot`), `@umbraco-cms/backoffice`, the example site's `Umbraco.Cms`/`uSync` versions, and the uSync folder name.
