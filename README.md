# Minecraft-Infinite-MP

This is an unofficial version of [Minecraft Infinite](https://github.com/VesuviusVenox/Minecraft-Infinite) that introduces support for Multiplayer.

Minecraft Infinite itself currently has no plans to support multiplayer, and this is an intentional choice. As a result, I've begun working on this project in my spare time to give Minecraft Infinite actual, proper multiplayer, mainly so I can enjoy it with my friends. If you want to try it out, please continue reading.

## Disclaimer

I am not affiliated or part of the Minecraft Infinite dev team (i.e. the Legacy+ team) nor am I affiliated with Minecraft or Mojang. This is a purely personal/community project.

You may also notice that Claude is on the contributor list. Although I am not using Claude in specific anymore, you might be wondering 'is AI used?' and the answer is yes, but this is *not* vibecoded.

When AI/LLMs are used, it is specifically for the following reasons:
- Investigating the root causes of bugs in multiplayer. This is by far where it is most helpful, as it saves dozens if not hundreds of hours worth of time. Multiplayer bugs can be nasty to address.
- Proposing *candidate* fixes for me to evaluate. This is where I am most actively involved, as AI sometimes offers fixes that make incorrect assumptions about what code should look like, or worse, offers a fix that acts as a bandaid (addressing the symptom of a bug, rather than the root cause of the bug itself). It's my responsibility here to push back.
- Exploring the codebase.

Aside from that:
- I test every single fix or code change that is made and don't trust AI output blindly. The *only* exceptions here are small code changes where I know for a fact it does not need testing. Usually this is small refactors.
- I am the one writing documents, comments, changelogs, anything that other people need to read. All of it is 100% human written by me because of two reasons: firstly, AI *still* sucks at talking to people despite becoming more capable. Secondly, having AI do the writing for you is disrespectful to the people who will be reading your work due to the asymmetry of effort involved.

The truth is that multiplayer support is a monumental effort, and I have limited spare time. Without some kind of assistance from LLMs, multiplayer is simply never happening.

## Important

Right now, this project is **heavily** WIP, meaning you are bound to encounter all sorts of bugs and issues while I squash them. Here be dragons. Once multiplayer gets to a stable state, I'll remove this warning. Back up any worlds you care about.

You can do your part! When finding bugs, please report them on *this* repo's issue tracker rather than reporting it to the original developers. You'll notice that versions look like `Minecraft Infinite 1.0-150826`. That last number refers to a specific build of Minecraft Infinite MP, so **include it** with a description of what happened during the crash as well as logs. 

Lastly, I won't be adding any new content, mechanics or features that aren't necessary for multiplayer. This project is purely focused on allowing people to play together. The only exception to this is commands, and only the strictly useful ones.

## Installing and running (for players)

1. Download the MultiMC/Prism instance from [this repo's releases](https://github.com/Trivaxy/Minecraft-Infinite-MP/releases)
2. Follow the instructions [here](https://github.com/VesuviusVenox/Minecraft-Infinite), just using the file you downloaded instead of the official Infinite instance

The dedicated server jar is also available, which you'll need if you want to host a server. As for how to host, search up port forwarding or rely on something like Radmin/ZeroTier.

Run the server by using your terminal and running `java -Xms3G -Xmx3G -jar <server file>.jar nogui`

## Contributing

Originally, this project was using decompiled source and a gradle-based patching system to allow people to contribute without distributing Minecraft Infinite's source. But now, the project itself builds upon Minecraft Infinite's source directly, and as a result code contributions aren't possible at the moment. Sorry.

However, you can still contribute. The best way is to [open issues](https://github.com/Trivaxy/Minecraft-Infinite-MP/releases) so we can squash bugs. Thank you!
