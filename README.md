# stilliest

A calm to-do list for the web. One static page, no build step, no backend.

- Landing page at `/`, the app at `/#app`
- Sidebar with All tasks, Today, Upcoming and your projects
- Tasks with priority, due date and project; edit, move, delete with undo
- Keyboard shortcuts: `N` new task, `/` search, `J`/`K` move, `X` complete, `E` edit, `1`/`2`/`3` All/Open/Done, `?` all shortcuts
- White and soft dark gray theme by default (no gradients), dark theme in Settings
- Phone layout under 640px wide: bottom tab bar (Tasks, Today, Upcoming, Me) and a big add button; projects in the menu
- Tasks are saved in the browser's localStorage on this device

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site: landing page and app (HTML, CSS and JS in one file) |
| `og.png` | Link preview image (1200 x 630) |
| `vercel.json` | Clean URLs and a few safe default headers |
| `robots.txt` | Lets search engines index the site |

## Run it locally

Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

## Deploy on Vercel

1. Push this folder to a new GitHub repository.
2. Name the repository and the Vercel project `stilliest`.
3. On vercel.com choose **Add New > Project**, import the repository.
4. Framework preset: **Other**. Leave the build command and output directory empty.
5. Deploy. The site is live at `https://stilliest.vercel.app`.

After you have the final address, set the full URL in the `og:image` meta tag in `index.html` (some sites need an absolute URL for link previews).

## Routes

Views use plain hash names so links can be shared:
`#app`, `#app-today`, `#app-upcoming`, `#app-prefs`, `#app-p-<projectId>`.
