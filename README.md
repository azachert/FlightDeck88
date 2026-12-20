# FlightDeck88

[English](guide/README.md) · [Polski](guide/pl/README.md) · [简体中文](guide/zh-Hans/README.md)

<img src="guide/flightdeck88-logo.png" alt="FlightDeck88 logo" width="72">

FlightDeck88 combines PC performance and nearby aircraft in one Windows dashboard. See CPU and GPU load and temperatures, memory usage, and each aircraft’s route, altitude, speed, and distance. Customize the panel with your own background and colors.

![FlightDeck88 for Windows showing PC performance and three nearby aircraft](guide/screenshots/dashboard-overview.png)

*The FlightDeck88 dashboard with sample PC readings and aircraft data.*

Use the dashboard on your desktop or send it to a **TURZX 8.8-inch Rev C USB display**.

[Download for Windows](https://github.com/azachert/FlightDeck88/releases/latest) · [Get started](guide/en/get-started.md) · [User guide](guide/README.md) · [Release notes](release-notes/)

FlightDeck88 is free for personal use. Business use requires prior approval. [FlightDeck88 Software License](LICENSE.md) · [Third-party license notices](licenses.txt)

<details>
<summary>Repository maintenance</summary>

- Prepare documentation for an upcoming version on `release/<version>`, matching the branch in `FlightDeck88.Sources`.
- Correct the currently published guide on `update/<version>`, using the published application version. Guide corrections can be merged without a new installer or GitHub release.
- Merge versioned changes to the default branch by pull request in each affected repository. The shared `maintain-user-guide` skill is in `FlightDeck88.Sources/.agents/skills/`.
- Keep each complete translation in `guide/<app-locale>/` with its own `README.md` and topic pages. Add published translations to the language links at the top of the guide landing pages.
- Keep the default English landing page in `guide/README.md` in sync with `guide/en/README.md`.
- Store the shared English screenshots in `guide/screenshots/` and link to them from every translation.
- Keep release notes in `release-notes/` and store final, versioned Windows installers in `releases/`.
- Keep this folder curated. Do not store source code, build output, caches, logs, temporary files, or working artwork here.
- Include the required license notices when preparing each release.

</details>
