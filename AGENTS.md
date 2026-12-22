# Trip Split

HarmonyOS smart watch app that splits shared trip expenses. You create a trip with a name, a currency (USD, EUR, GBP, JPY, CNY, INR, TRY) and members, log expenses (payer, amount, description, who shares it), then finish the trip to get each person's paid vs. spent totals and a minimal "who owes whom" list. Finished trips stay browsable on a second swipe page. Data is stored locally in a relational database. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `routerMap` (`router_map.json`), state management V2 (`@Local`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`relationalStore`), ArkUI (`ArcSwiper`, `ArcButton`), Ability Kit, Basic Services Kit, Performance Analysis Kit, Core File Kit (backup ability only) |
| Permissions | None |
| Storage | RDB file `trip_split.db`, security level S1, schema version 1 |
| Tested on | Huawei Watch 5, DevEco Studio emulator |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `myabilitystage/MyAbilityStage.ets` | Module `srcEntry`; builds `MainRegistry` on create, destroys it on destroy |
| `di/MainRegistry.ets`, `registry/` | Small decorator-based service registry (`@Register`, `Injectable`); provides the single `AppDatabase` |
| `database/AppDatabase.ets` | Opens the store, creates tables at version 0, all queries (trips, persons, expenses, current trip, analysis) |
| `database/table/` | Table names, column constants and `CREATE TABLE` SQL for `Trip`, `TripPerson`, `PersonExpense` |
| `model/` | `Trip` (with `Payment[]` and `Debt[]`), `TripPerson`, `PersonExpense`, `ExpenseAndPersons` |
| `pages/Index.ets` | Entry page: `Navigation` around an `ArcSwiper` with `TripPage` and `OldTripsPage` |
| `pages/TripPage.ets` | Current trip: members, add expense, finish trip, or start a new one |
| `pages/AddTripPage.ets`, `pages/AddExpensePage.ets` | Multi-step `ArcSwiper` forms; return results through `pushPathByName` pop callbacks |
| `pages/TripAnalysisPage.ets` | Computes totals, balances and settlements, saves them to the trip row |
| `pages/OldTripsPage.ets`, `OldTripExpensesPage.ets`, `PersonExpensesPage.ets`, `ExpenseDetailPage.ets` | History and drill-down screens |
| `entry/src/main/resources/base/profile/router_map.json` | Named destinations and their builder functions |

## Data model

- `Trip`: one row has `is_current = 1` (`setCurrentTrip`, `clearCurrentTrip`); `finished_at` marks it as old. `total_amount`, `payments_per_person` and `debts` are written once by the analysis, with the last two as JSON text.
- `TripPerson`: names are unique per trip (case-insensitive check in code, not in SQL). Trip names are unique the same way.
- `PersonExpense`: `participants_Ids` is a JSON array of person ids; the share is `amount / participants.length`.
- Settlement: creditors and debtors are matched greedily, amounts rounded to 2 decimals, balances under 0.001 ignored.
- The schema has no migration path: `initRdb` only creates tables when `store.version` is 0. Bump the version and add upgrade SQL when changing columns.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (SDK API 21); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- New navigation destinations go into `router_map.json` with an exported `@Builder` function.
- Get the database through the registry; do not open a second `RdbStore`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
