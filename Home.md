
# Design

Strokes works by hooking into a couple of ancient C++ Windows APIs for sending and receiving key events. I'll go through the architecture and the tools that it uses on this page.

## Architecture

![architecture](/naddeoa/strokes/wiki/diagrams/arch.png)

A non-trivial part of this project involved searching online for which APIs to use to even send/get key events, and once that was known, figuring out what [syntax to use to actually call them][ex_calling_cpp]. For whatever reason, it looks like the APIs that are used to do these things are all very old and written in C++, which means using them from C# or F# requires some special syntax. This was mostly trial and error and all of that code is quarantined in the NativeBindings folder. After figuring out the magic combinations of symbols and struct layouts, to call the APIs, the diagram above captures the important parts of how the rest of the application works.

- [Hooks][file_hooks]: This file contains all of that magic code to call the [SetWindowsHookExa][api_setwindowshook] function, which is apparently how you send keys to windows. The purpose of this file, beyond setting up that listener, is to expose something a bit nicer to the rest of Strokes than having to care about the way that Windows needs you to call it.
- [Event Manager][file_eventmanager]: This file manages all of the state in Strokes. It sets up a listener to the Hooks module so it can get notified of keyboard events from Windows, listen to each event as it comes in, updates some state to keep track of which keys are currently pressed, calls a bunch of Handlers to see what they want to do in response to a key press, and execute the actions that the handlers return.
- [Handler][obj_handler]: These are functions that get a key press event and return an action. They could, for example, respond to a key press event by saying "don't let this key press get through to the focused application, send these keys instead."
- [handleAction][obj_handleAction]: This function takes an action and actually executes the side effect. For a [ToKeyPress action][obj_toKeyPressAction], that means using the SendInput API (the other ancient Windows API) to trigger key presses.

Here is an example of what happens when you press a key.

![example key press](/naddeoa/strokes/wiki/diagrams/handle-events.png)

The other important part of the application is concerned with defining handlers without having to write code. Here, [Karabiner's][app_karabiner] [JSON configuration solution][app_karabiner_json] was an inspiration. Stroke's has an [example of what that config looks][file_jsonconfig] like checked in. It will probably change over time. When Strokes starts up, it checks for this file at `~/.strokes.json` (if that's even the way that Windows people write $HOME), parses this file, and generates handlers.


## Tools

I'm just using Visual Studio, nothing special. I don't use Windows often so I'm open to anything here. I picked F# because I like functional programming languages and this was a good excuse. I'm pretty set on that. I use some [Visual Studio plugin][app_vs_installer] to generate the installation msi file. That's all a manual process at the moment. That could definitely use improvement.

[api_sendinput]: https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput
[api_setwindowshook]: https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowshookexa
[ex_calling_c++]: https://github.com/naddeoa/strokes/blob/master/ConsoleApplication1/NativeBindings/Hooks.fs#L13-L27
[file_hooks]: https://github.com/naddeoa/strokes/blob/master/ConsoleApplication1/NativeBindings/Hooks.fs
[file_eventmanager]: https://github.com/naddeoa/strokes/blob/master/ConsoleApplication1/EventManager.fs
[file_jsonconfig]:https://github.com/naddeoa/strokes/blob/master/.strokes.json
[obj_handler]: https://github.com/naddeoa/strokes/blob/master/ConsoleApplication1/EventManager.fs#L23-L39
[obj_handleAction]: https://github.com/naddeoa/strokes/blob/master/ConsoleApplication1/EventManager.fs#L142
[obj_toKeyPressAction]: https://github.com/naddeoa/strokes/blob/master/ConsoleApplication1/EventManager.fs#L18-L20
[app_karabiner]: https://github.com/pqrs-org/Karabiner-Elements
[app_karabiner_json]: https://pqrs.org/osx/karabiner/json.html#complex_modifications-data-structure
[app_vs_installer]: https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2017InstallerProjects
