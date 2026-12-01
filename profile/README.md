<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/trama-framework/.github/main/profile/lockup-on-dark.svg">
    <img src="https://raw.githubusercontent.com/trama-framework/.github/main/profile/lockup-on-light.svg" alt="Trama" width="300">
  </picture>
</p>

<p align="center"><strong>Business logic first framework.</strong><br>Admin panels built on your API, never around it.</p>

---

Trama is a business logic first framework for building admin panels in PHP. Your rules live in your API. Trama builds the panel on top of them: every read and every write goes through that API, and a panel never touches a database.

It starts from [Filament](https://filamentphp.com), for projects that are corporate, long-lived and worked on by several teams.

## Why

An admin panel with direct access to the data is a second door into the system. Whatever the application enforces (validation, permissions, side effects, audit) the panel can skip, simply by saving a record. On a project that lives for years and passes through several teams, that door is where the business rules erode.

Trama removes the door. The panel is a client of the API like any other. The rules stay in one place, and the API is the one that says no.

## The name

*Trama* is Portuguese for the weft: the thread that crosses the loom, over and under the fixed threads, and turns them into fabric. The framework is that thread between a panel and the APIs behind it.

## Where things stand

Trama is being built. The website tells what it is and how it compares with Filament, point by point, with what each choice costs.

| | |
|---|---|
| Website | [trama-framework.github.io](https://trama-framework.github.io/) |
| Documentation | [trama-framework.github.io/docs](https://trama-framework.github.io/docs/) |
| Code | [trama-framework/framework](https://github.com/trama-framework/framework) |
| Why Trama | [The comparison with Filament](https://trama-framework.github.io/why-trama/) |
| Em português | [trama-framework.github.io/pt-br](https://trama-framework.github.io/pt-br/) |
