Special keys are configured in the following format:

```json
{
	"data": [
		{
			"id": "copy",
			"name": "COPY",
			"keys": [
				"VK_LCONTROL",
				"VK_C"
			]
		},
		{
			"id": "paste",
			"name": "PASTE",
			"keys": [
				"VK_LCONTROL",
				"VK_V"
			]
		}
	]
}
```

Fields explaination:

- **id**: Mandatory, must be unique
- **name**: Mandatory, for showing the on the menu/OSK
- **keys**: Mandatory, keys to be send in combination

**Note**: Indents need to be typed in `tab`s, not spaces.

Key combinations will be executed in order, key codes are written in Windows [Virtual-Key Codes](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes) in their HEX form or in "VK_*" string format.

The above example translates into real world:

Back menu:

<image src="https://github.com/user-attachments/assets/45b3fd88-1d1d-4e39-b2f8-c3dd2f7d315e" width="600"/>

On screen special keys:

![image](https://github.com/user-attachments/assets/b6e1d9bb-90ad-44b8-92b5-fd5e50bfbc33)

If you don't know how to edit them manually, you can simply ask ChatGPT to add keys fitting your need by providing the above example to it.

After you have modified the key list, you need to save it into a JSON(.json) file, then import them using `Import Custom Keys` option in Artemis's settings.
