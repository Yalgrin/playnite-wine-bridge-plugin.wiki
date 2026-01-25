# Plugin usage guide

> **Note: Since you're using Playnite under Wine, which is not officially supported, you might encounter unexpected
issues. If you do, please DON'T just blindly report them to the official Playnite (or related plugin) issue tracker.
Check if the problem occurs on the Windows version first.**

### Playnite installation

You need to have Playnite running inside a Wine prefix. Here are some general tips on setting this up:
- use Wine 9 or above,
- use `winetricks` to install `corefonts dotnet48` inside the target prefix,
- after the app is installed, enable the following option: Settings > Advanced >
  Disable hardware acceleration
- alternatively, you can try using a virtual desktop if you want to keep the hardware acceleration. The UI should be less glitchy than when you're not using it.
- don't use `gamemoderun` and similar tools.

Install any library extensions you want to use with Playnite. Install this plugin from the official Playnite
extension repository.

### Library configuration

In the best case scenario, you should be able to use the plugin without much configuration. All the paths for the necessary launchers should be detected automatically. Here's how it should look like:

//TODO

After that, go to the Integrations tab and select the ones you want to use.

### Emulator configuration

//TODO

### Usage

Supported libraries should work more or less the same as on Windows.

### Custom play actions

//TODO

### Known issues

//TODO