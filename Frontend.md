# NOT YET FINISHED

The ArcOS frontend is the biggest part of the project. It is everything from the boot screen to the settings app. This page goes over the details of the frontend, and how you can use it yourself.

## Apps

ArcOS applications function in the same way as apps on a real OS. It's got events, properties, source code, everything that you can imagine an app to have. An app can only be opened once at a time, you can't currently open multiple instances of the same application.

### What does an app contain?

Here is a table of what data is in all apps:

| Property  | Type             | Optional? | Description                         |
| --------- | ---------------- | --------- | ----------------------------------- |
| `info`    | `GeneralAppInfo` | No        | Application information             |
| `pos`     | `XY`             | No        | The start position of the app       |
| `size`    | `Size`           | No        | The start size of the application   |
| `minSize` | `Size`           | No        | The minimal size of the application |
| `maxSize` | `Size`           | No        | The maximal size of the application |
