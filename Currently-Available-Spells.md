The currently available spells are outlined below. 

There is a compendium that includes some of the spells pre-configured called "Advanced Spell Effects - MIDI Spells".

# Animate Dead
- This spell detects tokens in range of the caster with 0 hp to convert to a zombie or skeletal minion.
- You must have a folder of actors called "ASE-Summons" which must contain the Zombie or Skeleton actors that you wish to raise.

![summon-creature-folder](https://user-images.githubusercontent.com/32877348/137201659-29796792-b71f-4a00-b266-f16897a8305e.png)
![animate-dead-settings](https://user-images.githubusercontent.com/32877348/137574620-aa562d2b-0dbb-419e-a413-0c1c98a2f85a.png)
![animate-dead-demov2](https://user-images.githubusercontent.com/32877348/137574840-67bec1e0-3c53-4a3f-9784-6e30434418a7.gif)

# Call Lightning
- The prompt to call down a bolt will only be displayed every turn for a player that cast the spell, not the GM (to avoid getting annoying having the prompt come up for both the GM and the player every turn)
- The Storm Cloud is placed as an _**Overhead**_ tile.

![call-lightning-chat-cards](https://user-images.githubusercontent.com/32877348/137196365-853ddd79-7ddd-4d5f-b045-a4a3f8bfef6c.png)
![call-lightning-dialog](https://user-images.githubusercontent.com/32877348/137193673-1a27238f-3869-48ff-b61b-c13a53ee4411.png)
![call-lightning-demo-start](https://user-images.githubusercontent.com/32877348/137196373-48868d28-e341-4c9d-83e0-71b786c7b58a.gif)
![call-lightning-demo-end](https://user-images.githubusercontent.com/32877348/137196819-f91e70d6-df57-4482-aae0-e4e65eaeb0f2.gif)

# Chain Lightning
- Select primary target before casting the spell, a prompt will be shown to select secondary targets after cast 
- The delay in animation settings page refers to the random delay between each secondary bolt and the primary bolt. Each bolt will pick a delay at random in the range specified
![chain-lightning-demo](https://user-images.githubusercontent.com/32877348/141662352-4d909331-5cd0-43e7-ab6f-4cd5624f97ab.gif)

# Chaos Bolt
- Select primary target before casting the spell, a prompt will be shown to select a secondary target if appropriate
![Chaos-Bolt-Demo-A](https://user-images.githubusercontent.com/32877348/162599099-6207b769-0cbd-4e67-b163-6c7cc1b5a70c.gif)
![Chaos-Bolt-Demo-B](https://user-images.githubusercontent.com/32877348/162599101-e8fbd2a5-3192-48e1-b6d7-c5e4700a35e9.gif)

# Darkness
- The cloud of Darkness is placed as an _**Overhead**_ tile. This tile is surrounded by walls that will automatically move with the tile when it is moved.
- The walls are updated when the Darkness tile is placed down, they will not 'drag' with the tile.
- The Darkness tile can be attached to tokens using token-attacher to allow it to move with a player
- If the tile is not automatically removed with concentration for some reason, then deleting the _**Overhead**_ tile will delete the walls alongside the tile itself for easy cleanup.
![darkness-demo](https://user-images.githubusercontent.com/32877348/137188001-c6e00842-38d4-4f99-af21-38a5744c24e9.gif)

# Detect Magic (DEPRECATED - CURRENTLY SUPPORTED BUT WILL BE REMOVED. SEE DETECT STUFF BELOW)
- For something to be detected as magical and display a rune, a "magical" tag as well as a "school" tag must be set at minimum. 
- An extra "color" tag can be set to control what color rune to display on the object as shown below.
- The rune will be displayed only for the caster, and only for as long as the caster remains within range of the object.
![detect-magic-tile-settings](https://user-images.githubusercontent.com/32877348/137861967-c3381ed3-7da6-45f0-b4d6-ea2c9017068a.png)
![detect-magic-setup-demo](https://user-images.githubusercontent.com/32877348/137185627-3dbab25d-cc80-408e-ad6a-645e87b6d80f.gif)

# Detect Stuff
- A general purpose 'Detect Magic' style spell
- For something to be detected and display an effect, a "ase-detect" tag must be set along side any other relevant tags (using Tagger)
- There are presets available for "Detect Magic", "Detect Good and Evil", and "Detect Poison and Disease". 
- For "Detect Magic", any spell school can be used as a tag as well as a color tag to control what color rune will be displayed
- For "Detect Evil and Good", the relevant tags are "evil" and "good"
- For "Detect Poison and Disease", the relevant tags are "poison" and "disease"
- Animations for both "Detect Evil and Good" as well as "Detect Poison and Disease" can be set in the "Animations Settings" tab. 
- Custom tags and their corresponding effects can be defined in the settings. 
- For Custom tags, the effect field MUST contain a JB2A Sequencer DB path. These tags will be used if the "Detect Type" is set to "Custom"

![detect-stuff-screen-A](https://user-images.githubusercontent.com/32877348/162688616-1f7aa008-6d3c-49d1-99fd-e983f943eab6.png)
![detect-stuff-screen-B](https://user-images.githubusercontent.com/32877348/162688619-42bedf0b-dada-43d6-94e4-628455dfe46b.png)
![detect-stuff-demo-A](https://user-images.githubusercontent.com/32877348/162688599-efcc82ef-6994-4c4b-921f-efdbcb291dd6.gif)
![detect-stuff-demo-B](https://user-images.githubusercontent.com/32877348/162688610-07e1ac5c-e1a2-44bc-9d39-7f8ac66bc1d1.gif)

# Eldritch Blast
- The caster will enter a special 'Targeting' mode as long as the target selection dialog is open.
- In Targeting mode, left-click on a token to assign a beam to it. 
- alt+left-click to add beam with advantage, ctrl+left-click to add it with disadvantage
- Right-click on a token, or click the '-' button next to it in the dialog to remove a beam
- Click 'Done' to launch all beams at the assigned targets

![eldritch-blast-settings](https://user-images.githubusercontent.com/32877348/139912261-cd60249f-cb11-4a4b-9526-c723a6128cc4.png)
![eldritch-blast-demo-A](https://user-images.githubusercontent.com/32877348/139937818-a08a01f8-e0fa-4d40-a5a5-90fca88c1492.gif)
![eldritch-blast-demo-B](https://user-images.githubusercontent.com/32877348/139937841-d2516dfd-e698-469d-b0a1-a3f5a4823732.gif)

# Fog Cloud
- "Number of Walls" refers to how many walls to surround the cloud with **_per spell level_**. This means that with a value of 12, the spell will place 12 walls surrounding the fog cloud at level 1, 24 at level 2 etc...
- The cloud is placed as an _**Overhead**_ tile. This tile is surrounded by walls that will automatically move with the tile when it is moved.
- If the tile is not automatically removed with concentration for some reason, then deleting the _**Overhead**_ tile will delete the walls alongside the tile itself for easy cleanup.

![fogwall-dialog](https://user-images.githubusercontent.com/32877348/137188711-dab92f9e-e6da-4563-a77a-cbbbbbbb6624.png)
![fogwall-demo](https://user-images.githubusercontent.com/32877348/137189518-fbc8a6c7-a766-49cf-83cd-702562b3a8bd.gif)

# Magic Missile
- The caster will enter a special 'Targeting' mode as long as the target selection dialog is open.
- In Targeting mode, left-click on a token to assign a dart to it. 
- alt+left-click to add dart with advantage, ctrl+left-click to add it with disadvantage
- Right-click on a token, or click the '-' button next to it in the dialog to remove a dart 
- Click 'Done' to launch all darts at the assigned targets

![magic-missile-settings](https://user-images.githubusercontent.com/32877348/139938416-7609bf1e-afbd-46c6-9e56-989d9805f9b9.png)
![magic-missile-demo](https://user-images.githubusercontent.com/32877348/139938457-0a17fa3c-e7ac-4933-af34-f42b23afe8ec.gif)

# Mirror Image
- Creates 3 mirror images that stick to the caster
- While any of the images remain (and MIDI-QOL is enabled), any melee or ranged weapon/spell attack made against the caster will be automatically redirected to the image according the mirror image roll (also rolled automatically)
- Images can be removed manually via the Sequencer Effect Player
![Mirror-Image-demo-A](https://user-images.githubusercontent.com/32877348/142117910-c4370ecf-65fd-4a0d-b0c0-27a96ab009ab.gif)
![Mirror-Image-Demo-B](https://user-images.githubusercontent.com/32877348/142118145-9c3edf81-fa9d-4d42-b5e1-cf54f73d486d.gif)

# Moonbeam
- Adds an 'At-Will' spell to the caster's spellbook called "Move Moonbeam" that can be used to move the beam.
- If a 'Loop' Sound is set in the settings, the sound will follow the beam
- The beam will automatically roll saving throws and damage when a token enters its space for the first time until it has a turn again, or if it starts its turn in its space

![moonbeam-demo-A](https://user-images.githubusercontent.com/32877348/141222108-22b65e77-a465-405e-85d5-c4c951086a8a.gif)
![moonbeam-demo-B](https://user-images.githubusercontent.com/32877348/141222121-511e9f20-d16a-4558-942b-353dbc844703.gif)
![moonbeam-demo-C](https://user-images.githubusercontent.com/32877348/141222097-d38e3b7d-52f9-4531-8347-324ee9068399.gif)

# Scorching Ray
- The caster will enter a special 'Targeting' mode as long as the target selection dialog is open.
- In Targeting mode, left-click on a token to assign a ray to it. 
- alt+left-click to add ray with advantage, ctrl+left-click to add it with disadvantage
- Right-click on a token, or click the '-' button next to it in the dialog to remove a ray
- Click 'Done' to launch all rays at the assigned targets

![scorching-ray-settings](https://user-images.githubusercontent.com/32877348/139938967-c9085924-84cd-438f-8d60-3977d4e437c5.png)
![scorching-ray-demo](https://user-images.githubusercontent.com/32877348/139939004-1d55e877-89a7-486b-bdd8-c0660a3cfe15.gif)

# Spiritual Weapon
- There must be an actor in your actors directory called "Spiritual Weapon".

![spiritual-weapon-actor-abilites](https://user-images.githubusercontent.com/32877348/137159698-2050736b-5a47-4b43-af8a-8450638a0ed8.png)
![spiritual-weapon-demo-summon](https://user-images.githubusercontent.com/32877348/137200923-e8d35afe-3d45-4975-8e3b-d1a95392ef38.gif)
![spiritual-weapon-demo-attack](https://user-images.githubusercontent.com/32877348/137200944-da12c9d6-8e34-4a40-a945-1db1da42e1b6.gif)

# Steel Wind Strike
![sws-dialog](https://user-images.githubusercontent.com/32877348/137190366-ddd41459-7bb1-47c2-b29c-e8b67b45a597.png)
![sws-demo](https://user-images.githubusercontent.com/32877348/137191296-88113589-a903-46bb-bb72-03b781f8a4b2.gif)

# Summon Anything
- Any spell with "Summon" in the name is eligible.
- You must have a folder of actors called "ASE-Summons" which must contain the actors that you wish to use for the summons.
- What can be summoned is set in the ASE settings for the spell.
- When the spell is cast, a prompt will be displayed with the types defined previously.
- OPTIONAL: A 'Use Tasha's Scaling' option is available to scale HP, AC, Attack and Damage bonuses with spell level
    *  The specific bonus is auto-matched with the Tasha's summon spell names
    *  The AC bonus is applied as an 'Active Effect' on the summoned actor
    *  The attack and damage bonuses are applied as universal bonuses on the summoned actor

![summon-creature-settings](https://user-images.githubusercontent.com/32877348/137860669-6949b85e-b36a-48d2-8461-7a130a43a0cb.png)
![summon-creature-folder](https://user-images.githubusercontent.com/32877348/137201659-29796792-b71f-4a00-b266-f16897a8305e.png)
- Example Actor setup provided by MrPotatoZed
![beastial-spirit-actor-example](https://user-images.githubusercontent.com/32877348/138179600-a147b8da-3b40-454e-8d43-fa5121fcfa5f.png)
![summon-creature-demo](https://user-images.githubusercontent.com/32877348/137860726-30ceb7f7-c222-455c-bd12-71a912c2bf9e.gif)

# Thunder Step
![thunder-step](https://user-images.githubusercontent.com/32877348/137192646-fc4d788f-70c6-4a95-a67b-b7754679c98f.gif)

# Vampiric Touch
- Adds an 'At-Will' spell to the caster's sheet called "Vampiric Touch (Attack)" that can be used to activate the effect on each turn.
- With MIDI enabled HP will be restored automatically. 

![vampiric-touch-settings](https://user-images.githubusercontent.com/32877348/138579468-cdd27e6d-2e47-4562-ad74-edc4115a4c1b.png)
![vampiric-touch-demo](https://user-images.githubusercontent.com/32877348/138579473-f5dcefd9-4a90-4108-ab53-f8dfa0a2a940.gif)

# Vicious Mockery
- Most effect text settings can be controlled from the settings

![vMockery-Screen-A](https://user-images.githubusercontent.com/32877348/163518294-62de88b2-05e8-43af-a78e-005b0f724125.png)
![vMockery-Screen-B](https://user-images.githubusercontent.com/32877348/163518295-122dd793-4664-4831-8377-81a004a35b02.png)
![vMockery-demo-b](https://user-images.githubusercontent.com/32877348/163518291-1d5820cd-12ea-4206-8c44-b8ae2d493eb6.gif)

# Witch Bolt
- The continuous stream will break and the spell will end if the caster and target are more than 30ft away.
- Each turn, _**only**_ the owner of the caster will get a prompt to activate the witch bolt. This will be the GM for NPC tokens, and _**only**_ players for player owned tokens.

![witch-bolt-settings](https://user-images.githubusercontent.com/32877348/138226734-db20cacb-b996-47f6-9bb3-f9521ecd24d5.png)
![witch-bolt-demo-a](https://user-images.githubusercontent.com/32877348/138227063-f86d210f-89c4-4fd1-8e9e-80470326529d.gif)
![witch-bolt-demo-B](https://user-images.githubusercontent.com/32877348/138227096-61f97c52-1e5f-4af4-a9cc-275b6181e405.gif)

# Walls (Wall of Fire/Wall of Force)
- Currently only Wall of Fire and Wall of Force are available, though others will be added.
- Select which wall spell to use in the settings
- There are template override settings in the module settings that apply to the templates set by these spells
## Wall of Force: 
 - When placing panels, move the mouse around to see the eligible spots you can place the next panel at.
 - Walls will be added automatically to vertical panels and the dome/sphere shape
## Wall of Fire:
- Caster will be prompted to select a side of the wall to do damage at end of turn
- IF MIDI IS ENABLED: damage will be done automatically if the conditions for the Wall of Fire are met (Touching the wall (moving onto it, or through it) or being in range on the correct side when ending a turn)

![wallSpell-fire-settings](https://user-images.githubusercontent.com/32877348/163764313-6bb0b6e4-a9c9-4ffd-8b1b-32985bd7cb25.png)
![wallSpell-force-settings](https://user-images.githubusercontent.com/32877348/163764315-408f43d3-e2d2-4116-9ab7-4b9213817582.png)
![wallSpell-fire-ring-outside-demo](https://user-images.githubusercontent.com/32877348/163764310-e3fa9c52-1a11-4b30-99bf-6c6d7c8eee50.gif)
![wallSpell-fire-ring-inside-demo](https://user-images.githubusercontent.com/32877348/163764298-fa6082fb-96fb-49fa-ad12-dcb1e06518ab.gif)
![wallSpell-fire-horizontal-line-demo](https://user-images.githubusercontent.com/32877348/163765019-46b51f25-63da-4698-a5f9-95c8be0a8259.gif)
![wallSpell-fire-diagonal-line-demo](https://user-images.githubusercontent.com/32877348/163764283-55d9d4c9-3a79-4ecd-9abe-a4b140e69482.gif)

# Wall of Force (DEPRECATED - CURRENTLY SUPPORTED BUT WILL BE REMOVED. SEE WALLS ABOVE)
- There are options for premade shapes, as well as manual placement.
- When placing the panels manually, move the mouse around to see the eligible spots you can place the next panel at.
- There are template override settings in the module settings that apply to the templates set by this spell

![WoF_Settings](https://user-images.githubusercontent.com/32877348/151714356-d51f36e8-adc8-49a3-bc57-3b780dc6661d.png)
![image](https://user-images.githubusercontent.com/32877348/151714425-2753fe45-814a-407e-9c32-e343da35778e.png)
![Wall-of-Force-Demo-A](https://user-images.githubusercontent.com/32877348/151714304-7dbda34a-875e-4896-a876-92d22b5f439b.gif)
![Wall-of-Force-Demo-B](https://user-images.githubusercontent.com/32877348/151714360-7656a4bc-fcbf-4c81-8d8b-b98b2f532a03.gif)
