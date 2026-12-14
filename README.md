<div align="center">

  <h1><img src="assets/logo.png" alt="" height="40" valign="middle"> play-next</h1>

  <p>
    <a href="https://www.php.net/"><img src="https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white" alt="PHP" /></a>
    <a href="https://laravel.com/"><img src="https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white" alt="Laravel" /></a>
    <a href="https://sqlite.org/"><img src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white" alt="SQLite" /></a>
    <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" /></a>
    <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow" alt="MIT License" /></a>
  </p>

  <p><strong>Tells you which game from your backlog to play now, given the platforms at hand, your free time and your mood, so you finish what you own before buying more.</strong></p>

</div>

## About

A game backlog grows in several ways at once: games started and never finished, purchases from years ago, games you can only play while a subscription lasts, and physical copies that lose resale value every day. With an hour free, choosing among them is slow, and buying something new is the easy way out.

play-next keeps your library and, when you have a moment, proposes what to play from it. You say which platforms you can use right now, how much time you have and what you feel like, and it answers with a game you already own. It is not a collection tracker or a wishlist: it handles no editions, no prices and no unreleased games.

It is meant for players whose games are spread across consoles, handhelds, PC and subscriptions, where "what can I play right now" already rules out most of the library.

Besides platforms, time and mood, it weighs:

- **How close a game is to the end:** few hours left to the credits, or to 100 % if you want to complete it.
- **Your priority,** from 1 to 3, for what you feel like playing or want to push yourself to play.
- **Subscriptions about to end,** so you play their games while you still can.
- **Physical copies you plan to sell,** while they still have resale value.
- **Old purchases** over recent ones.
- **Novelty** (recent releases or purchases), which you can switch on to keep up with the conversation or to break a stalemate.

## How it works

- **Availability is given at request time, not stored.** The TV may be taken, you may be away from home with only a handheld, or have nothing but a laptop during a work break. Each platform records whether it needs a TV or is portable, so one answer rules out whole groups.
- **Time and mood are attributes of the game.** Each game has a session length category, the minimum time a session is worth (from "flash" to "very long"), and a play style from calm to intense, so a short slot in bed does not get an intense shooter.
- **A game is not a copy.** The game holds what is the same for everyone: title, metadata and estimated hours from HowLongToBeat. The copy holds your relation to it: platform, access (physical, digital or subscription), status and progress. Collections such as the Castlevania Advance Collection are games that contain games, so a suggestion can name the collection to open and the game to play in it.
- **The backlog is a definition, not a list to maintain.** It is your pending and playing copies plus the finished ones you want to complete; archived, sold and "not recommendable" copies are never proposed. Removing a copy archives it, so nothing in the library is lost.
- **Business rules live in plain PHP classes** under `app/<Module>/`, with no HTTP imports, which a grep checks after every task. Controllers and Blade views only translate input and output.

## Stack

- **Laravel 13 with Blade, rendered on the server:** the screens are forms and lists, which need no client-side state. Only the official skeleton's dependencies are used; any other needs a written reason why Laravel or PHP fall short.
- **PHP 8.6 everywhere:** the same version runs in development, in the tests and in the Docker image, so what passes the tests is what runs.
- **SQLite:** a handful of users on one small machine, with a single file to back up and no database server to run.
- **Tailwind CSS and Vite,** as the Laravel skeleton ships them, for utility classes in the Blade views and the asset build.
- **PHPUnit and Pint:** every acceptance criterion has a test, and a task only closes with the suite green and the code formatted.
- **FrankenPHP in a single Docker container:** one process serves the app.

## How it was built

Design, architecture, feature decisions, code review and testing are not delegated. AI coding agents write most of the implementation, working from the specs (one per vertical slice: spec → plan → tasks), the [product](docs/product.md) and [constitution](docs/constitution.md) docs, and the rules in [AGENTS.md](AGENTS.md), all written in Spanish.

---

<div align="center">
  <p>Built with ❤️ by <a href="https://github.com/alarcia">alarcia</a></p>
</div>
