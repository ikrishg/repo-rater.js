<div align="center">
<img height="150" width="150" src="https://github.com/EddieHubCommunity/RepoRater/raw/ee5f3e61ec1bd7676f02af93d4f3d0e3e3122c57/public/reporater-logo.png" alt="RepoRater logo" />
<h1>repo-rater.js</h1>
<p>A typed JavaScript/TypeScript client for the RepoRater API.</p>
</div>

> **Status: archived, does not work.** [RepoRater](https://github.com/EddieHubCommunity/RepoRater) by EddieHub was shut down and its upstream repository is archived. This client called `https://repo-rater.eddiehub.io/api`, and that host did not resolve when last checked (December 2026). Every request now fails. The code is kept for reference only. Nothing here is maintained.

## What it was

A thin wrapper around `fetch` with types for each RepoRater endpoint: `popular`, `leaderboard`, `repos`, `stats` and `activity`. It was written for the [RepoRater Discord bot](https://github.com/ikrishg/bot-repo-rater) and is also on npm as [`repo-rater.js`](https://www.npmjs.com/package/repo-rater.js) (last version 1.2.1).

```js
const { default: repoRater } = require("repo-rater.js");

async function main() {
  const popular = await repoRater("GET /popular", undefined, undefined);
  const repos = await repoRater("GET /repos", { keyword: "bot", sort: "stars" }, undefined);
}

main();
```

That is CommonJS. `import repoRater from "repo-rater.js"` works in TypeScript and bundlers, but in a native Node ES module it gives you the whole exports object, so call `repoRater.default(...)` there.

The fourth argument takes `fetch` options plus an optional `apiUrl`, in case you want to point the client at a self-hosted RepoRater instance.

## What it depended on that is gone

- The hosted RepoRater API (`repo-rater.eddiehub.io`). There is no replacement, so there is nothing to point the client at unless you run [RepoRater](https://github.com/EddieHubCommunity/RepoRater) yourself.
- The npm registry now shows a deprecation notice on the package ("Package no longer supported"). It was already there when I checked.

## Development

```sh
yarn          # install
yarn build    # compile to dist/ and types/
yarn lint     # type-check only; there are no tests
```

## Related

- [bot-repo-rater](https://github.com/ikrishg/bot-repo-rater) uses this package.
- [action-repo-rater](https://github.com/ikrishg/action-repo-rater) is a GitHub Action from the same project (it does not use this package).

## License

GPL-3.0-only. See [LICENSE](LICENSE).
