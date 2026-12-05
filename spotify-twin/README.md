# Spotify Twin

**Find the friend who had the same soundtrack.**

Spotify Twin is a small, Wrapped-inspired music compatibility app. Add the top artists, tracks and genres shown in your Spotify Wrapped, exchange profile codes with friends, and see whose listening year most closely matches yours.

> An unofficial fan-made project. Spotify Twin is not affiliated with, endorsed by, or sponsored by Spotify.

## Features

- Create a personal Wrapped-style listening profile.
- Add your top artist, top track, favourite artists, tracks and genres.
- Generate a private share code to exchange your profile with friends.
- Import a friend's profile code or downloaded JSON profile.
- Compare shared artists, tracks and genres.
- See a compatibility score and a ranked friends list.
- Save your own profile and friends locally in your browser.

## Getting started

### Run it locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Enter the stats shown in your Spotify Wrapped and select **Save my Wrapped**.
4. Open **Share my data** and generate a share code.
5. Send the code to a friend. They can create their own profile and send you theirs.
6. Paste their code under **Friends** to compare your listening years.

No build tools, package manager, or server are required for the current version.

### Publish with GitHub Pages

1. Create a GitHub repository named `spotify-twin` (or choose another name).
2. Upload `index.html` and this `README.md` to the repository's root.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/ (root)` folder, then save.
6. GitHub Pages will publish the site and show its URL in the Pages settings.

## How the matching works

The app compares the profile lists you enter:

- **Artists:** 45% of the weighted score
- **Tracks:** 35%
- **Genres:** 15%
- **Matching number-one artist:** 4%
- **Matching number-one track:** 1%

List overlap is calculated using a Jaccard similarity score: shared items divided by the total unique items across both profiles. Empty categories are left out of the weighted calculation. The final score is a playful similarity estimate, not a scientific measure of musical compatibility.

## Data and privacy

- This version does **not** sign in to Spotify, connect to a Spotify account, or retrieve listening history automatically.
- Spotify Wrapped is shown as visual cards rather than a standard profile export, so users manually enter the stats they want to compare.
- Profiles and friend lists are stored in the browser's local storage on that device.
- Share codes and exported JSON files contain the profile details the user entered. Only exchange them with people you trust.
- There is no central account system, public directory, or shared database in this version. Friends compare by exchanging codes directly.

Clearing browser site data may erase locally saved profiles and friends. Export a JSON copy if you want a backup.

## Project files

```text
spotify-twin/
├── index.html
└── README.md
```

## Roadmap ideas

- Optional import of Spotify Wrapped screenshots with user confirmation of extracted text.
- A more detailed Wrapped-style reveal with animated result cards.
- More comparison dimensions and adjustable scoring.
- Optional hosted friend sharing, if a secure backend is added.
- Accessibility and mobile layout refinements.

## License

No licence has been added yet. If you want others to reuse, modify, or redistribute the project, choose and add an open-source licence (for example, MIT) before publishing.
