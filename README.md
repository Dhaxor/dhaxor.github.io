# dhaxor.github.io (root site)

Only needed for iOS universal links: Apple fetches
`https://dhaxor.github.io/.well-known/apple-app-site-association`, which must
live at the domain root (a `<user>.github.io` repository), not in the
`ludo-royale` project site. With it published, invite links
(`https://dhaxor.github.io/ludo-royale/join/?c=CODE`) open the app directly;
without it they open the join page, which hands off via `ludoroyale://`.

Publish: create the public repo `Dhaxor/dhaxor.github.io`, copy this folder's
`.well-known/` plus an empty `.nojekyll` (GitHub Pages hides dot-folders
otherwise) and enable Pages from `main`.
