# Demo websites

Finished sample websites, each in its own folder. The companies, phone numbers, prices and reviews are made up.

| Folder | Address |
| --- | --- |
| `tree-service-demo` | https://avshek-raj.github.io/tree-service-demo/ |

These are finished files, so don't edit them here. To change a demo:

1. Make the change in the website template, with `siteUrl` set to the demo's address.
2. Run `npm run build` in the template.
3. Delete the old files in the demo's folder, then copy in everything from the template's `out` folder, plus its `PHOTO-SOURCES.md`.

To add another demo, do the same with a new folder. For example, a folder called `roofing-demo` gets the address `https://avshek-raj.github.io/roofing-demo`.

Keep the empty `.nojekyll` file. Without it, GitHub leaves out some of the website's files.

Each demo's photos are listed in its own `PHOTO-SOURCES.md`.
