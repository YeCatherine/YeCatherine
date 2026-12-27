![Kate Yemelyanenka — Senior Software Engineer, Frontend Architecture and Product Engineering](./assets/profile.png)

## Portfolio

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

[LinkedIn](https://www.linkedin.com/in/kate-yemelyanenka/) &nbsp;·&nbsp; [All repositories](https://github.com/YeCatherine?tab=repositories)
