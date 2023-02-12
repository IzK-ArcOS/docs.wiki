The ArcOS frontend is the biggest part of the project. It is everything from the boot screen to the settings app. This page goes over the details of the frontend, and how you can use it yourself.

## Apps

ArcOS applications function in the same way as apps on a real OS. It's got events, properties, source code, everything that you can imagine an app to have. An app can only be opened once at a time, you can't currently open multiple instances of the same application.

### What does an app contain?

Here is a table of what data is in all apps:

| Property           | Type             | Optional? | Description                                                                                                       |
| ------------------ | ---------------- | --------- | ----------------------------------------------------------------------------------------------------------------- |
| `info`             | `GeneralAppInfo` | No        | Application information                                                                                           |
| `info.name`        | `string`         | No        | The app name                                                                                                      |
| `info.description` | `string`         | No        | A brief description of what the app is                                                                            |
| `info.builtin`     | `boolean`        | No        | Is it a bundled application or is it [sideloaded](#sideloading)?                                                  |
| `info.version`     | `string`         | No        | The application version                                                                                           |
| `info.author`      | `string`         | Yes       | The author of the application. For built-in apps, this is typically "ArcOS Team", "ArcOS" or "Izaak Kuipers" (me) |
| `info.hidden`      | `boolean`        | Yes       | Defines if this app shows up in the start menu                                                                    |
| `info.titleSuffix` | `string`         | Yes       | A string appended to the title. Can be set in ArcOS itself using `setTitleSuffix`                                 |
| `info.icon`        | `string`         | No        | The import URL to the app icon (typically from Papirus Icon Theme)                                                |
| `info.custom`      | `boolean`        | Yes       | Overrides the regular Window elements and CSS to make it just a regular svelte component                          |
| `info.onlineOnly`  | `boolean`        | Yes       | Defines if the application will only be imported if the user is on an [ArcAPI](./ArcAPI.md) instance              |
| `pos`              | `XY`             | No        | The start position of the app                                                                                     |
| `pos.x`            | `number`         | No        | the horizontal start position                                                                                     |
| `pos.y`            | `number`         | No        | the vertical start position                                                                                       |
| `size`             | `Size`           | No        | The start size of the application                                                                                 |
| `size.w`           | `number`         | No        | Size width                                                                                                        |
| `size.h`           | `number`         | No        | Size height                                                                                                       |
| `minSize`          | `Size`           | No        | The minimal size of the application                                                                               |
| `minSize.w`        | `number`         | No        | Size width                                                                                                        |
| `minSize.h`        | `number`         | No        | Size height                                                                                                       |
| `maxSize`          | `Size`           | No        | The maximal size of the application                                                                               |
| `maxSize.w`        | `number`         | No        | Size width                                                                                                        |
| `maxSize.h`        | `number`         | No        | Size height                                                                                                       |
