# Installation and Setup

Magic Fit installs from inside Blender. You add its download address once, install it like any other extension, and
Blender keeps it up to date for you.

## Before you start

- **Blender 5.2 or newer.** Older versions can't install it.
- **Windows (64-bit) if you want Weight Transfer.** It needs a math library called SciPy, and the copy that comes with
  Magic Fit is built for Windows. On other systems, everything except Weight Transfer works. The Weight Transfer
  panel then tells you what's missing, and the weight brushes still work.
- **A body to work against.** Most tools measure against a full FFXIV body mesh with its armature (the skeleton it's
  attached to). See [the Body](Glossary#the-body).
- **FFXIV installed on the same computer, only for [Face Weights](Face-Weights).** Magic Fit reads the game's faces
  from your install the first time you use it. It never changes your game files.

## Step by step

<!-- SCREENSHOT: images/installation/add-repository.png | Edit > Preferences > Get Extensions with the Repositories menu open and Add Remote Repository highlighted -->

1. In Blender, open **Edit → Preferences → Get Extensions**.
2. Click **Repositories**, click **+**, and choose **Add Remote Repository**.
3. Paste this address into the URL field and confirm:

   ```
   https://raw.githubusercontent.com/link-0402/MagicFit/main/blender_repo/index.json
   ```
4. Tick **Check for Updates on Startup**, so new versions arrive automatically.
5. Find **Magic Fit** in the list and click **Install**. The download is about 32 MB because it includes SciPy. Blender
   sets SciPy up for you.
6. Close the preferences. In the 3D Viewport, move the mouse over the viewport and press **N**. Then open the
   **Magic Fit** tab.

![The 3D Viewport with the sidebar open on the Magic Fit tab](images/installation/sidebar-tab.png)

If you can't see the **Magic Fit** tab, see [Troubleshooting and FAQ](Troubleshooting-and-FAQ#i-cant-find-the-magic-fit-tab).

## Updating

With **Check for Updates on Startup** ticked, Blender tells you when a new version exists. Open **Edit → Preferences →
Get Extensions** and click **Update** next to Magic Fit.

## Optional setup

- **Face Weights: where the game is.** Magic Fit looks for FFXIV where XIVLauncher, the game's installer or Steam put
  it. If it can't find it, open **Edit → Preferences → Add-ons → Magic Fit** and set **Game Folder** to the folder that
  has `game` and `boot` in it. The Face panel also has a **Set the Game Folder** button.
- **The Customize+ shortcut.** **Alt Shift C** turns Customize+ off and on. You can change the key in the same
  preferences. See [Customize+](Customize-Plus).

## Other add-ons

- **Robust Weight Transfer.** Weight Transfer started there and does everything it did. You can uninstall the old
  add-on, or keep both: they share the same SciPy. See
  [Coming from Robust Weight Transfer](Weight-Transfer#coming-from-robust-weight-transfer).

## Next

Open [The Sidebar](The-Sidebar) for a tour of the tab.
