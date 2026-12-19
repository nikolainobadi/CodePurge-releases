# CodePurge

Free disk space by deleting stale Xcode derived data and SwiftPM caches

CodePurge is a macOS menu bar app for Xcode developers. See how much space your build data and cached packages use, choose what to remove, and review the folders before moving them to the Trash.

This repository contains release builds only, not source code.

## Install

Requires macOS 26 or later and Homebrew.

```sh
brew install --cask nikolainobadi/nn/codepurge
```

## Use CodePurge

CodePurge moves folders to the macOS Trash. You can restore them from the Trash or empty it to reclaim disk space. Xcode may recreate derived data when it builds. SwiftPM downloads removed cached packages again when a project resolves them.

1. Open CodePurge from Applications, then click its menu bar icon.
2. Select **Derived Data** or **Package Cache** and click **Grant Access…**. Choose your Xcode derived data folder (normally `~/Library/Developer/Xcode/DerivedData`) or SwiftPM's cache at `~/Library/Caches/org.swift.swiftpm/repositories`. CodePurge remembers access for each folder.
3. Review the total size and choose a cleanup option:
   - **Derived Data:** choose **Trash All**, **Trash Worktree Data**, or select individual folders.
   - **Package Cache:** choose **Trash All**, **Trash Stale**, or select individual folders. Set the stale threshold to 7, 14, 30, or 90 days; the default is 30 days. Packages with no known fetch date also count as stale.
4. Review the folder list and size, then click **Move to Trash** to confirm. CodePurge reports how many folders it moved, their total size, and any folders it couldn’t move.

If Xcode is running, CodePurge warns you before cleanup because it may recreate build data or fetch packages again.

## Releases

Builds and release notes for every version are on the [releases page](https://github.com/nikolainobadi/CodePurge-releases/releases).