ArcTerm is ArcOS' integrated terminal. it houses many commands that can help you get faster to where you want to go. ArcTerm was a fixed thing in the previous codebase, meaning; there wasn't anything you could configure yourself. Everything was up to me to decide, and you, the user, had no saying in how it was going to look. With the new version, this changes. We implemented multiple configuration options which you can change to personalize your ArcTerm.

## Configuration

Below you'll find the configuration options you can change. ArcTerm's configuration is stored on your ArcFS root as `arcterm.conf`, and can be opened in the text editor to change its data.

| Key           | Type          | Default value                         | Description                                                                             |
| ------------- | ------------- | ------------------------------------- | --------------------------------------------------------------------------------------- |
| `prompt`      | `string`      | `[&u]: [~/&p] $ `                     | The prompt text. Parts surrounded with `[]` will be colored according to `promptColor`. |
| `promptColor` | `Color`       | `green`                               | The accent color of ArcTerm.                                                            |
| `greeting`    | `string`      | `ArcTerm & ArcOS v (...) ArcOS team.` | The greeting you see below the ArcTerm ASCII (if enabled)                               |
| `width`       | `number`      | `700`                                 | The initial window width of app `ArcTerm`                                               |
| `height`      | `number`      | `420`                                 | The initial window height of app `ArcTerm`                                              |
| `noLogo`      | `yes` or `no` | `no`                                  | Decides if the ArcTerm ASCII is shown or not                                            |

### Interface Color

The following colors are part of the `Color` interface:

| Color  | Key      |
| ------ | -------- |
| White  | `white`  |
| Red    | `red`    |
| Orange | `orange` |
| Yellow | `yellow` |
| Green  | `green`  |
| Aqua   | `aqua`   |
| Blue   | `blue`   |
| Purple | `purple` |

### The prompt

There are several variables you can apply to the prompt to display various information. These variables go as follows:

| Variable | Name     | Initial value                                  |
| -------- | -------- | ---------------------------------------------- |
| `&u`     | Username | your ArcAPI username                           |
| `&s`     | Server   | ArcAPI server (`arcos-server` in LocalStorage) |
| `&p`     | Path     | The current directory path of ArcTerm          |

## Commands

ArcTerm has various commands. To get a list of them inside ArcTerm, simply type `help`. Below is a table showing all commands (if I don't forget to update it).

| Command   | Description                                              | Syntax              |
| --------- | -------------------------------------------------------- | ------------------- |
| `help`    | Display a list of built-in commands                      | `help`              |
| `clear`   | Clear the terminal                                       | `clear`             |
| `open`    | Open an app by app ID                                    | `open <appId>`      |
| `applist` | Show a list of applications                              | `applist [opened?]` |
| `dir`     | Show the contents of the current directory               | `dir`               |
| `cd`      | Change path to specified directory (`..` for parent dir) | `cd <path / '..'>`  |
| `run`     | Open a file from ArcAPI                                  | `run <filename>`    |
| `mkdir`   | Create a directory                                       | `mkdir <name>`      |
| `rm`      | Delete a file/directory                                  | `rm <name>`         |
| `reload`  | Dispose the current instance and start a new one.        | `reload`            |
| `atconf`  | Open the ArcTerm configuration file in `TextEditor`      | `atconf`            |
| `kill`    | Terminate an app by app ID                               | `kill <appId>`      |
| `colors`  | Display all ArcTerm colors                               | `colors`            |
| `echo`    | Echo a string                                            | `echo "<string>"`   |
| `env`     | Show the current loaded configuration                    | `env`               |
