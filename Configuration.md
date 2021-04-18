# Types of config files
In Twitch Rewards Farmer, there are two types of config files. The first is your normal ```config.json``` file, and the second is a file called ```fallback.json```. ```fallback.json``` contains a list of streamers that Twitch Rewards Farmer should watch instead if no streamer with drops is found. This behavior is not enabled by default. Both of these files can be found in the config folder, which itself is in the same folder as ```index.js```.

# config.json Attributes
| Attribute                   | Value Type | Purpose |
| :-------------------------- | :-------:  | :-------------------------------------------------------------------------------------------------- |
| app                         | Object     | Stores all attributes related to the core functionality of TRF                                      |
| app["refreshRate"]          | Number     | How often to validate the state of the current stream, in minutes                                   |
| app["debug"]                | Boolean    | Whether or not to print information helpful for debugging                                           |
| app["useMultipleAccounts"]  | Boolean    | Currently does nothing                                                                              |
| app["collectChannelPoints"] | Boolean    | Whether or not to collect channel points by clicking the green treasure chest near chat             |
| app["dropsOnly"]            | Boolean    | Whether or not TRF should strictly watch streamers with drops enabled only                          |
| app["fallback"]             | Boolean    | Whether or not TRF should watch streamers specified in fallback.json                                |
| app["waitForStream"]        | Boolean    | Whether or not TRF should wait for a stream to go live, in the case that no valid streams are found |
| twitch                      | Object     | Stores all attributes related to Twitch specifically                                                |
| twitch["clientid"]          | String     | The client ID of your Twitch developer app                                                          |
| twitch["clientsecret"]      | String     | The client secret of your Twitch developer app                                                      |
| twitch["game"]              | Number     | The game ID that TRF should look for drops in                                                       |

# fallback.json Configuration
```fallback.json``` consists only of a single array. This array should only contain strings, and should list the usernames of streamers you would like to fall back onto in the case that no valid streamrs are live, and you have ```app["fallback"]``` enabled in ```config.json```. Usernames are case insensitive.