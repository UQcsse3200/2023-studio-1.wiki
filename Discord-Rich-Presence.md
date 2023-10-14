# Discord Rich Presence
This feature adds the ability for Discord to display the activity of a user playing Gardens of the Galaxy. 
## Programming Choices
As Discord's own library, [Discord Game SDK](https://discord.com/developers/docs/game-sdk/sdk-starter-guide), uses C, C++, or C# and they do not provide any other way to enable this functionality, it was necessary to implement this featuring using an external wrapper library. The implementation used was to use [discord-rpc](https://github.com/Vatuu/discord-rpc) by [Vatuu](https://github.com/Vatuu). This library and the library it is a wrapper for [Discord RPC](https://github.com/discord/discord-rpc) are both depreciated, but there is no way to implement this functionality without using these library, thus, it was chosen to do so. 
## UML Diagram
![Discord Activity UML Diagram](https://raw.githubusercontent.com/UQcsse3200/2023-studio-1/e595833bda661a6b98805aba694b0430a2b74b86/assets/wiki/Discord%20Activity%20UML.png)