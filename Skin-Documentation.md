# DeckSkinsLite - Skin Documentation

The following is an in-depth explanation for how to make a .lua file for a DeckSkinsLite skin, meant for beginners to Balatro modding and/or LUA code. If you're already familiar with either of these, then you likely don't need to read this.



## File Creation
The first thing you're going to do when making any skin for DeckSkinsLite is create a .lua file in the /skins/ folder of the mod. You can name the file anything, just try to make sure it's unique so other modders aren't likely to make a skin with the same name.

Once you've created your .lua file, open it with your preferred text editor or IDE. To start off, every skin lua has this structure to it:

    local skin = {}
    return skin
This basic structure is required for every skin made with DeckSkinsLite. It must start with a declaration of a table called skin, and after the table, a return statement must be written that returns the skin variable. Without these, the main code of DeckSkinsLite will not be able to read your skin properly.
## Table Details

Once the structure has been created, it's time to put some values in the table. The values can be in any order, so long as the formatting is correct and can be read by the code. Only two values are technically required. All other values are optional, but will enhance the customization of your skin, allowing you to do a lot more with it.
### Values:
 - **texture** ***(REQUIRED)*** - This value should be the name of your skin's texture file that goes along with your skin. The value should be the name of the file, followed by the file extension, wrapped in quotes. (Ex: `texture = "example.png"`) If it is not wrapped in quotes and does not end with the file extension, DeckSkinsLite will not be able to read this properly. This file should have two versions that are both placed in the assets folder under the /1x/ and /2x/ folders respectively. These files should be identical in everything but scale. The file in /1x/ is the raw, small pixel art, while the file in /2x/ is the same, but scaled up to 2 times its original size, using nearest neighbor upscaling. Balatro requires this for every texture.
 - **suit** ***(REQUIRED)*** - This value should be the starting letter or full name of the suit that this skin is made for, wrapped in quotes. This value is not case sensitive, it can be something like "c", "C", "Clubs" or "clubs", and DeckSkinsLite will still be able to process it. Like the texture value, the code expects this to be a string, so make sure it is wrapped in quotes (Ex: `suit = "clubs"`). If your skin texture contains all suits, you can set the value to "*", "all", or "a" to specify this. If your skin is made for all suits though, make sure the spritesheet matches the formatting of the base game's spritesheet. From top to bottom, the rows should go in the order of Hearts, Clubs, Diamonds, and then Spades, and the card rows should be in ascending order starting from 2 and ending at Ace. For an example of this formatting, see `exampleFT.png` in the examples folder.
 - **highContrastTexture** - If you want to specify an alternate texture for the game to use when the High Contrast Colors setting is turned on, you can specify an alternate texture's name in the highContrastTexture value. Just like the texture value, this also accepts strings of text containing the file name of a texture, with the file extension. 
If this value is not specified, then the texture specified in the texture value will be used for the high contrast setting.
 - **cards (not compatible with suit set to all suits, [ suit = 'all' or 'a' or '*' ])** - If your skin texture spritesheet contains only some cards and/or your spritesheet is in a different order that isn't 2-Ace (ascending order starting from 2, and ending at Ace), then you need to specify this value, or else your skin will not work properly. The value of cards should always be a listed table of cards in the order that they appear in your texture, from left to right. For example, if your skin contains only the Jack, Queen, King, and Ace, then you should specify cards like this:
	```
	cards = {'Jack', 'Queen', 'King', 'Ace'}
	```
	**ALWAYS REMEMBER TO ADD COMMAS IN BETWEEN ENTRIES, AND WRAP YOUR STRINGS IN QUOTES!** 

	Just like the suit values, individual cards in the list are not case sensitive, and can be also be recognized by just their first letter, meaning you can also format your cards value like this:
	```
	cards = {'J', 'Q', 'K', 'A'}
	```
 - **id** - If you want to specify an ID that differs from the file name of your skin .lua file, you can specify it with the id value, just make sure it's wrapped in quotes (Ex: `id = "my_skin"`). 
 If this value is not included in the table, the file name of the .lua file will be used as the skin's ID.
 - **priority** - If you want to make sure your skin is always placed immediately after the official Balatro collabs, or if you want to make sure it's always last in the list, you can specify a number as your priority value. By default, if the skin doesn't specify a priority value, they will be assigned with the value 1000, and knowing this, you can set a value below or above that to determine your skin's placement in the selection menu. The lower your priority number, the higher your chances of it being at the front of the selection after the official options, depending on what other skins you have, and vice versa.
 The priority value should be a number, meaning it is not a string and should not be wrapped in quotes. Despite this though, you can still specify a number in a string by wrapping your number in quotes. This is pointless, but you can do it, and the code will attempt to convert the string to a number. If it can't, then it will default to the normal value of 1000.
 - **name** - If you want to specify a name that will show in-game when selecting your skin, you can specify 1 or more names with the name value. If you want the same name to display no matter what language setting is chosen in Balatro, you can specify your name in a string 
