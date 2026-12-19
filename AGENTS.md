# Event Calendar

HarmonyOS smart watch app that shows the device calendar through Calendar Kit. An `ArcSwiper` holds two screens: an `ArcList` of events grouped by day with an `ArcButton` that adds an event, and a month calendar picker (`SmartCalendarPicker`) with dots on days that have events and a year/month selector. Tapping an event opens a detail page. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map (`EventPage`); arc components (`ArcSwiper`, `ArcList`, `ArcButton`) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Calendar Kit (`calendarManager`: `getCalendar`, `getEvents`, `editEvent`), ArkUI, Ability Kit (runtime permission request) |
| Permissions | `ohos.permission.READ_CALENDAR`, `ohos.permission.WRITE_CALENDAR` (requested at runtime by `PermissionHandler`) |
| Third-party packages | `dayjs` ^1.11.13 (`entry/oh-package.json5`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/entryability/EntryAbility.ets` | Saves the context in `GlobalContext`, loads `pages/Index` |
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host, permission check, `ArcSwiper` with `HomeView` and `SmartCalendarPicker` |
| `entry/src/main/ets/pages/EventPage.ets`, `views/EventView.ets` | Event detail route (`EventPageBuilder`), event passed as the route parameter |
| `entry/src/main/ets/views/HomeView.ets` | Events grouped by day, "add event" button |
| `entry/src/main/ets/components/Calendar/` | `SmartCalendarPicker` (month grid with previous/next month days), `YearMonthSelector` |
| `entry/src/main/ets/components/` | List items, event dot, header and loader builders |
| `entry/src/main/ets/services/CalendarService.ets` | Calendar Kit wrapper: default calendar, events, days in month with `hasEvents`, `addEvent` |
| `entry/src/main/ets/services/EventService.ets`, `PermissionHandler.ets` | Event lookup; calendar permission check and request |
| `entry/src/main/ets/lib/` | `dayjs` formatting helpers, constants, types |
| `entry/src/main/ets/models/GlobalNavPathStack.ets` | Shared `NavPathStack` singleton |
| `entry/src/main/resources/base/profile/route_map.json` | Route `EventPage` |

## How it works

- Only the default calendar (`calendarManager.getCalendar()`) is read; events are grouped by day in `GroupedEventModel`.
- `CalendarService.addEvent` builds a fixed sample event (title "Event", now + 1 hour, daily recurrence, a placeholder `service.uri`) and passes it to `editEvent`; there is no event form in the app.
- `getDaysInMonth` reads all events once per day of the month, three months at a time; expect it to be slow with a large calendar.

## Before it runs

- Grant calendar access on first launch; without it the lists stay empty.
- Events come from the watch's own calendar; add some on the device (or with the add button) to see data.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` for `dayjs`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
