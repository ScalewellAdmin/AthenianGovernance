# Athens Governance Platform

The official site for the Athens Roblox group. It brings governance, citizenship, academia, records and engagement together in one place. This build is a clickable, low fidelity wireframe that maps out every section before the high fidelity pass.

## What's inside

- **Governance**: bill and proposal pipeline, law codex, voting records, terms and offices
- **Civic**: citizenship pathway, applications, census, member profiles
- **Academia**: the five stage Youth Program (lessons, quizzes and combat trials) with batch tracking and an instructor overview
- **Records**: court dockets and the official gazette
- **Engagement**: activity points, medals and the leaderboard
- **Administration**: roles and access, visible to the Archon only

Use the device switch in the top bar to preview desktop and mobile. Flip on "Archon view" to reveal the Administration section.

## Files

- `index.html` - the page that gets served (a copy of the wireframe)
- `Athens Wireframes.dc.html` - the working source file
- `support.js` - runtime the page needs, keep it next to `index.html`
- `.nojekyll` - tells GitHub Pages to serve every file as is

## View it locally

Open a terminal in this folder, start a small static server, then open the address it prints:

    python3 -m http.server 8080

Then visit http://localhost:8080 in your browser. You need an internet connection for the fonts to load.

## Deploy with GitHub Pages

1. Create a new repository on GitHub and push these files to the `main` branch.
2. In the repository, open **Settings** then **Pages**.
3. Under "Build and deployment", set **Source** to "Deploy from a branch".
4. Choose the `main` branch and the `/ (root)` folder, then **Save**.
5. Give it a minute, then refresh. GitHub shows the live link, usually `https://<your-username>.github.io/<repo-name>/`.

Whenever you change the design, copy the latest `Athens Wireframes.dc.html` over `index.html` and push again.
