Build ExtensionKit extensions the way iOS loads them: an extension whose Info.plist has `EXAppExtensionAttributes` goes in the app's `Extensions` folder, keeps no `NSExtension` key, and starts at its own `@main` instead of `_NSExtensionMain`.

Upstream puts every extension in `PlugIns` with an empty `NSExtension` and the old entry point, which is right for classic extensions (keyboards, widgets) but not for ExtensionKit ones, such as Screen Time's Device Activity report, which iOS looks for in `Extensions`.

Once upstream builds ExtensionKit extensions, this patch is done.
