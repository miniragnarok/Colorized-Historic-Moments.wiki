# How to Match Textures

## Setup Instructions

1. Install the Development Tools from Steam. It can be found under tools in your library.
1. Run the Development Tools and install ModBuddy.
1. In ModBuddy, create a new project. Select _Empty Mod_.
1. In _Solution Explorer_, add a new .sql file.
1. Right-click the project in _Solution Explorer_ and select properties.
1. In the project's properties, select _In-Game Actions_
1. Add an action and make sure the Type is _UpdateDatabase_.
1. Add your newly created .sql file to the new action.
1. Right-click your project and select _Build_
1. Your mod will be installed in your documents folder. e.g. `C:\Documents\my games\Sid Meier's Civilization VI\Mods\YourModName` .
1. Open the .modinfo file in a text editor and verify the following.
1. Inside `<Properties>`, create this line: `<CompatibleVersions>1.2,2.0</CompatibleVersions>`
1. Inside `<UpdateDatabase>`, create this: `<Properties><LoadOrder>100</LoadOrder></Properties>`

## Matching Instructions

1. Load up Civ 6.
1. Verify that your mod is installed and enabled.
1. Create a game with Kupe on a Duel map.
1. After the page loads, make sure to save it.
1. Tab out of the game, then locate the .sql file you created in your documents folder (it's the same as the .modinfo file that was just edited).
1. Add the following to the .sql file.
`update MomentIllustrations set Texture = 'PM_FoundedReligion.dds' where Texture = 'Moment_CompleteTech_Classical.dds';`
1. Kupe starts the game with a historic moment. This replaces that texture with the one for founding a religion.
1. After saving the sql file, reload the Kupe save. Now you should see the replaced texture.

What's nice about this is that you can get all of the textures without having to earn the historic moment. Plus you know exactly what to name the image. In this case you would name the .dds file PM_FoundedReligion.dds.