```(Ex: `name = "My Skin!"`) ```
 If you want to add different names depending on the chosen language, you can do it by setting the name value to a table, with different names corresponding to the key values of the different languages supported by Balatro's localizations. The formatting must be a proper table, but you don't need to add every langauge, just the ones you want to have localized names for. 
 
	 **AGAIN, ALWAYS REMEMBER TO HAVE COMMAS AFTER AN ENTRY IN A TABLE IF THERE IS ANOTHER ENTRY AFTER IT!**
	 
	The following example shows the proper formatting for a table, and it also uses every language that Balatro supports as of November 2024, so you can see what keys are used for different languages: 
	 ```
	 name = {
	['en-us'] = "My Skin... in English!",       -- English
	['de'] = "Meine Haut... auf Deutsch!",      -- German / Deutsch
	['es_419'] = "Mi piel... ¡en español!",     -- Spanish (Mexico) / Español (México)
	['es_ES'] = "Mi piel... ¡en español!",      -- Spanish (Spain) / Español (España)
	['fr'] = "Ma peau... en français !",        -- French / Français
	['id'] = "Kulitku... di Indonesia!",        -- Indonesian / Bahasa Indonesia
	['it'] = "La mia pelle... in italiano!",    -- Italian / Italiano
	['ja'] = "私の肌...日本語で",                 -- Japanese / 日本語
	['ko'] = "내 피부... 한국어로!",              -- Korean / 한국어
	['nl'] = "Mijn huid... in het Nederlands!", -- Dutch / Nederlands
	['pl'] = "Moja skóra... po polsku!",        -- Polish / Polski
	['pt_BR'] = "Minha pele... em português!",  -- Portugese (Brazilian) / Português
	['ru'] = "Моя кожа... на русском!",         -- Russian / Русский
	['zh_CN'] = "我的皮肤...... 中文",            -- Simplified Chinese / 简体中文
	['zh_TW'] = "我的皮膚... 中文"                -- Traditional Chinese / 繁體中文
	}
	```
	If the name value is not specified, then the ID of the skin will be used instead. The ID of the skin will also be used for any languages not specified if the name value is set to a table.
 - ***(EXPERIMENTAL VALUES SOON TO HAVE DOCUMENTATION, FOR NOW THEY DON'T. YOU CAN FIND THEM IN THE CODE IF YOU'RE CURIOUS THOUGH BUT THEY AREN'T STABLE)***

## Conclusion

And that's all the values explained! Now that you know what each value is, what it does, and how to format it, all that's left is to add them to your skin's table in the .lua file! Once again, always remember to wrap strings of text in quotes, and put commas before a new value in the table. Once you've filled out your table, your skin file should look a bit like this:
```
local skin = {
	name = {  
		["en-us"] = "My Custom Skin!"  
	},    
	suit = "*",  
	texture = "myCustomSkin_lc.png",
	highContrastTexture = "myCustomSkin_hc.png"
}

return skin
```
Depending on which values you chose to include, your skin table will obviously look different, but as long as you have the textures, specified the values, and remember the rules of the formatting, your skin should load in game with ease!

