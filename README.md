# RoboFriends

A React app for searching a directory of robot profiles.

## Setup

Install the dependencies from the lockfile:

```sh
npm ci
```

Start the development server at [http://localhost:3000](http://localhost:3000):

```sh
npm run dev
```

You can also use `npm start`.

## Production build

```sh
npm run build
```

The optimized site is written to the `build` directory.

## Deploy to GitHub Pages

In the repository's **Settings → Pages**, set the build and deployment source
to **GitHub Actions**. Pushing to `main` then builds the app and deploys the
contents of `build`; you can also start a deployment from the Actions tab.
