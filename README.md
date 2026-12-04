# FlickPix — Movies App

A React Native movie-browsing app (package name: **FlickPix**), built with **Expo and React Navigation**, with video playback support.

> Features are inferred from the code structure (`src/components`, `src/features`, `src/tools`) and the dependencies in `package.json` (React Navigation bottom-tabs + native-stack, Axios, AsyncStorage, Expo AV / video player packages, linear gradients).

## Tech stack

- React Native 0.71 / React 18, Expo SDK 48
- React Navigation (bottom tabs + native stack)
- Axios for API calls, AsyncStorage for local persistence
- EAS configuration included (`eas.json`)

## Related project

Back-end API: [movies_backend](https://github.com/oussama-alaoui/movies_backend)

## Getting started

```bash
npm install
npx expo start        # then: npm run android / npm run ios / npm run web
```

## Project structure

```
App.js          # entry point
src/
  components/   # UI components
  features/     # feature modules
  tools/        # helpers/utilities
assets/
```

> ⚠️ Note: this repository is ~112 MB because build artefacts were committed before a `.gitignore` existed. This PR adds the `.gitignore`; shrinking the repo requires purging the artefacts from git history locally (e.g. `git filter-repo`), which the GitHub API cannot do.

## License

MIT — see [LICENSE](LICENSE).
