## About Citra 

#### What is Citra?

Citra is a work-in-progress Nintendo 3DS emulator started in early 2014. Citra can currently emulate, with varying degrees of success, a wide variety of different homebrew programs and commercial software.

#### What is Citra's License?

Citra is an open-source project, licensed under the GPLv2 (or any later version). Refer to the [license document](https://github.com/citra-emu/citra/blob/master/license.txt) for more information.

#### Who made Citra?

Citra has an active team of open-source developers. Over 50 people have worked hard on the project since its founding in 2014! The list of contributors can be found [on GitHub](https://github.com/citra-emu/citra/graphs/contributors).

Citra is not affiliated with Nintendo in any way.

## Running games in Citra

#### Where can I download games to use with Citra?

Short answer: You don't. Buy games and dump them with a Nintendo 3DS.

Long answer: Downloading commercial games is illegal and thus strongly frowned upon by the Citra developers. To prevent legal issues, this includes gray areas like downloading games which you purchased earlier. You don't necessarily need to own a 3DS yourself, as you can buy game cartridges and dump them with a friend's console. On the other hand, copying a friend's game dump is considered illegal. Please note that any mention or discussion of piracy on our forum or IRC channels will result in being banned from our community. 

Please refer to [[Dumping Game Cartridges]] for guidance on how to dump games for use with Citra.

#### When launching a game, I get a "Failed to Decrypt Error". I want to run backups of retail titles that I own, how can I do that?

Citra does not natively run dumps of games that have not been decrypted properly. This requires a physical 3DS and the game be owned.
Refer to [[Dumping Game Cartridges]].

#### Does this mean I can play \<insert retail game here\> on my PC?

Citra can, ostensibly, "play" many different games, including The Legend of Zelda: Ocarina of Time and Animal Crossing. 

Many games, however, will not load at all, only showing a black screen. Many other games will only show the title screen and then freeze, or crash.

You can expect many games to run slowly, though, and to exhibit many gameplay and graphical glitches.

If you're interested in 3DS emulation as an experiment, you may gain something out of trying Citra, but if you're simply looking to play games then stick to your 3DS handheld.

#### Can Citra run Pokémon games?

Not at the moment. While you may have seen screenshots or videos of Citra running Pokemon games, these have been made with non-official builds. Pokemon games do not currently run with our [nightly releases](https://citra-emu.org/page/download).

#### Can I expect Citra to play [GAME] at full-speed?
Citra cannot currently play most games at full speed, especially games that have 3D graphics.

#### I saw a YouTube video about [GAME], why doesn't it work on the nightly?

Alternative custom branches may have not been merged into master. We only support nightly builds based on master branch. https://github.com/citra-emu/citra
Unofficial branches are not supported. There may be other branches that are planned to be merged, but must go through vetting first to ensure they are good contributions to the project long term.

## System requirements and common issues

#### Which platforms does Citra support?

We're pleased to say that Citra works on all three major desktop OSs!

Citra is actively tested and supported on 64-bit versions of Windows (7 and up), Linux and OS X. Other platforms may work, but aren't tested by developers. In the far future, mobile platforms may be targeted as well. We have no plans to support 32-bit operating systems.

#### What kind of specs do I need to run Citra?

At this point, Citra is simply not fast enough to run most commercial games at full speed, even if your computer can run the most demanding of PC games just fine.

The only _hard_ requirements for Citra is a graphics chip that supports **at least OpenGL 3.3** and a **64-bit OS**, but you definitely want a processor with the highest possible performance per core.

#### When I try to start any game, Citra immediately crashes!

It is very likely that this issue is caused by your GPU or drivers not supporting OpenGL 3.3. Try updating to the latest drivers if possible, and verify that either your driver control panel or a tool like [GPU Caps Viewer](http://www.ozone3d.net/gpu_caps_viewer/) reports that you can use at least OpenGL 3.3. If updating drivers doesn't help, you'll need to upgrade your GPU or wait until we remove this limitation from the software renderer. (The hardware renderer will never support lower OpenGL versions.)

#### Citra complains about missing DLLs.

First, if you've downloaded any DLL files from the Internet and placed them in the Citra or a system folder, *remove them first*, they will not solve your problem and may cause system instability. Then download and install the *x64* variant (vc_redist.x64.exe) of [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) from Microsoft. If that doesn't help, ensure you have also extracted the DLL files that come included with the Citra builds and that they are in the same directory as the executable.

#### I've dumped my game, but when I load it Citra crashes/prints a bunch of gibberish to the console!

Games need to be decrypted on a 3DS before being usable in Citra. This is a technical limitation and it is unlikely that it can be removed in the foreseeable future. To decrypt your games, you will need to have a 3DS system running firmware 9.2 or lower and follow the [[Dumping Game Cartridges]] guide.

#### What should I do if I get an error saying something like "GetConfigInfoBlock: Config block 0xXXXXX with flags X and size X was not found"?

Sometimes a game will freeze and you'll get an error which looks like this in the log, usually followed by a "Fatal Error":

```
Service.CFG <Error> core\hle\service\cfg\cfg.cpp:Service::CFG::GetConfigInfoBlock:236: Config block 0xA0001 with flags 2 and size 2 was not found
```

In this case, try deleting the file at `user/nand/data/00000000000000000000000000000000/sysdata/00010017/00000000/config` and running the latest version of Citra. If this does not work, then note the config block number (`0xA0001` in the example) and file a bug report.

#### Where is the folder for the emulated SD card?

The folder for the emulated SD card is named `sdmc`.

Under Windows, you can find it in the `user` folder along with the citra executable.

Under Linux, you can find it in `~/.local/share/citra-emu/`.

## Development and contributions

#### How can I develop or contribute to the project?

If you're interested in contributing, fork the project here in GitHub, and then create a Pull Request when you're ready to submit your contribution. Unless your change is trivial, however, it is strongly recommended that you join our development channel (#citra-dev @ [Freenode](https://webchat.freenode.net/)) to coordinate with the developers beforehand. Make sure to review our [coding guidelines](https://github.com/citra-emu/citra/blob/master/CONTRIBUTING.md) and ensure your changes follow them. If you're looking for ideas on things to work on, try looking around our issue tracker. Some issues are tagged with the [D-easy](https://github.com/citra-emu/citra/issues?q=is:open+is:issue+label:D-easy) label, which means they're smaller tasks that should be easier to get into.

#### I'd like to be a beta tester, how can I help?

If you try some games and run into issues like graphical glitches, freezes and especially regressions from previous versions, you can try reporting them in our issue tracker, accompanied by logs from the emulator if possible. Do *not* report an issue if a game simply fails to boot entirely.

#### I think what you guys are doing is awesome! I am not a developer, but still want to support the project. What can I do?

That's awesome! Such support is what motivates us to keep working! Stick around and keep motivating our work!

If you're interested in donating, we would gladly accept used hardware, games for testing, or money for development/infrastructure costs. Please see our [donations page](https://citra-emu.org/page/donate) for more information, or join our IRC channel (#citra @ [Freenode](https://webchat.freenode.net/)) and contact a developer.