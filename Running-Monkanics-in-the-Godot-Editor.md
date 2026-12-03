# Running Monkanics in the Godot Editor

Unlike a single-player Godot game, Monkanics requires multiple instances in order to be playtested in the engine, as it is a multiplayer game that requires servers and multiple clients. Running the project as a standalone client will simply not work.

To do this, you'll unitize Godot's built-in run customizer. A debug feature that allows you to load multiple instances of Monkanics and specify feature tags.

## Getting to the Run Customizer

On the top-left of the engine UI, hover over/click the `Debug` button:

<img width="444" height="98" alt="image" src="https://github.com/user-attachments/assets/91029bde-5f65-43ac-bd8c-a4a6dfe4e66f" />

Then, at the very bottom of the left, click `Customize Run Instances...`

<img width="665" height="548" alt="image" src="https://github.com/user-attachments/assets/159bace0-c5eb-42a2-aa64-ac8550655bab" />

Once clicked, this window will open (This is how it looks by default):

<img width="1535" height="914" alt="image" src="https://github.com/user-attachments/assets/57bfeb0c-9706-465a-8816-9cb7bc9e671f" />

**The only features we care about here are `Enable Multiple Instances` and `Feature Tags` box next to an instance:**

<img width="475" height="71" alt="image" src="https://github.com/user-attachments/assets/9ee83034-aab6-4876-8faa-2498c94bb354" />

<img width="490" height="108" alt="image" src="https://github.com/user-attachments/assets/33fdf32c-5ced-4609-9a3f-7f07764058a6" />

## Enabling Multiple Monkanics Instances

Simply check the box next to `Enable Multiple Instances` and then set your instance count to 4.

<img width="463" height="53" alt="image" src="https://github.com/user-attachments/assets/81390a76-78e9-4a71-b468-f028b364e1bd" />

You must set it to 4 instances because you'll need the following:

1. A Lobby Server (Acts as a nexus for client created lobbies)
2. A Relay Server (Acts as a middleman that sends game packets between clients)
3. A Client Host (A client instance that hosts the lobby)
4. A Client Peer (A client instance that joins that host's lobby)



## Feature Tags and What They Do

Feature tags determine how the game file runs. Simply add them to your debug instance or game export to apply their effects.

Monkanics currently uses 3 feature tags:

1. `dedicated_server`. (Godot's built-in tag to create a dedicated server. It makes the instance headless (no window is loaded) and replaces all graphics with lightweight placeholders)
2. `lobby_server`. (Monkanics' custom tag that creates a lobby server instance)
3. `relay_server`. (Monkanics' custom tag that creates a relay server instance)

*Note: You will need to include the `dedicated_server` tag when creating a custom Monkanics server.*

All feature tags in the codebase are controlled by the `feature_manager`. Located in `res:// > main_scene > autoloads > netcode_autoloads > feature_manager`

## Your Run Customizer Should Look Exactly Like This

<img width="1382" height="271" alt="image" src="https://github.com/user-attachments/assets/618c2cfa-619e-4523-884c-d374ad30354b" />

## Conclusion

Now, you should be able to playtest Monkanics!