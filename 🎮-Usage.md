> Tip: If the videos do not load, refresh your page.

## tl;dr

To use Palworld Save Pal, follow these steps:

### Desktop

1. Download and extract Palworld Save Pal, PSP (make sure you unblock the zip, as detailed [here](https://github.com/oMaN-Rod/palworld-save-pal/wiki/FAQ#cx_freeze-python-error-in-main-script)). If you've downloaded it via nexus/vortex, be aware that PSP is a standalone application and NOT an in-game mod.
2. Open PSP and select steam or gamepass.
3. Load save files:
   1. *Steam*: navigate to your `Level.sav`, typically in `%localappdata%\Pal\Saved\SaveGames`
   2. *Xbox*: navigate to your `container.index` file typically located in `%localappdata%\Packages\PocketpairInc.Palworld_ad4psfrxyesvt\SystemAppData\wgs`
4. Edit save.
5. Click the blue save file icon next to the player select after making changes.
6. On the left side of PSP, go to the *Files* tab
7. Click *Save*. This exports the save file. This will overwrite the `Level.sav` (or gamepass equivalent) in the game's save folder
8. Boot Palworld, your edited save should now load
9. If it doesn't load, or you receive any errors at all during the process, join the [discord](https://discord.gg/YWZFPy9G8J) (fastest way to get help) or start a [thread here](https://github.com/oMaN-Rod/palworld-save-pal/discussions).

### Web & Docker

1. Copy the save
2. Delete files keeping `Level.sav`, `LevelMeta.sav`, and `Players` folder
3. Zip it
4. Load it in PSP
5. Make your changes
6. **Hit 'save all changes' button**
7. **Go to the file page and download modified Level.sav**
8. Move new modified Level.sav to original save folder.

## Prepare and Load your save files

### Desktop

No preparation needed, just browse to and open your `Level.sav` on Steam or your `container.index` on Gamepass. 

> Note: When writing your save files (triggered by *Save* button on the *File* page) a copy of your save will be exported to `backups` directory in the same directory as `PSP.exe`.

### Web & Docker

https://github.com/user-attachments/assets/b20976eb-3afc-443b-84df-527b52ca9e1c

1. **Make a copy** of your game directory, if playing local it should be located in `%localappdata%\Pal\Saved\SaveGames`, e.g.,  `C:\Users\O\AppData\Local\Pal\Saved\SaveGames`
2. Remove the backup folder and any files except the `Level.sav` file in the root dir, keep the `Players` directory and your `Level.sav`, your folder should look like this:

   ```plaintext
   C144C9F06BF64BB4978913EC33508A65
   ├── Players
   │   ├── UUID1.sav
   │   ├── UUID2.sav
   │   └── ...
   └── Level.sav
   ```

3. Create a zip file containing your save files, be sure to compress the save root directory. Your zip structure should look like this:

   ```plaintext
   C144C9F06BF64BB4978913EC33508A65.zip
   └── C144C9F06BF64BB4978913EC33508A65
       ├── Players
       │   ├── UUID1.sav
       │   ├── UUID2.sav
       │   └── ...
       └── Level.sav
   ```
4. Drop or open the zip file into/from the file page.

## Editing Pals

### One click max:

https://github.com/user-attachments/assets/774a55e9-a63f-4972-ab5f-d91f20985489

### Delete and Add:

https://github.com/user-attachments/assets/bf23ca4a-3a8a-441d-abc5-9ab7614315e1

### Clone

https://github.com/user-attachments/assets/66a47e00-8b80-4525-9dc3-09f5e086054c

## Editing Player Inventory

### Manually Editing Inventory

1. Select a player to see their inventory
   ![Select Player](./img/player-select.png)
2. Click on any item to edit its type and quantity
   ![Inventory Tab](./img/item-select.png)
3. Click the save button to save your changes
   ![Save Changes](./img/save-changes.png)
4. Head back to the file page and click the download button to download your updated save file
   ![Download Button](./img/file-download.png)

## Using Presets

Palworld Save Pal comes with a few presets to help you get started. Presets are a collection of items that you can apply to players. A list of available presets can be found [here](https://github.com/oMaN-Rod/palworld-save-pal/wiki/Presets). You can also build your own! Adding a new preset clones your existing inventory which can then be used across players and saves.

https://github.com/user-attachments/assets/d44d26ab-e04c-43e1-ae8f-3ce828b53b2e

