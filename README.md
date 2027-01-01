# Clear Icons

A rootless SpringBoard tweak for jailbroken iOS (tested target: Dopamine, iOS 18.5, `iphoneos-arm64`) that re-renders every home screen, dock, folder, and App Library icon with an iOS 26-style liquid glass treatment on iOS 18: a live backdrop blur behind each icon tile (gaussian blur + saturation via `CABackdropLayer`, with a `UIVisualEffectView` fallback), translucent desaturated artwork above it, plus bloom, top sheen, and a specular glass rim overlay.

Current release: **1.1.7**. Package ID `com.notoriousnick04.clearicons`; upgrading from the old `com.killywilly.clearicons` package replaces it automatically and migrates preferences.

## Install (Sileo)

Add the notoriousnick04 source in Sileo:

```
https://notoriousnick04.github.io/sileo-repo/
```

Or tap: [Add to Sileo](sileo://source/https://notoriousnick04.github.io/sileo-repo/)

Then install **Clear Icons** (`com.notoriousnick04.clearicons`). The same source also lists **Tendies Manager** and future notoriousnick04 packages; each package's source code lives in its own GitHub repository.

The tweak installs to `/var/jb/Library/MobileSubstrate/DynamicLibraries/ClearIcons.dylib` + `ClearIcons.plist` (filter `com.apple.SpringBoard`, requires ElleKit, which Dopamine provides). On iOS 18 it hooks `SBIconImageView -updateImageContentsWithImage:imageAppearance:isRealContentsImage:animated:`, `-setDisplayedImage:`, layout/superview changes, and `SBFolderIconImageView -layoutSubviews`, `-configureGridMiniLayer:`, `-fulfillGridLayerForPageElement:`, and `-folderIconImageCache:didUpdateImagesForFolderIcon:imageAppearance:`; folder preview tiles get the same glass underlay with their internal `MTMaterialView` background suppressed, and every mini app icon inside the folder preview is re-rendered as a translucent glass tile with its own sheen and rim via `SBIconGridImage` cell patching, so folder tiles, their inner preview icons, and icons inside opened folders all match the rest of the home screen. The glass rim, bloom, and sheen are baked directly into each processed icon bitmap (with no extra overlay layers), each icon uses a single `CABackdropLayer` for its live backdrop, and folder tiles reuse a cached single-layer overlay image; notification badges stay above the icon image, and folder open/close transitions suppress the icon glass treatment while folder content is hosted inside the icon view, avoiding a white rim flash. The arm64e slice is built with chained fixups and pointer-auth relocations so SpringBoard loads it. Install resprings SpringBoard automatically; remove it in Sileo to respring back to stock icons.

Preferences live in `/var/jb/var/mobile/Library/Preferences/com.notoriousnick04.clearicons.plist`:

| key | type | default | meaning |
|---|---|---|---|
| `enabled` | bool | `true` | master switch |
| `style` | int | `0` | `0` light clear, `1` dark clear, `2` auto (follows UI style) |
| `alpha` | float | `0.62` | icon tile opacity, clamped `0.25`–`1.0` (lower = clearer) |

Edit the plist (Filza or `defaults`), then respring. A `com.notoriousnick04.clearicons.changed` Darwin notification reloads prefs live and clears the render cache without a respring.

## Build and release

Builds and releases are owned by the shared [`ios-kit`](https://github.com/notoriousnick04/ios-kit) CLI; this repository only declares its targets in `ios-kit.toml`.

```bash
ios-kit build                  # -> build/pkg/com.notoriousnick04.clearicons_<version>_iphoneos-arm64.deb
ios-kit release --dry-run      # preview tag/push/publish commands
ios-kit release                # builds, tags v<version>, pushes, and publishes the .deb
```

Install the kit once with `ios-kit`'s `./install.sh` and place the iPhoneOS SDK, `ldid`, and `ld64.lld` (LLVM 23.1.7 with arm64e authenticated-pointer chained-fixup support backported) in `~/.local/share/ios-kit/toolchain`. `ClearIcons` ships a universal arm64 + real arm64e dylib (SpringBoard on A12+ is arm64e). The version is read from `VERSION`; package metadata lives in `packaging/control`.

The Sileo source (`notoriousnick04/sileo-repo`) automatically picks up the newest GitHub Release `.deb` from this repository. Create a release whenever a new version is ready; the source index refreshes on its schedule or can be updated manually.

## Repo layout

```
Sources/            ClearIcons.mm (SpringBoard hooks), ClearIcons.plist
packaging/          control, postinst, postrm
ios-kit.toml        build and staging manifest for the shared ios-kit CLI
VERSION             package version (single source)
```
