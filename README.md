# Top Team Wiki Finder

A JavaFX desktop app that chains two REST APIs: pick one of Europe's top five football leagues and a season, and it finds the team that finished first, then opens that club's Wikipedia page in an embedded browser.

Built for CSCI 1302 (Software Development) at the University of Georgia, Spring 2024.

## How it works

1. **Football standings API**: the app builds a request from the selected league code (`eng.1`, `esp.1`, `ger.1`, `ita.1`, `fra.1`) and season year, then parses the JSON response with Gson to get the first-place team.
2. **Wikipedia REST search API**: it searches Wikipedia for that team name, takes the top result's page key, and builds the article URL.
3. **JavaFX WebView** loads the article inside the app.

Requests use Java's built-in `java.net.http.HttpClient`. User input is URL-encoded, and failures at each step (no standings for that season, no Wikipedia match, a non-200 response) show a message in the UI instead of crashing.

## Tech

Java 17 · JavaFX 17 (controls, WebView) · Gson · Maven

## Run

Requires JDK 17+ and Maven.

```sh
./run.sh ApiDriver
```

The core logic is in [`src/main/java/cs1302/api/ApiApp.java`](src/main/java/cs1302/api/ApiApp.java). `OpenLibrarySearchApi.java` and `PropertiesExample.java` are examples provided by the course.

## Notes

- The standings data comes from a free community API ([azharimm/football-standings-api](https://github.com/azharimm/football-standings-api)). If it goes offline, the first step of the chain will fail and the app will report that no team was found.
- API attributions are in [`meta/ATTRIBUTION.md`](meta/ATTRIBUTION.md). The original assignment spec is in [`docs/ASSIGNMENT.md`](docs/ASSIGNMENT.md).
