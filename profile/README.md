# mabu-works

[English](README.md) | [日本語](README.ja.md)

An organization for **web services** developed personally by Mabu.
All services are published on Vercel and run in the browser alone (no sign-up, free).

- 🌐 Personal site (all services): [mabu.vercel.app](https://mabu.vercel.app)
- 💬 Mabu Saba official site: [mabusaba.vercel.app](https://mabusaba.vercel.app)
- 👤 Developer: [@i-mabu](https://github.com/i-mabu)
- 🤖 Bot organization: [@mabu-bots](https://github.com/mabu-bots)

## Services

### Disaster prevention & daily life

| Service                                 | Description                                                       |
| --------------------------------------- | ----------------------------------------------------------------- |
| [bosai](https://bosai.vercel.app)       | Disaster information site for earthquakes, tsunami, and weather (linked with ATLAS) |
| [densha](https://densha.vercel.app)     | Train and Shinkansen service status site (8 regions nationwide plus Shinkansen) |
| [sabasute](https://sabasute.vercel.app) | Page publishing the operating status of the Mabu Saba bots        |

### Image makers & editing

| Service                                 | Description                                                       |
| --------------------------------------- | ----------------------------------------------------------------- |
| [miaq](https://miaq.vercel.app)         | Make It a Quote web maker (quote image generator)                 |
| [nisetsui](https://nisetsui.vercel.app) | Fake Tweet web maker (X-style post card images)                   |
| [mozaya](https://mozaya.vercel.app)     | Tool for applying mosaic/blur to images                           |
| [dokukaki](https://dokukaki.vercel.app) | Tool for writing on PDFs and images with pen and text             |
| [iropare](https://iropare.vercel.app)   | Color palette for extracting colors from images and building schemes |

### Tools & learning

| Service                                   | Description                                                     |
| ----------------------------------------- | --------------------------------------------------------------- |
| [wadaiya](https://wadaiya.vercel.app)     | Topic gacha (109 conversation topics)                           |
| [taipingu](https://taipingu.vercel.app)   | Japanese typing game (romaji input)                             |
| [nazoya](https://nazoya.vercel.app)       | Puzzle/cipher maker (encryption tool and question card creation) |
| [shuchuya](https://shuchuya.vercel.app)   | Focus timer (Pomodoro timer and focus time records)             |
| [kakupro](https://kakupro.vercel.app)     | Fictional profile generator (card image export)                 |
| [qruya](https://qruya.vercel.app)         | Tool to create and save QR codes from URLs and text             |
| [pasuya](https://pasuya.vercel.app)       | Tool that generates hard-to-guess passwords entirely on-device  |
| [sekiya](https://sekiya.vercel.app)       | Seating tool that randomly assigns names to a seating chart     |
| [wakeya](https://wakeya.vercel.app)       | Tool that automatically splits a participant list into groups   |
| [kujiya](https://kujiya.vercel.app)       | Tool to draw multiple winners from a participant list           |
| [rimoya](https://rimoya.vercel.app)       | Screen sharing / remote control "Rimoya"                        |

### Play & breaks

| Service                                   | Description                                                     |
| ----------------------------------------- | --------------------------------------------------------------- |
| [amidaya](https://amidaya.vercel.app)     | Amidakuji (ghost leg) maker (share as result image)             |
| [ruletto](https://ruletto.vercel.app)     | General-purpose roulette maker (shareable settings URL)         |
| [otoya](https://otoya.vercel.app)         | Ambient sound mixer (rain, waves, wind, campfire, train, night insects) |
| [shindanya](https://shindanya.vercel.app) | Diagnosis maker (diagnose by name, share result card image)     |
| [mikuji](https://mikuji.vercel.app)       | Omikuji fortune (daily fortune and visit streak records)         |
| [chibigame](https://chibigame.vercel.app) | Mini-game collection (reflexes, spot-the-different-color, number memory) |

## Technical notes

- Mainly static sites combined with serverless functions (Vercel Functions)
- All services support PWA (add to home screen to use)
- Repositories are public in principle
- The source for the 25 web services is in the [web](https://github.com/mabu-works/web) monorepo under `apps/<name>`
- The personal site is the separate [mabu](https://github.com/mabu-works/mabu) repository, and the Mabu Saba official site is [mabusaba](https://github.com/mabu-works/mabusaba)
