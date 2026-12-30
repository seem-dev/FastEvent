# What is FastEvent?

Clean Documentation on: [**https://seembuilds.gitbook.io/fastevent**](https://seembuilds.gitbook.io/fastevent)

### Utility Plugin for Events

FastEvent is a small Roblox Studio **Utility-Plugin developed by Seem** to make it faster creating **Events** instead of needing to create, move and script your Events manually by hand. FastEvent speeds this up.

### Script Generation

We all know it: We insert an Event, create folders, rename them and on top of that, we create a script, need to write all those variables just to get our target event.

This costs time and makes developing boring and you may even end up in errors.

**FastEvent also creates simple minimalistic Scripts** so you can immediately head to your actual coding. Whether it is a Module-Script, Server-Script or a Local-Script, FastEvent creates it for you:

Here is an example of Local-Script:

```luau
--!strict

local replicated = game:GetService("ReplicatedStorage")

local root_folder = replicated:WaitForChild("FastEvent")
local target_event = root_folder:WaitForChild("Events"):WaitForChild("Dinosaur")

target_event.OnClientEvent:Connect(function(): ()
	
end)
```

### Settings Saved & Easy UI

Settings are saved: If you make changes on the UI (where you can set settings) and open it the next time, you can continue adding events and scripts where you left off!

Here is a quick showcase of the UI

<figure><img src=".gitbook/assets/QuickUIShowcase.PNG" alt=""><figcaption><p>UI Showcase</p></figcaption></figure>
