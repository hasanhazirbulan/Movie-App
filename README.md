# Movie-App

## Project retrospective

**Problem.** Movie browsing needs separation of remote retrieval and display.

**Engineering decision & trade-off.** Organize iOS code into models, views, view models and download services.

**What changed / evidence.** Source tree contains data and image downloader clients; live retrieval not verified. See [project source](MovieApp/MovieApp).

**What I would do differently today.** Add API caching and failure handling, with fixture-driven view-model tests.

