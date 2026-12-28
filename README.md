### [Pokédex](https://github.com/YeCatherine/pokedex) · AI search for web, mobile and desktop

What if you remember what a Pokémon looks like but forget its name? I built a Pokédex that lets you search by description, compare matches and save a collection offline.

[![Pokédex demo showing search by description, Pokémon stats, starter comparison and a saved collection](https://raw.githubusercontent.com/YeCatherine/pokedex/main/docs/demo/pokedex-tour.gif)](https://github.com/YeCatherine/pokedex)

[Explore the code](https://github.com/YeCatherine/pokedex) · [Architecture decisions](https://github.com/YeCatherine/pokedex/blob/main/docs/architecture/decisions.md) · [Testing](https://github.com/YeCatherine/pokedex/blob/main/docs/testing.md)

<details>
<summary><strong>How the search works across platforms</strong></summary>

The web app, Expo mobile app and Tauri desktop app share the same core logic. The browser can run a small model locally to match descriptions by meaning, even offline.

In the full local setup, **Ask** combines keyword and vector search. A local language model streams an answer with links to the matches. If the answer fails a check against those results, the app shows facts from the catalog instead.

</details>

---

### [BookVerse](https://github.com/YeCatherine/bookverse) · Reading on web and phone, online or offline

Start a book on the web and carry on from the same place on your phone. Highlights and notes follow you, and downloaded books open without a connection.

[![BookVerse demo showing the home page, a 3D bookcase, a book sliding off the shelf and its first chapter](https://raw.githubusercontent.com/YeCatherine/bookverse/master/docs/demo/bookverse-tour.gif)](https://github.com/YeCatherine/bookverse)

[Explore the code](https://github.com/YeCatherine/bookverse) · [Architecture decisions](https://github.com/YeCatherine/bookverse/blob/master/docs/decisions.md) · [Test results](https://github.com/YeCatherine/bookverse/blob/master/docs/results.md)

<details>
<summary><strong>How reading stays in sync</strong></summary>

The Next.js web app and the Expo phone app share one NestJS API with a MySQL database. The phone queues changes made offline and sends them when the connection returns. If a note was changed on another device, the reader sees the conflict instead of losing text.

The 3D bookcase is drawn with three.js. Without a graphics card, the page shows the covers instead.

</details>

---

[LinkedIn](https://www.linkedin.com/in/kate-yemelyanenka/) &nbsp;·&nbsp; [All repositories](https://github.com/YeCatherine?tab=repositories)
