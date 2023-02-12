ArcAPI is the ArcOS Backend. This is the place where users can store files, message each other, and where their user data is stored. Without it, you'll have a limited experience, since most of the more complex ArcOS apps rely on the backend.

## Technologies

The ArcOS backend is built using:

- My [cTerm-API-Baselayer](https://github.com/IzKuipers/cTerm-API-v1)
- The [NodeJS](https://nodejs.org) project, with the following modules:
  - [Argon2](https://npmjs.com/package/argon2)
  - [Cors](https://npmjs.com/package/cors)
  - [Mime-Types](https://npmjs.com/package/mime-types)
  - [URL](https://npmjs.com/package/url)

## Features

The following features are part of ArcAPI:

- ArcFS: the system that allows users to store and access files and folders on the API.
- Messaging: Users use this to send messages to others on the API
- User Data: Anyone who uses ArcAPI has their preferences stored on the API for cross-device functionality.

## Configuration

Upon running the API for the first time, a `config.json` file will be generated in the working directory. This file is read on each launch and the API updated accordingly. ArcAPI configuration options are:

| Option           | Type     | Default Value | Description                                                                                                                                         |
| ---------------- | -------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `port`           | `number` | 3333          | This is the port that the API listens on. The frontend listens on port `3333` for local API's.                                                      |
| `name`           | `string` | `ArcAPI`      | The name of the API used in various endpoints and the console.                                                                                      |
| `paths`          | (object) | (object)      | These paths define where the ArcAPI data is stored on your device.                                                                                  |
| `paths.fs`       | `string` | `./fs`        | This is where ArcFS user files are stored                                                                                                           |
| `paths.db`       | `string` | `./db`        | This is where ArcOS stores database files for preferences, authentication and more.                                                                 |
| `paths.template` | `string` | `./template`  | The ArcFS User Template is stored here. ([More info](#templating))                                                                                  |
| `maxFSSize`      | `number` | 2147483648    | This tells the API how much storage each user account is allowed to take up. This quota is displayed in the bottom left corner of the File Manager. |

### Keep in mind!

Any missing or wrongly configured options in this file can cause the API to crash or hang on requests. It is up to the API administrator to configure it correctly using the values mentioned above.

## Templating

ArcOS users can have a template assigned to their ArcFS account. Any contents in the template directory (`./template` by default) are copied to user folders when their account are being created. Keep in mind that existing accounts will not receive any changes you make to the template. Data is only copied to the user directory at account creation, not later.

### Recommended setup

I recommend the following layout for the template directory:

```
\---template
    |   Welcome.md
    |
    +---Documents
    +---Notes
    \---Pictures
```

The Welcome.md file can contain information about the ArcAPI instance the user is working on, for example, if you have a custom ArcFS max quota, this file is a good place to mention that.

## Deploying the API

It is recommended that you use the [instructions on the Getting Started page](https://github.com/IzK-ArcOS/docs/wiki/Getting-Started#running-an-arcapi-locally) to run the API on your machine. These instructions also work when deploying to any server environments. And, before you make an issue, no there is no docker image, and there won't ever be an official docker image for this API.
