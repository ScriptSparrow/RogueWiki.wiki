# Item/Talent localization

This tutorial covers item or talent localization. Localization enables defining essential attributes for items or talents, such as DisplayName, Description, FlavorText, and icons.

1. Create a **enGB.json** file inside the localization folder of your mod.

![](https://github.com/ScriptSparrow/RogueWiki/blob/main/Wiki_Images/LocGuide/FolderOverview.JPG)

2. Paste the following.

```json
{
    "strings": {
        "blank_name": {
            "Text": "text to fill"
        },
        "blank_name": {
            "Text": "text to fill"
        },
        "blank_name": {
            "Text": "text to fill"
        },
        "blank_name": {
            "Text": "text to fill"
        }
    }
}
```
`Note: While it is easy to add new strings, be aware that the last entry needs the , omitted.`

3. open the **blueprint** you want to localize inside a text editor.<br>
_This must be done inside a text editor, the Unity Editor does not display the required information we need to add localization._

4. scroll to `m_DisplayName`

5. Look for `"m_Key": "This will display a GUID"`

6. Change it to something that is appropriate for what your editing, for example:
`"m_key": "NewBoltPistol_DisplayName"`

7. Now edit the **enGB.json** file to give it an actual entry.

```json
{
	"strings": {
		"NewBoltPistol_DisplayName": {
			"Text": "New Bolt Pistol"
		}
	}
}
```

8. Done, we have now localized the DisplayName of New Bolt Pistol

## Other options
Next to the DisplayName we also have

* Description 
* FlavorText

In order to set the Description and FlavorText follow the same steps 1 to 8, but change `m_DisplayName` to `m_Description` for the description or change `m_DisplayName` to `m_FlavorText` for the flavortext. 

However it is advised to keep your text clean, so you won't get confused.
For example:

```json
{
	"strings": {
		"Grimflare_DisplayName": {
			"Text": "Grimflare"
		},
		"Grimflare_Description": {
			"Text": "This pistol deals energy damage and inflicts burning on its targets."
		},
		"Grimflare_FlavorText": {
			"Text": "Grimflare is equipped with a miniaturized plasma generator, which superheats the air around each shot, creating a radiant aura of heat. Designed for the Mechanicus, it’s devastating against unarmored foes, searing flesh and bone with each shot."
		}
	}
}
```