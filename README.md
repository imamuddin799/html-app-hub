# html-app-hub

A single-file dashboard for GitHub Pages that automatically finds, organizes, renames and launches the HTML apps in this repository. No frameworks, backend or build tools.

**Live dashboard:** https://imamuddin799.github.io/html-app-hub/ (works after `index.html` is uploaded and Pages is enabled)

## Features

- Finds every `.html` and `.htm` file in the repository, including nested folders
- Collapsible folder tree with search by file name or label
- Custom navigation labels that never rename the actual files
- Opens apps inside the dashboard or in a new browser tab
- Refresh button to pick up added, deleted and renamed files
- Restores the last opened app
- Light and dark themes, desktop and mobile layouts

## Setup

1. Upload `index.html` (the dashboard) to the root of this repository.
2. Add your HTML apps, in any folders you like.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and click **Save**.
4. Wait a few minutes, then open https://imamuddin799.github.io/html-app-hub/

No configuration is needed for this address.

## Adding apps

```
html-app-hub/
├── index.html
├── README.md
├── LICENSE
├── Projects/
│   └── project1.html
└── Tools/
    └── calculator.html
```

The folders above are only an example. Commit a new file, wait for Pages to deploy it, then press **Refresh**.

## Renaming a label

Right-click a file, or use its **⋯** button, and choose **Rename label…**. Leave the box empty to go back to the file name.

## Settings

Only needed for a custom domain or a different publishing setup. Edit the `SETTINGS` block in `index.html`.

| Setting | Purpose |
| --- | --- |
| `owner`, `repo` | GitHub username and repository name |
| `branch` | Publishing branch, if not the default |
| `basePath` | Publishing folder, such as `docs` |
| `pagesBaseUrl` | Site address, for a custom domain |
| `exclude` | Files or folders to hide, such as `['404.html', 'drafts/']` |

## Data stored in your browser

The dashboard saves labels, preferences, the last opened app and the last file list in localStorage. All its keys start with
`GH_STATIC_HTML_DASHBOARD_V1_7F3A9C2E_`. It does not modify your apps or their stored data.

## Limitations

- Labels are saved in one browser only and are lost if site data is cleared.
- All pages on `imamuddin799.github.io` share localStorage. An app that calls `localStorage.clear()` also clears dashboard settings.
- GitHub allows 60 API requests per hour without sign-in. The last saved file list is shown if the limit is reached.
- The repository must be public.
- A new file may show 404 until Pages finishes deploying.
- A renamed file loses its custom label.
- Files and folders starting with `_` are not published unless the repository has a `.nojekyll` file.
- An app that redirects the top window will leave the dashboard. Sites that block framing must be opened in a new tab.

## Testing

Tested in headless Chromium against a simulated GitHub Pages site and API. Not yet verified on the live site, in Firefox or Safari, or on physical phones.

## License

[MIT](LICENSE)