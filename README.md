# Welcome to RControl

RControl helps you control the Conrad 8 channel relay-card. At its core is `RControlLib`, a `.NET` library you can use directly in your own applications, and on top of that a small `.NET`-Console-App (CLI) for controlling the relay-card straight from the `command-line`!

# Based On 
https://github.com/hb9fxq/RelayCard

# Nuget
As of 07/11/2023 `RControlLib` is available as a nuget package [here](https://www.nuget.org/packages/RControlLib) and can be used in other `.NET Projects`. It targets `.NET 10`.

# Example
![Example screenshot](https://user-images.githubusercontent.com/10423894/179399063-281553ab-76f7-4472-ab51-2083b61ca7e3.png)

# Documentation for RelayControl
## Basic Commands
| Command                | Description                                                            |
|------------------------|--------------------------------------------------------------------------|
| -h                     | Shows the documentation                                                |
| -p                     | Port: Default port is /dev/ttyUSB0 for usage on Linux / COM1 on Windows       |
| -s                     | Switch all relays off on each card                                     |
| -s -c 1...255          | Switch all relays off on Card X                                        |
| -t -r 1...8            | Handle Relay r on Card1 as a Taster (Switch on and after a delay off)  |
| -t -c 1...255 -r 1...8 | Handle Relay r on Card c as a Taster (Switch on and after a delay off) |

## Simple swichting (must be always the first parameter)

| Command                | Description                                                                           |
|------------------------|---------------------------------------------------------------------------------------|
| AAAAAAAA               | A bit sequence which will be sent to Card 1                                           |
| X,AAAAAAAA             | A bit sequence which will be sent to Card X 1 <= X <= 255                             |
| 0,AAAAAAAA             | Broadcast: This command will be sent and exceuted by each and every card              |
| AAAAAAAABBBBBBBB       | A bit sequence which will be splitted and