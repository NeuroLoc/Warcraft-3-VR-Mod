# Changelog

The mod uses three-part version numbers: the middle number grows with new features, the last one with small fixes.

## [v1.1.0] — 2027-01-02

<!-- change-id: WC3VR-BASE-319 -->
- Reassigned Action button 1 and Action button 2 now work on the interface and in menus too, not only on the map. The trigger of the dominant hand always clicks the interface.

<!-- change-id: WC3VR-BASE-318 -->
- VR Options → Controls now has an "Add a unit to the group" row, so this combination can be changed. Combinations with a trigger or grip assigned to Attack no longer give the order at once. Both grips together cannot be assigned, as they move the interface blocks.

<!-- change-id: WC3VR-BASE-317 -->
- If you assign a combination that is already in use in VR Options → Controls, a window shows which action uses it and asks whether you really want to reassign it.

<!-- change-id: WC3VR-BASE-316 -->
- The "?" button on the right below the top bar opens the controls help: every button and combination with an explanation. If you change buttons in VR Options, the help shows the new ones.

<!-- change-id: WC3VR-BASE-315 -->
- You can save up to four squads: A, B, X and Y. Their cells are below the top bar, to the right of the clock. Hold the off-hand grip and double-press A, B, X or Y, or click a cell, to save the selected units and later select them wherever they are. Dead units leave the squad. To clear a squad, hold the trigger on its cell for 3 seconds. The buttons can be changed in VR Options → Controls.

<!-- change-id: WC3VR-BASE-314 -->
- Heroes in the selected squad panel now follow the same order as the hero row below the top bar.

<!-- change-id: WC3VR-BASE-313 -->
- The right edge of letters in menus, panels and tooltips on the map is no longer cut off, so "O" is round again.

<!-- change-id: WC3VR-BASE-312 -->
- After you change the sky in VR Options, the old clouds leave and the new ones appear within a few seconds.

<!-- change-id: WC3VR-BASE-311 -->
- In VR Options → Comfort the sky on the map changes as soon as you pick it, before saving. Cancel brings back the previous one.

<!-- change-id: WC3VR-BASE-310 -->
- A hero can be added to the group or removed from it by the icon below the top bar. By default, hold the grip of the other hand and click the icon with the trigger.

<!-- change-id: WC3VR-BASE-309 -->
- A quick double press of A, B, X or Y selects your first, second, third or fourth hero. If the hero is already in the selected group, it switches to that hero and keeps the group. Double presses can be assigned to other actions too: VR Options → Controls.

<!-- change-id: WC3VR-BASE-308 -->
- Two more skies in VR Options → Comfort: Day sky, light at any time of day, and Outland sky on any map. Dynamic sky is now first in the list.

<!-- change-id: WC3VR-BASE-307 -->
- The launcher shows whether a new version of the mod is out: on start it asks GitHub for the latest version number. If there is a newer one, click the line to open the download page. The launcher downloads nothing by itself, and the check can be turned off in its settings.

<!-- change-id: WC3VR-BASE-306 -->
- In full VR cutscenes the horizon is now always level and low camera angles are right in front of you, so you no longer have to look down to see the scene.

<!-- change-id: WC3VR-BASE-303 -->
- Outland maps now have their own sky in Dynamic Sky: dark space with elongated nebulae, a distant ringed planet and drifting planet shards.

<!-- change-id: WC3VR-BASE-304 -->
- Whole areas, fire and objects no longer vanish on Outland maps.

<!-- change-id: WC3VR-BASE-301 -->
- Black spikes no longer pop in and out of the darkness against explored land in the distance while flying.

<!-- change-id: WC3VR-BASE-302 -->
- The fully revealed map no longer flashes just before a cutscene: the previous view fades out exactly as it was.

<!-- change-id: WC3VR-BASE-300 -->
- Distant unexplored hills no longer let the land behind them show through, and far explored slopes no longer hang in the sky.

<!-- change-id: WC3VR-BASE-299 -->
- Water, surf and building lights no longer flash under the black fog of war right after a cutscene.

<!-- change-id: WC3VR-BASE-298 -->
- With “Dynamic sky”, a few white clouds of different shapes drift by on clear days, some stretched by the wind. They build up from dawn, thin out towards evening and leave the night sky clear. Every map gets its own cloud pattern.

<!-- change-id: WC3VR-BASE-286 -->
- The pointer dot and ray are now blue by default to match the Human controllers. Colours you have already chosen stay the same.

<!-- change-id: WC3VR-BASE-294 -->
- The controller beam and the dot at its end no longer appear doubled on the map while turning.

<!-- change-id: WC3VR-BASE-290 -->
- Turning and flying over large maps is smoother: the scene is now prepared on a separate CPU core and no longer holds up the headset image.

<!-- change-id: WC3VR-BASE-289 -->
- Resetting the view now fades to black, changes the view in full darkness and fades back in.

<!-- change-id: WC3VR-BASE-281 -->
- The caption below the screen is no longer shown during cinematics.

<!-- change-id: WC3VR-BASE-280 -->
- New “Dynamic sky” option: bright by day, starry at night, with sunrises and sunsets, cloudy in rain and snow; the other sky types now always match their names. Clouds are sharper and cover the whole map, the sun and moon are smaller, nebulae are smaller and rarer, and shooting stars also appear on maps.

<!-- change-id: WC3VR-BASE-279 -->
- Water no longer flickers after restarting a map.

<!-- change-id: WC3VR-BASE-275 -->
- Rain and snow clouds are now distant and volumetric; they drift slowly, change shape and stay put while you fly over the map. The sun and moon look farther away, nebulae are barely visible, and the menu sky leaves a dark band above the floor.

<!-- change-id: WC3VR-BASE-274 -->
- The headset picture no longer freezes when you look at a completely unexplored part of the map.

<!-- change-id: WC3VR-BASE-273 -->
- Snow and rain no longer fall over unexplored black areas, and objects hidden there no longer flash during fast flight.

<!-- change-id: WC3VR-BASE-277 -->
- The pointer dot and the button it presses no longer drift apart when the display mode changes during play and the game window is smaller than the screen.

<!-- change-id: WC3VR-BASE-272 -->
- Rain and snow now bring drifting volumetric clouds, with the sun, moon and stars showing through. Choose “Starry sky with clouds” in VR Options to have clouds all the time.

<!-- change-id: WC3VR-BASE-271 -->
- The main menu is now surrounded by a living starry sky with faint nebulae and the occasional shooting star. The sun button above the menu screen turns it off. The starry sky on maps has the same look.

<!-- change-id: WC3VR-BASE-270 -->
- Resetting the view with the headset button no longer shows the world filling in: the old view switches to the complete new one at once.

<!-- change-id: WC3VR-BASE-269 -->
- Large maps run smoother still: fog of war, the model queue and internal checks now take far less of the game's time.

<!-- change-id: WC3VR-BASE-268 -->
- Shorter hitch on sharp camera cuts in cutscenes, most noticeable on large maps.

<!-- change-id: WC3VR-BASE-267 -->
- Map messages no longer linger after you leave the map, neither on the score screen nor in the main menu.

<!-- change-id: WC3VR-BASE-266 -->
- Interface fragments no longer flash right before the Victory window appears.

<!-- change-id: WC3VR-BASE-265 -->
- In on-screen cutscenes the frame, portraits and subtitles no longer vanish when the game hitches, for example on a camera cut.

<!-- change-id: WC3VR-BASE-264 -->
- Large maps and busy scenes run noticeably smoother: the mod no longer prepares the monitor-window world image that is hidden behind the headset view.

## [v1.0.1] — 2026-12-27

<!-- change-id: WC3VR-BASE-263 -->
- A 3D "Warcraft III VR Mod" emblem now appears above the menu screen in VR: the letters float in front of the background and the side banners sway gently.

<!-- change-id: WC3VR-BASE-262 -->
- The game's own logo is hidden in VR in the main menu and on the campaign screen, since the mod emblem is already shown above the screen.

<!-- change-id: WC3VR-BASE-261 -->

## [v1.0.0] — 2026-12-25

The first release: classic Warcraft III Legacy 1.29.2 in VR.

- Reign of Chaos and The Frozen Throne campaigns and battles against the computer in stereoscopic 3D, with free head movement.
- Select troops, give orders, aim attacks and use abilities with VR controllers. Almost every action can be reassigned.
- Controllers in the style of all four races, chosen automatically by the race you play, with a preview.
- The interface is made of separate blocks around you that can be moved and resized.
- Starry sky with the sun and the moon following the game clock.
- Cutscenes on a screen with real depth or in full VR.
- VR Options right in the game, in English and Russian.
- An installer that finds the game, keeps your settings and removes the mod cleanly.

Known limitation: the frame rate drops on large open maps, especially without full fog of war.

### Development history before the first release

<!-- change-id: WC3VR-BASE-260 -->
- The mod version is now shown in the titles of the installer and the launcher and below the screen in VR.

<!-- change-id: WC3VR-BASE-259 -->
- Controller preview: a magnifying glass button next to each controller list opens a window with the chosen controller, and the dominant-hand stick turns it. Works in the main menu and during a game.

<!-- change-id: WC3VR-BASE-258 -->
- You can now choose your controllers in VR Options → Comfort, separately for the main menu and for the game: standard, human, orc, undead or night elf. By default the game uses the controllers of your race, both in campaigns and in battles. The change is instant, even during a game.

<!-- change-id: WC3VR-BASE-257 -->
- During cutscenes on the flat screen the controllers stay in your hands, and there is a "Skip" button below the screen.

<!-- change-id: WC3VR-BASE-256 -->
- Added night elf-style VR controllers: carved wood, green vines with green and purple leaves, forged silver, two aquamarines and an amethyst. Controllers for all four races are now ready; automatic selection by the player's race is in progress.

<!-- change-id: WC3VR-BASE-255 -->
- Added undead-style VR controllers: bone and black wrought iron, a skull on the shield, a spine with ribs along the handle and a dark emerald button. The green glow on the handle and the eyes of the skull shine softly. Night elf controllers are in progress.

<!-- change-id: WC3VR-BASE-254 -->
- Orc controllers have a new thumbstick cap: rounded, with small even dimples, the same as on the human controllers.

<!-- change-id: WC3VR-BASE-253 -->
- Added human-style VR controllers: matte steel with gold trim and rivets, blue leather with gold stitching, a lion shield and a sapphire button. Undead and night elf controllers are in progress.

<!-- change-id: WC3VR-BASE-252 -->
- Controllers in the headset now sit where the real ones are: they used to float a few centimetres in front of your hands and passed through each other when brought together.

<!-- change-id: WC3VR-BASE-251 -->
- Added orc-style VR controllers: wood, forged clamps, leather wrapping, a shield with tusks and a ruby button. This is the first of four races; human, undead and night elf controllers are in progress.

<!-- change-id: WC3VR-BASE-250 -->
- When removing the mod you can now keep your settings: buttons, colours and panel layout return the next time you install it. Also fixed a false "access denied" message during installation while an antivirus was scanning the installer.

<!-- change-id: WC3VR-BASE-249 -->
- Added an installer: it finds the game by itself, keeps your settings when updating, warns about an unsupported game version and can be removed from the Windows app list. The mod emblem now replaces the text title in the launcher.

<!-- change-id: WC3VR-BASE-248 -->
- Added a button that hides and shows the in-game interface: hold Y by default, reassignable in VR Options.

<!-- change-id: WC3VR-BASE-247 -->
- Fixed character portraits that stayed flat, such as the Blademaster and Furion.

<!-- change-id: WC3VR-BASE-246 -->
- The game window on the monitor now also shows the VR interface, controllers and rays, so it can be used for recording.

<!-- change-id: WC3VR-BASE-245 -->
- Fixed the interface doubling in SteamVR when moving your head.

<!-- change-id: WC3VR-BASE-244 -->
- VR now starts with any resolution set in the launcher and also when "Open VR in a window" is turned off.

<!-- change-id: WC3VR-BASE-243 -->
- Maximizing or resizing the game window no longer switches the headset to a flat screen.

<!-- change-id: WC3VR-BASE-242 -->
- The mod now also works when the game is in a write-protected folder such as Program Files. The launcher asks Windows for permission once, and only when it is needed; settings and logs stay in the WC3VR folder.

<!-- change-id: WC3VR-BASE-241 -->
- The launcher now prepares the pointers and tooltips from the game files by itself. No additional programs are needed.

<!-- change-id: WC3VR-BASE-240 -->
- Fixed an occasional error message in the launcher when the game closes.

<!-- change-id: WC3VR-BASE-239 -->
- The picture in the headset no longer disappears after the game window is minimized and restored.

<!-- change-id: WC3VR-BASE-238 -->
- The sun has a new look with moving flames, and the moon has a brighter glow.

<!-- change-id: WC3VR-BASE-237 -->
- Fixed the first launch from a new folder, when the game could start without VR.

<!-- change-id: WC3VR-BASE-236 -->
- Logs are now short by default. The launcher settings have a detailed log option and a button that collects logs for sending.

<!-- change-id: WC3VR-BASE-235 -->
- Cutscenes now play on the screen by default. Full VR cutscenes can be turned on in VR Options, Comfort.

<!-- change-id: WC3VR-BASE-234 -->
- Resetting the view during a cutscene on the screen now places the screen straight in front of you.

<!-- change-id: WC3VR-BASE-233 -->
- Cutscenes on the screen now play above the same grid floor as the main menu and loading screens instead of in complete darkness.

<!-- change-id: WC3VR-BASE-232 -->
- Portraits in cutscenes on the screen are now three-dimensional, like the scene itself.

<!-- change-id: WC3VR-BASE-231 -->
- The sticks no longer move the camera during cutscenes played on the screen. In full VR cutscenes they work as before.

<!-- change-id: WC3VR-BASE-230 -->
- In cutscenes played on the screen, objects very close to the camera no longer stick out towards the viewer.

<!-- change-id: WC3VR-BASE-229 -->
- Fixed portraits falling apart in cutscenes played on the screen.

<!-- change-id: WC3VR-BASE-228 -->
- Added the "Cutscenes in full VR" option in VR Options, Comfort, on by default. When it is off, map cutscenes play on a still screen in front of you, as in the flat game, with subtitles and portraits, while the scene keeps its depth.

<!-- change-id: WC3VR-BASE-227 -->
- The lower edge of the minimap frame is now even for all races.

<!-- change-id: WC3VR-BASE-226 -->
- The stars now end slightly above the horizon.

<!-- change-id: WC3VR-BASE-225 -->
- Removed the extra strip of stone under the minimap frame for the Human race.

<!-- change-id: WC3VR-BASE-224 -->
- Minimap signals are now fully visible over the fog of war and extend beyond the minimap frame.

<!-- change-id: WC3VR-BASE-223 -->
- The game's glove cursor no longer flashes when switching screens in the main menu.

<!-- change-id: WC3VR-BASE-222 -->
- Moving interface elements during the game is now off by default. You can turn it on in VR Options, Comfort.

<!-- change-id: WC3VR-BASE-221 -->
- Added a starry sky over the maps: dim stars that twinkle now and then, with the sun and the moon moving with the game clock. Cutscenes show the game's own sky. In dungeons the sky is black. You can switch to a black sky in VR Options, Comfort.

<!-- change-id: WC3VR-BASE-220 -->
- While a window is open on the map, the stick of the dominant hand only scrolls and no longer turns the view.

<!-- change-id: WC3VR-BASE-219 -->
- Added a quick save button: hold B by default, reassignable in VR Options. A message confirms that the game is saved.

<!-- change-id: WC3VR-BASE-218 -->
- The virtual keyboard now makes a soft click on every key press.

<!-- change-id: WC3VR-BASE-217 -->
- Game lists and long texts can now be scrolled with the stick of the dominant hand: map lists, the message log, quests and tips.

<!-- change-id: WC3VR-BASE-216 -->
- VR Options can now be opened right on the map: pause menu, Options. The window has all the same settings as in the main menu and matches the style of each race.

<!-- change-id: WC3VR-BASE-215 -->
- Waves along the shore no longer twitch while the game is paused.

<!-- change-id: WC3VR-BASE-214 -->
- When a menu window opens or closes, the whole world now dims and brightens at once instead of piece by piece.

<!-- change-id: WC3VR-BASE-213 -->
- The last line of long tooltips no longer runs onto the bottom frame.

<!-- change-id: WC3VR-BASE-212 -->
- The Message Log window no longer has a stray vertical strip at its top right corner.

<!-- change-id: WC3VR-BASE-211 -->
- Tooltips are translucent again, with only the map visible through them and no interface parts.

<!-- change-id: WC3VR-BASE-209 -->
- Letters in tooltips and menu windows no longer have stray dashes above them.

<!-- change-id: WC3VR-BASE-208 -->
- The Quests and Message Log windows stay steady, and the clock no longer flashes over them when they open.

<!-- change-id: WC3VR-BASE-207 -->
- The ornamental frame around the day and night clock is now shown in full for every race.

<!-- change-id: WC3VR-BASE-206 -->
- Menu windows show only their own graphics, without parts of the clock and counters behind them.

<!-- change-id: WC3VR-BASE-205 -->
- Menu windows no longer show a black line and dark edges over the interface behind them.

<!-- change-id: WC3VR-BASE-204 -->
- Collapsing a map table no longer makes its text flash under the counter below it.

<!-- change-id: WC3VR-BASE-203 -->
- The portrait, stats and items panel now keeps the original console artwork of your race inside its golden frame.

<!-- change-id: WC3VR-BASE-202 -->
- The grip on the dominant hand now puts a held item back even while a tooltip is showing.

<!-- change-id: WC3VR-BASE-201 -->
- Items can be handed to another hero by dropping them on that hero's icon under the top bar.

<!-- change-id: WC3VR-BASE-200 -->
- While holding an item, you can press a menu button, the minimap or the controller buttons of an ability straight away: the item stays in its slot and your press takes effect.

<!-- change-id: WC3VR-BASE-196 -->
- The picked-up item is shown on the ray only where it can be placed: over the inventory slots, on the ground and in the sky. Elsewhere you see the normal marker.

<!-- change-id: WC3VR-BASE-198 -->
- Ability tooltips in the game now show the controller buttons assigned in VR Options instead of the keyboard key.

<!-- change-id: WC3VR-BASE-199 -->
- The Controls page in VR Options can now be scrolled with the dominant-hand thumbstick. An arrow at the bottom shows that there is more to see.

<!-- change-id: WC3VR-BASE-197 -->
- New buttons for the abilities in the bottom row of the command panel, for heroes and units. By default, hold the trigger on the other hand and press A, B, X or Y. They can be changed in the Controls options.

<!-- change-id: WC3VR-BASE-195 -->
- New Comfort option: the marker at the end of the controller ray. Choose a large or small dot, ring or cross.

<!-- change-id: WC3VR-BASE-188 -->
- An item picked up from the hero inventory now appears at the end of the controller ray and follows it across the ground, so you can see where it will be dropped.

<!-- change-id: WC3VR-BASE-194 -->
- Interface blocks have a new, more comfortable default layout. Resetting the Comfort page restores it, and the option tooltip now warns about this.

<!-- change-id: WC3VR-BASE-193 -->
- Menu windows now open at the centre of the interface instead of wherever you are looking.

<!-- change-id: WC3VR-BASE-185 -->
- The attack button now works on the minimap: the whole selected group moves to that point and attacks every enemy on the way.

<!-- change-id: WC3VR-BASE-192 -->
- Orders given to a group are now voiced by the unit currently highlighted in the group panel, as in the regular game.

<!-- change-id: WC3VR-BASE-191 -->
- The quest counters now have a thin title bar: pulling the trigger on it collapses or expands the whole block.

<!-- change-id: WC3VR-BASE-190 -->
- The desktop mirror no longer freezes on the last frame after leaving a map.

<!-- change-id: WC3VR-BASE-189 -->
- After switching between Reign of Chaos and The Frozen Throne, maps open in VR again without restarting the mod.

<!-- change-id: WC3VR-BASE-187 -->
- Water no longer disappears or flickers during the Firelord's Volcano spell.

<!-- change-id: WC3VR-BASE-186 -->
- A squad moves and attacks in battle formation, as in the regular game: melee units in front, ranged units and casters behind.

<!-- change-id: WC3VR-BASE-184 -->
- The quest counter table now widens to fit a long line, so the numbers at the end are no longer cut off.

<!-- change-id: WC3VR-BASE-182 -->
- Repeatedly clicking the same unit or hero once again plays its special humorous lines, as in the regular game.

<!-- change-id: WC3VR-BASE-181 -->
- The map no longer scrolls when the controller ray reaches the edge of the top interface panel.

<!-- change-id: WC3VR-BASE-180 -->
- The virtual keyboard now has left and right arrow keys to move the text cursor.

<!-- change-id: WC3VR-BASE-179 -->
- Command card submenus (Build, Learn Abilities and similar) now close when another unit is selected with the ray, so the command card no longer stays empty. Selecting a building under construction again shows its progress and no longer cancels it.

<!-- change-id: WC3VR-BASE-178 -->
- Pause, the save menu, the end of a chapter and the end of an interlude now show the 3D scene paused: you can look around freely, the image no longer drifts or causes motion sickness, and no foreign textures appear on the ground.

<!-- change-id: WC3VR-BASE-177 -->
- A virtual keyboard with Russian and English layouts appears below windows with a text field (for example, the save name): letters are typed with the ray and trigger, with Shift for a capital letter, space, backspace and Enter.

<!-- change-id: WC3VR-BASE-176 -->
- Saves with Russian (Cyrillic) names are written and listed correctly instead of as garbled characters.

<!-- change-id: WC3VR-BASE-175 -->
- Tooltips and menu windows (pause, Exit Game, save) no longer show stray pieces of the interface frame along their edges.

<!-- change-id: WC3VR-BASE-174 -->
- Flying units are selected by pointing the ray at the unit itself rather than at the ground beneath it.

<!-- change-id: WC3VR-BASE-172 -->
- When the Victory window appears over the closing cutscene, there are no empty interface backplates behind it — only the window is shown.
- When choosing a target above an interface panel, only the round reticle is shown, without the ray dot in its center.

<!-- change-id: WC3VR-BASE-170 -->
- A typed save name and other input-field text appear inside the field instead of outside the window.

<!-- change-id: WC3VR-BASE-169 -->
- A squad sent to a point arrives in roughly the same arrangement it started in instead of clumping together.

<!-- change-id: WC3VR-BASE-167 -->
- The Victory window at the end of a chapter is visible in the headset even while the map still hides the interface for the closing cutscene.

<!-- change-id: WC3VR-BASE-166 -->
- Score screen buttons can be pressed with the controller ray.

<!-- change-id: WC3VR-BASE-165 -->
- Fixed game crashes while constructing buildings (crypt, ziggurat, barracks and others).

<!-- change-id: WC3VR-BASE-164 -->
- After End Game or the end of a level, the headset no longer keeps showing the map with wrong textures; the next screen opens.

<!-- change-id: WC3VR-BASE-163 -->
- Old message text no longer shows behind the Quests window.

<!-- change-id: WC3VR-BASE-162 -->
- Distant units and buildings can be picked with the ray on the first try.

<!-- change-id: WC3VR-BASE-160 -->
- When choosing a spell target, the ray dot turns into a round reticle, as in the game.

<!-- change-id: WC3VR-BASE-159 -->
- The transparent building preview and the area-spell circle follow the controller ray.

<!-- change-id: WC3VR-BASE-158 -->
- Spell lightning, area-spell circles and the transparent building preview with its placement grid are now visible in VR.

<!-- change-id: WC3VR-BASE-157 -->
- The caption of the empty timer block is no longer garbled in the Russian version.

<!-- change-id: WC3VR-BASE-156 -->
- Blocks behind window buttons (Save Game, Load Game and others) no longer show through.

<!-- change-id: WC3VR-BASE-155 -->
- The interface no longer disappears for a moment during large battles.

<!-- change-id: WC3VR-BASE-153 -->
- Fixed a game crash when choosing a building to construct.

<!-- change-id: WC3VR-BASE-152 -->
- Map timers and score tables are gathered into a separate block, stacked in a column, with a golden frame while it is being moved.

<!-- change-id: WC3VR-BASE-151 -->
- Button tooltips and game windows (menu, quests, save) appear above the interface blocks.

<!-- change-id: WC3VR-BASE-150 -->
- Every block of the in-game interface can be clicked with the controller ray: command buttons, items, portraits, the minimap and menus.

<!-- change-id: WC3VR-BASE-149 -->
- The selection box on the ground now lines up with the direction you are facing instead of the map axes.

<!-- change-id: WC3VR-BASE-148 -->
- The portrait, stats and items now form one compact panel with a golden frame, without the stonework around them.

<!-- change-id: WC3VR-BASE-147 -->
- The interface now settles in front of you as soon as your head has almost stopped turning, so you no longer need to hold it completely still.

<!-- change-id: WC3VR-BASE-146 -->
- The portrait, text and clock in the in-game interface now have smoother edges.

<!-- change-id: WC3VR-BASE-145 -->
- The clock and portraits no longer disappear in some parts of the map, and the portrait changes immediately when you select another unit or hero.

<!-- change-id: WC3VR-BASE-144 -->
- The in-game interface is now rendered at twice the resolution, so text and icons are sharper. When you turn your head more than 45°, all panels smoothly follow and settle in front of you. The Meta button now recentres the interface together with the game world.

<!-- change-id: WC3VR-BASE-143 -->
- Hero portraits glow when a skill point is available. Upkeep changes now appear above the in-game menu.

<!-- change-id: WC3VR-BASE-142 -->
- You can position each interface panel independently. Hold the grip on the hand without the ray, point at a panel and hold the other grip. Move your hand to reposition the panel, pull it in or push it away to resize it, and use the stick on your pointing hand to adjust its distance.

<!-- change-id: WC3VR-BASE-140 -->
- Floating text such as gold, lumber and damage numbers no longer shakes left and right, and two numbers rising side by side no longer swap places.

<!-- change-id: WC3VR-BASE-139 -->
- Static labels that a map places above objects no longer shake, and they turn towards you around their centre instead of their left edge.

<!-- change-id: WC3VR-BASE-130 -->
- Attacking invulnerable gates, walls and crates of any type, including The Frozen Throne gates, now keeps the crosshair on the target, plays the error sound and shows “target is invulnerable”. Your troops no longer attack them.

<!-- change-id: WC3VR-BASE-138 -->
- Tooltip text in the menus no longer overlaps the bottom edge of its frame.

<!-- change-id: WC3VR-BASE-137 -->
- You can now also remove units from a group: hold the “Unit health and mana visibility” button and click a unit that is already selected. Drawing a box while holding the button only adds units. The tooltip in VR Options explains this.

<!-- change-id: WC3VR-BASE-136 -->
- More map messages now fit in VR: up to 15 lines in the middle, without touching the messages above and below. A long run of hints no longer pushes out the other messages.

<!-- change-id: WC3VR-BASE-135 -->
- You can now add units to your group one at a time: hold the “Unit health and mana visibility” button and click your units. A group holds up to 12, and buildings and troops do not mix.

<!-- change-id: WC3VR-BASE-134 -->
- The coin that drops from crates now spins evenly. Previously it froze for a while and turned in jerks.

<!-- change-id: WC3VR-BASE-133 -->
- Service messages at the bottom, such as “target is invulnerable”, no longer pile up: a new one replaces the previous one, as in the regular game.

<!-- change-id: WC3VR-BASE-132 -->
- Double-clicking one of your units selects nearby units of the same type, up to 12, as in the regular game.

<!-- change-id: WC3VR-BASE-131 -->
- The attack button now works only when someone can carry out the order. If nothing is selected, or the selection is an enemy or an unarmed building, the crosshair does not appear.

<!-- change-id: WC3VR-BASE-129 -->
- When you attack an invulnerable target, the crosshair now stays on it, the error sound plays, and the “target is invulnerable” message appears below, as in the regular game. Previously the crosshair was simply dismissed.

<!-- change-id: WC3VR-BASE-128 -->
- Cutscenes that zoom the camera in no longer freeze in VR. For example, the opening of the sixth Human chapter and the Frostmourne scene now play in full. The zoom itself is not reproduced in the headset, so these shots look farther away than on a monitor.

<!-- change-id: WC3VR-BASE-127 -->
- Rain and snow are now shown in VR. They are visible in both eyes, freeze when the game is paused, and their density follows the particle setting in the game’s video options.

<!-- change-id: WC3VR-BASE-126 -->
- Fixed dark patches that briefly appeared and disappeared on the ground and near walls and street lamps as the camera moved.

<!-- change-id: WC3VR-BASE-125 -->
- Reduced abrupt changes in lighting on scenery in Stratholme. Some areas still darken as the camera moves away.

<!-- change-id: WC3VR-BASE-124 -->
- Disabled distance fog in VR for a clearer view of distant terrain and buildings. Fog of war still works as before.

<!-- change-id: WC3VR-BASE-123 -->
- Fixed transparency around fallen units’ bones in VR. Rectangular patches of texture no longer obscure the ground.

<!-- change-id: WC3VR-BASE-122 -->
- Map messages are now shown in VR in front of your eyes, in both eyes, about two metres away, and follow your head. This covers campaign texts, service notices ("Completed: Farm", "Not enough gold.") and army upkeep messages. Campaign texts are centred and shown in full, with long lines wrapped by words; service notices sit lower, upkeep messages higher and larger, as in the flat game. Each group has its own fixed place, so text does not shift when other messages appear or disappear. The lines have a semi-transparent backing. The movement stick now works almost immediately after the map starts.

<!-- change-id: WC3VR-BASE-121 -->
- VR Options → Controls: controller buttons can now be remapped. New rows "Action button 1" (select and selection box, like the left mouse button) and "Action button 2" (order, like the right mouse button), followed by "Skip cutscene", "Attack" and "Unit health and mana visibility". Click a field (its background starts pulsing) and press a button on either controller: a short press, a hold longer than one second, or a combination of two buttons (A+B). If the button is already taken, the previous action is left without it and marked in red as "<Unassigned>". Button names are clear ("Right Trigger", "Left Grip"), and a "?" button next to "Reset to defaults" opens a short help. Changes are saved with "OK" when leaving the settings, "Cancel" restores the previous buttons, and reset returns the defaults. Menu clicks always use the dominant-hand trigger. The reset confirmation window works again when you reopen the options.

<!-- change-id: WC3VR-BASE-119 -->
- The reset confirmation window in VR Options → Controls no longer flickers: its background stays even and semi-transparent both on the monitor and in the headset. The "Reset to defaults" button caption is gold and fits on one line.

<!-- change-id: WC3VR-BASE-116 -->
- In VR Options → Controls, the fields with assigned buttons are wider, so the full assignment fits. A gold "Reset to defaults" button next to the page title asks for confirmation in a window with "OK" and "Cancel" and, on "OK", returns all settings on the page to their defaults. Known issue: the background of the confirmation window flickers in the headset; a fix is in progress.

<!-- change-id: WC3VR-BASE-115 -->
- In VR Options → Controls, the "Turn stick" and "Movement stick" lists are now as wide as "Dominant hand" and line up with it; the arrow no longer covers the stick name. The whole page moved slightly left, so the "−" and "+" buttons no longer touch the frame.

<!-- change-id: WC3VR-BASE-114 -->
- Health and mana bars over units now work like in the flat game. The health bar colour follows the remaining health: green when full, orange around half, red when almost empty. While the grip of the non-dominant hand is held (the role of the Alt key in the flat game), health bars appear over all nearby own and enemy units, and units with mana also get a blue mana bar right under the health bar. Hovering the ray over a unit shows only its health. VR Options → Controls has a new row, "Unit health and mana visibility". Tooltips of the control buttons now start with the full button assignment in gold, and the tooltips for "Attack" and "Skip cutscene" are clearer.

<!-- change-id: WC3VR-BASE-113 -->
- The hover tooltip over a unit is neater and closer to the flat game. It stands at the unit, leaning back slightly (8°), never lies flat or flips over, and its size does not change when you turn or tilt your head. The tooltip is taller than before, its lines are tighter, and the top and bottom margins are even. Seen straight from above, tooltips are barely visible and do not cover a battle; to read one, just move a little to the side.

<!-- change-id: WC3VR-BASE-111 -->
- All mod settings are now in one file, `WC3VR\launcher.ini` in the game folder. It has two sections: settings for launching from the launcher, and VR settings in the game (the same as in the VR Options menu). Every setting has a clear name and a short explanation. Previous values carry over automatically, and the in-game VR Options no longer create an extra settings file in the root of the game folder.

<!-- change-id: WC3VR-BASE-110 -->
- The mod no longer uses the third-party injector `inject.exe` that antivirus programs flagged. The mod file `d3d9.dll` now sits in the game folder next to `Warcraft III.exe` and turns on only when VR is started from the launcher; the normal game without VR runs with ordinary graphics. The game archive with the mod on VirusTotal: 0 detections out of 64 (previously 9 out of 65).

<!-- change-id: WC3VR-BASE-108 -->
- The hover tooltip and the health bar turn with your head, but stay level when you tilt your head sideways. The tooltip leans back slightly, as if lying down a little.

<!-- change-id: WC3VR-BASE-107 -->
- Hover tooltip text is sharper and barely shimmers: the lines are drawn in the game's font at high resolution with smoothing, while the frame and background stay the game's own. The tooltip turns together with the health bar.

<!-- change-id: WC3VR-BASE-106 -->
- Grabbing a tree with the controller sends the selected workers to harvest lumber, just like a right-click in the regular game. This works for workers of every race: Peasant, Peon, Ghoul, Wisp, Goblin Shredder and the naga Mur'gul Slave. Heroes and soldiers ignore a grab on a tree; attacking a tree is still a separate attack (A) command.

<!-- change-id: WC3VR-BASE-105 -->
- A hero’s tooltip follows the hero while you keep the controller ray on them. When the hero moves out from under the ray, the tooltip disappears and the hero stays selected. The ray can pick out distant units and buildings. Tooltip orientation and readability still need work.

<!-- change-id: WC3VR-BASE-104 -->
- The bridge over the river in the first Alliance campaign mission is visible again in the headset: units walk across it instead of through the water. The fix covers every object the game draws the same way as bridges.

<!-- change-id: WC3VR-BASE-103 -->
- Pointing the ray at a unit, building or other object now shows the game’s own selection circle under it: green for your own, yellow for neutral, red for enemies. The dot at the end of the ray pulses more visibly over a target. Crates no longer show a health bar. In attack mode, units are no longer ordered to attack something they cannot, such as a hero and a tree; attack mode stays active until you pick another target.

<!-- change-id: WC3VR-BASE-101 -->
- Attack mode now shows the game’s targeting reticle. It animates over a target.

<!-- change-id: WC3VR-BASE-097 -->
- Crates and other destructible objects flash yellow a couple of times when chosen as an attack target, as in the original game.

<!-- change-id: WC3VR-BASE-096 -->
- After pressing A, the grip or the trigger picks the attack target: on the ground units attack-move, on an enemy, own unit, building or crate they attack that object. Pressing A again cancels attack mode.

<!-- change-id: WC3VR-BASE-095 -->
- A trigger click selects a unit only when the ray points at the unit itself or right next to it, matching the selection circle of the original game.

<!-- change-id: WC3VR-BASE-094 -->
- Squeezing the grip on an item lying on the ground makes the selected hero walk over and pick it up. Squeezing the grip on a crate or an enemy now targets that object more reliably. Known issue: after pressing A, the trigger sometimes does not issue the attack order.

<!-- change-id: WC3VR-BASE-093 -->
- Clicking the trigger on empty ground with no units nearby clears the selection, as in the original game.

<!-- change-id: WC3VR-BASE-092 -->
- Selecting units and buildings with the trigger is much easier: a click hits the intended unit even in a crowd, and a lone unit is selected even when you click next to it. The selection box appears only when you actually drag the ray, not from a slight hand tremor.

<!-- change-id: WC3VR-BASE-091 -->
- Use the trigger to select units individually or drag a selection box. Squeeze the grip to move to a point marked by green arrows. Press A, then use the trigger on the ground to attack-move. Red arrows mark the destination. Single clicks can still miss, and targeting a specific object for attack needs more work.

<!-- change-id: WC3VR-BASE-090 -->
- Hold the trigger and drag to draw a selection box on the map. The starting corner stays in place as you turn with the stick.

<!-- change-id: WC3VR-BASE-086 -->
- During map cutscenes the controllers are hidden so they do not get in the way. A cutscene can be skipped by holding the X button on the controller for about a second, like the Esc key. The movement stick still shifts the camera during cutscenes, so you can pick a better viewpoint.

<!-- change-id: WC3VR-BASE-085 -->
- Controllers are now visible on the map too, not only in menus, together with the dominant-hand ray. Known issues: the ray has no dot on the ground yet, and the controllers are also visible during cutscenes.

<!-- change-id: WC3VR-BASE-084 -->
- VR Options → Controls now has − and + buttons next to the stick choices to set the turn speed and the movement speed; the stick lists are shorter. A Skip cutscene field has been added (it shows the assignment for now and cannot be changed yet). Every item has a tooltip. In the Russian menu the Comfort section has a shorter name.

<!-- change-id: WC3VR-BASE-083 -->
- Controller thumbsticks now work on the map: one stick smoothly moves you forward, back and sideways in the direction you look, the other smoothly turns you left and right. By default turning is on the dominant-hand stick; in VR Options → Controls you can choose which stick turns and which moves. The Language button is now last in VR Options. Known issue: during cutscenes the movement stick also shifts the camera.

<!-- change-id: WC3VR-BASE-082 -->
- The launcher settings have a new Debug mode checkbox (off by default). With it, VR mode also starts without a headset: the game with the mod opens on the monitor, and with a headset connected it runs in the headset as usual. Without the checkbox, VR starts only with a headset, as before.

<!-- change-id: WC3VR-BASE-081 -->
- On a sharp camera cut in a cutscene, the forest no longer "grows" before your eyes from near trees to far ones: for a split second the previous view stays, then the new view appears complete, with the ground and the whole forest. The forest appears at once and the delay is not noticeable.

<!-- change-id: WC3VR-BASE-080 -->
- The farthest hills at the map edge no longer disappear on a slight head turn: the far drawing limit is now computed from the actual eye positions.

<!-- change-id: WC3VR-BASE-079 -->
- VR no longer shuts itself off after about 6 minutes of play: the owner played for 7 minutes without being dropped to the flat screen. On a sharp head turn during cutscenes, distant ground now rarely pops in: the mod prepares it ahead in the direction of the turn. Known issue: the farthest hills at the map edge can disappear near the edge of the view, mostly in the left eye.

<!-- change-id: WC3VR-BASE-078 -->
- Under fog of war, nearby doodads (rocks, torches) no longer flash for a moment on a sharp head turn: no doodad or ground flashes in the fog.

<!-- change-id: WC3VR-BASE-077 -->
- During cutscenes, a sharp head turn no longer makes the ground pop in before your eyes: the mod now prepares the ground again when the head turns. Occasionally the ground still appears for a split second at the farthest map edges. Known issue: under fog of war, nearby doodads (rocks, torches) can briefly light up after a sharp turn.

<!-- change-id: WC3VR-BASE-076 -->
- Fog of war on the ground in the first Human mission now updates continuously instead of in steps: after a sharp head turn, the ground under the fog is dark immediately.

<!-- change-id: WC3VR-BASE-075 -->
- Fog of war in the first Human mission is noticeably more reliable: returning fog now thickens immediately, so scrolling the map with the arrow keys no longer briefly reveals parts of the map. The fog does not flicker. Known issue: a sharp head turn can still briefly reveal a small patch of the map; work on this continues.

<!-- change-id: WC3VR-BASE-074 -->
- The ground under buildings (around tents and guard towers) no longer flickers when the camera angle changes in the first Human mission's introduction. Known issue: when scrolling the map or turning the head quickly, the fog of war may still briefly uncover part of the map; a fix is being tested.

<!-- change-id: WC3VR-BASE-072 -->
- After the press on the loading screen, the loading picture stays for about a second and the stereoscopic map view starts right away, with no flat picture in between. Menus, cinematics and loading screens appear centred at a steady height. At the end of the first Human mission's introduction, the forest under the returning fog of war now darkens together with the ground.

<!-- change-id: WC3VR-BASE-067 -->
- The campaign loading screen is shown on a fixed 4:3 panel without black side bars. The controllers are visible from the very start of loading.

<!-- change-id: WC3VR-BASE-066 -->
- When the game asks to press any key after a mission has loaded, pointing the ray anywhere on the loading screen, including its edges, and pulling the trigger is enough.

<!-- change-id: WC3VR-BASE-065 -->
- Both controllers are visible while a cinematic plays, and a "Skip" button ("Пропустить" in the Russian version of the mod) appears below the video on the right. Pulling the trigger on it skips the cinematic just like the Esc key.

<!-- change-id: WC3VR-BASE-064 -->
- Campaign cinematics now play in the headset on a wide panel, with sound coming from the game itself.

<!-- change-id: WC3VR-BASE-062 -->
- The menu controllers now use the standard Meta model without gaps between the buttons, with an infinity sign on the right controller's system button and a matte thumbstick base. Edge smoothing no longer shows grey streaks. The pointer ray is about one metre long and ends in a dot. A new "Comfort and convenience" panel in VR Options sets the colours of the dot and the ray.

<!-- change-id: WC3VR-BASE-061 -->
- Controller buttons are now mapped for PICO, Meta Touch Plus and Touch Pro, HTC, HP, Samsung, Varjo, OPPO, YVR and generic OpenXR controllers. In SteamVR, the hands now appear in front of the menu screen and above the floor. SteamVR now behaves the same as Virtual Desktop.

<!-- change-id: WC3VR-BASE-060 -->
- Added a "VR Options" section to the game's Options screen, built from the game's own menu elements. It has a Controls panel for choosing the primary hand (right or left) and a Language panel for switching the mod between English and Russian without a restart. Choices are applied and saved with OK and discarded with Cancel.

<!-- change-id: WC3VR-BASE-058 -->
- The buttons, thumbstick, trigger, and grip button on the virtual controllers now move along with the physical ones. In the menu, only the primary (right) hand shows a ray. The controls move correctly without visible gaps. Placement for runtimes other than Virtual Desktop has not been tested yet.

<!-- change-id: WC3VR-BASE-057 -->
- Replaced the placeholder VR controllers in the menu with detailed Quest Touch Plus controller models rendered sharply and with anti-aliasing at the headset's native resolution. The Meta logo on the right controller's system button now reads "W3". The pointer ray starts from the middle of the controller tip and ends in a small dot. The game's own mouse cursor is still visible in the menu.

<!-- change-id: WC3VR-BASE-051 -->
- Made separate rendering for each eye the standard mode for 3D menu backgrounds and retired the older depth-based effect. Loading screens and other 2D screens retain their normal panel.

<!-- change-id: WC3VR-BASE-050 -->
- Fixed intermittent flicker in the stereoscopic menu backgrounds. This covers both main menus and all campaign backgrounds in Reign of Chaos and The Frozen Throne.

<!-- change-id: WC3VR-BASE-049 -->
- Reduced how far objects close to the camera appear in front of the menu. The foreground looks better. Intermittent background flicker persisted.

<!-- change-id: WC3VR-BASE-048 -->
- Rendered menu backgrounds separately for each eye. In a headset test, rain and snow had distinct depth. The tester also reported intermittent flicker and occasional discomfort when objects very close to the camera appeared in front of the menu controls.

<!-- change-id: WC3VR-BASE-047 -->
- Brought the new game window to the foreground after switching editions and added the NeuroLoc logo to the VR credit.

<!-- change-id: WC3VR-BASE-046 -->
- Kept the VR session open when switching between Reign of Chaos and The Frozen Throne.

<!-- change-id: WC3VR-BASE-045 -->
- Fixed a black VR screen when RTSS was running. VR output now works with RTSS active.

<!-- change-id: WC3VR-BASE-043 -->
- Added depth to the animated main and campaign menu backgrounds while keeping buttons on the panel. The Reign of Chaos human campaign screen still has a layered appearance.

<!-- change-id: WC3VR-BASE-042 -->
- Displayed the game menu on a panel in VR with a floor grid and author credit.

<!-- change-id: WC3VR-BASE-041 -->
- Added a bilingual launcher with separate display settings for VR and ordinary desktop play.

<!-- change-id: WC3VR-BASE-054 -->
- Tested terrain changes under undead buildings and spell effects with terrain caching enabled. The Infernal landing stun effect still needs a clear headset view.

<!-- change-id: WC3VR-BASE-053 -->
- Fixed long freezes during a headset flyover of IceCrown with fog of war. In a separate headset test, shoreline waves remained visible, and the water darkened under fog. Heavy battles still produce uneven motion.

<!-- change-id: WC3VR-BASE-052 -->
- Smoothed fog-of-war transitions and fixed brief flashes of revealed terrain. On maps that partially show masked areas, dim terrain stays visible without exposing hidden units.

<!-- change-id: WC3VR-BASE-040 -->
- Moving across the map in the headset is now smooth. Previously the viewpoint moved in jumps, exactly as many times per second as the game managed to prepare frames, so flying over the map looked like a slideshow. The mod now moves the camera smoothly between game frames at a steady speed, and the game no longer does unnecessary work while the camera moves, so its frames arrive more evenly. The camera lags behind the controls by about 0.07 seconds. The smoothing does not depend on how the camera is controlled. During fast flight over the map while turning the head, areas at the edges of the field of view no longer go missing. Limitation: smoothness has not yet been tested in a heavy battle where the game produces fewer than 10 frames per second.

<!-- change-id: WC3VR-BASE-039 -->
- The fog-of-war boundary now looks clean in the headset. Previously, when flying away or looking far ahead at a low angle, parts of hills on the unexplored side disappeared and slopes looked see-through, and large rectangular teeth appeared along the edge of the fog. Unexplored terrain next to the revealed area is now drawn in full, so hills stay intact and the fog edge is smooth. The game update rate did not drop. For comparison, the same route was repeated with the old behaviour, and all the defects came back.

<!-- change-id: WC3VR-BASE-038 -->
- The whole map is now visible in the headset, all the way to its edge. The most distant objects fade softly into a light haze but remain visible. Shimmering of small distant details and trees is noticeably reduced thanks to edge smoothing and better texture filtering. The right eye no longer renders the scene from scratch; it reuses the left eye's prepared data, so headset frames are built faster. Units, trees and effects match in both eyes, and models no longer disappear at the edges of the field of view. Known limitation: on such a heavy scene the frame rate is still low, about 5–6 stereo pairs per second, and work on it continues.

<!-- change-id: WC3VR-BASE-037 -->
- Rocks, ice spikes, snowy peaks and other scenery no longer pop in and out of view in the headset while the map is moved; they are now selected by what both eyes see rather than by the game's normal flat camera. Floating numbers above units, such as gold and damage, now shrink with distance like real objects and are not drawn beyond the visible-world limit or behind the player, so they no longer appear at full size from the other end of the map. Known limitation: the visible-world distance is still limited, so the far part of the map stays black.

<!-- change-id: WC3VR-BASE-036 -->
- Scrolling the map with the arrow keys or the cursor at the screen edge no longer makes the headset image flicker or disappear. Previously no headset frames were produced while the camera moved, so the image briefly went black. Scrolling smoothness is still limited by the low frame rate.

<!-- change-id: WC3VR-BASE-035 -->
- Particle effects, such as shoreline wave foam and effects around units, now stay in place in the headset. Previously they were calculated from the game's normal flat camera and ended up away from the shore and the units. Known limitation: on-screen interface messages, such as the upkeep notice, are not shown in the headset yet, although their sound plays.

<!-- change-id: WC3VR-BASE-034 -->
- First headset test of the 80-vs-80 IceCrown battle on Quest 3 (via Virtual Desktop). Trees and other objects near the edge of the normal flat view are now visible across the whole headset field of view instead of popping in as you get closer. Enemies hidden by fog of war still stay hidden. Floating numbers (gold, damage) are now drawn for each eye above the units at the correct depth, at a normal size and without stretching. Previously they caused a black screen about a minute into the battle. The image also no longer disappears when looking straight down. The numbers look right, and the image no longer disappears when looking down or to the sides. Limitations: the frame rate is still low, so fast head turns briefly show a black area at the edge. Shoreline waves are not yet shown in the headset.

<!-- change-id: WC3VR-BASE-033 -->
- Fixed units disappearing from the stereo image: units beyond the edge of the game's normal flat view used to vanish, leaving only their shadow. Models are now drawn according to what both eyes actually see. Verified on desktop on the small test map and in the IceCrown battle: enemies hidden by fog of war stay hidden and the stereo pair rate did not drop. Not yet tested in a headset.

<!-- change-id: WC3VR-BASE-032 -->
- In the same 80-vs-80 IceCrown desktop battle, the rate of new stereo pairs rose from about 9 to about 27 per second: the typical gap between pairs dropped from 113 ms to 38 ms. All 21 tested head poses passed and the reference image is unchanged. Terrain preparation during loading now runs in short steps and can no longer cause a graphics failure. The rate is still below what a headset needs, and no headset test has been done.

<!-- change-id: WC3VR-BASE-031 -->
- Removed the stalls in the 80-vs-80 IceCrown desktop battle test where the game rebuilt terrain whenever the view changed. The longest gap between new stereo pairs dropped from about 300 ms to 174 ms, all 21 tested head poses passed, and the image is unchanged. Loading a large map now takes about 5 seconds longer. Overall stereo pair rate in battle is still around 6–7 per second, so further optimization is needed before this scene is ready for a headset test.

<!-- change-id: WC3VR-BASE-030 -->
- Restored previously missing combat effects in the second eye on the 80-vs-80 desktop benchmark. IceCrown produced new stereo pairs during active combat, and the full run covered every tested head pose. Long delivery gaps still need work before this scene is ready for a headset test.

<!-- change-id: WC3VR-BASE-029 -->
- Delivered complete native stereo pairs in a desktop test from the southern edge and central diagonal of IceCrown at the standard view distance, covering all 21 tested head poses in each run. Sustained frame pacing, longer view distances and headset behavior remain under evaluation.

<!-- change-id: WC3VR-BASE-028 -->
- Verified that the native renderer can draw another part of IceCrown's terrain for both eyes at the standard view distance. Full stereo pairs on IceCrown still await desktop validation.

<!-- change-id: WC3VR-BASE-027 -->
- Improved native stereo continuity in a desktop test on a larger terrain map. Added IceCrown as a recurring benchmark for distance visibility and realistic workloads. Desktop tests identified a cause of distant terrain turning black while its geometry was still present. Continuous stereo delivery on IceCrown and headset validation of the distance changes are pending.

<!-- change-id: WC3VR-BASE-026 -->
- The Quest 3 tester confirmed a clear stereo view, level ground, and no full-image disappearances during head turns in the follow-up session. Desktop controls reproduced a separate dark boundary associated with the explored area of the test map. Visibility across larger maps still needs testing.

<!-- change-id: WC3VR-BASE-025 -->
- The follow-up 75-second Quest 3 session kept the game layer present on every requested OpenXR cycle. Virtual Desktop accepted 3,781 new stereo pairs at 2688×2880 per eye. The player's assessment of the view and comfort is pending.

<!-- change-id: WC3VR-BASE-024 -->
- Fixed a desktop-reproduced cause of the world disappearing during wide head turns and restored the level-ground alignment. Both full-resolution eye images passed the desktop movement tests on two scenes. The fixes await a Quest 3 retest.

<!-- change-id: WC3VR-BASE-023 -->
- The native renderer completed its first 75-second Quest 3 session through Virtual Desktop. The runtime accepted new stereo pairs at 2688×2880 per eye. Image quality, motion comfort, and sustained playback are still being evaluated.

<!-- change-id: WC3VR-BASE-022 -->
- Connected the native renderer to the experimental OpenXR viewer. Desktop checks confirmed two independent 2688×2880 eye images arrive on the graphics card with their rendering pose. The Quest 3 test will verify actual headset output and tracking.

<!-- change-id: WC3VR-BASE-021 -->
- Verified sustained desktop transfer of native Warcraft III stereo frames within the graphics card. More than a thousand pairs reached the experimental receivers on both the basic scene and the scene with units and effects. Optimized texture updates in one mode and fixed an issue that could freeze the main game view in the other. Delivery to OpenXR and headset testing are still pending.

<!-- change-id: WC3VR-BASE-020 -->
- Verified that two experimental desktop paths can pass both finished native eye views of Warcraft III within the graphics card, at up to 2782×2981 per eye. These were individual frame checks. Sustained GPU delivery and headset output still need testing.

<!-- change-id: WC3VR-BASE-019 -->
- Rendered native stereo views in a second experimental desktop graphics mode at the full test resolutions, including on the map with units and visual effects. The monitor preview and game speed remained correct in these tests. The new mode still awaits headset testing.

<!-- change-id: WC3VR-BASE-018 -->
- Verified that an alternative desktop graphics mode can render both native eye views on a test map with visual effects. A separate lab test kept two full-resolution images on the graphics card during transfer. Continuous delivery to a headset and any overall performance benefit remain to be verified.

<!-- change-id: WC3VR-BASE-017 -->
- Verified in the desktop preview that each wide-angle stereo pair arrives with the pose it was rendered from. Both eye images and their individual projections were checked before and after a controlled reveal. The earlier depth discrepancy did not recur in the new tests with a fixed game camera. Native headset output remains to be tested.

<!-- change-id: WC3VR-BASE-016 -->
- Rendered both wide-angle views of a desktop scene with decorations and visual effects at eight camera orientations, before and after a controlled reveal. The test enemy followed fog-of-war visibility in both eyes. Most repeated depth checks matched the independent right-eye reference. One check differed and is still being investigated. Denser scenes and headset output still need validation.

<!-- change-id: WC3VR-BASE-015 -->
- In wide-angle desktop tests, the combined selection included all placed decorations from both reference views. A test enemy remained hidden under fog of war and appeared when revealed in both reference views. The denser scene still exposed an incomplete second eye, so wide-angle headset testing remains pending.

<!-- change-id: WC3VR-BASE-014 -->
- Verified a 1600×900 monitor mirror cropped from either finished eye view, with the original HUD drawn separately. Both native eye views reached the desktop preview in a separate test. Full-resolution delivery and headset testing for the native path remain pending. Earlier headset tests used the previous prototype.

<!-- change-id: WC3VR-BASE-013 -->
- Tested native rendering at several eye resolutions, up to 2782×2981 pixels per eye. Desktop checks also confirmed wider terrain coverage during small head rotations. Full visibility of buildings, units, and effects at wide angles still needs validation.

<!-- change-id: WC3VR-BASE-012 -->
- A desktop experiment lifted the game's roughly 64 FPS render limit while preserving normal game speed. The native renderer reached over 100 new eye pairs per second on a simple test scene. More demanding scenes ran slower, and sustained 120-pair performance remains a target.

<!-- change-id: WC3VR-BASE-011 -->
- The original game renderer now produces both eye views in desktop tests. Matching views were checked against each other, and independent eye views were verified on test maps. Both views are produced without advancing game time a second time.

<!-- change-id: WC3VR-BASE-010 -->
- Earlier desktop tests produced a second view of the game world for comparison. On a static test map, a small sideways shift matched an equivalent view rendered by the original game camera.

<!-- change-id: WC3VR-BASE-009 -->
- In a longer headset test on the same map, the diagnostic build delivered more fresh stereo pairs and shortened the gaps between scene updates. The player reported smaller dark edges during motion. The edges can still appear, and overall VR performance remains under investigation.

<!-- change-id: WC3VR-BASE-008 -->
- In the next headset test, the player preferred a level-ground view. The map looked horizontal relative to the room and stayed in place during free head turns. The regular black flicker did not return in that test. Brief flashes during fast turns, low image clarity, and the rate of fresh game frames are still being investigated.

<!-- change-id: WC3VR-BASE-007 -->
- In a follow-up headset test, the player reported visible stereo depth and a world that appeared stable while turning their head. The test also revealed intermittent black flashes, limited clarity, and a steep default VR camera angle. Translational head tracking, comfort, and fixes for the reported issues still need headset validation.

<!-- change-id: WC3VR-BASE-006 -->
- Displayed a running Warcraft III test map in both eyes in the first headset test. The view covers a limited field, and motion tracking and depth perception remain under evaluation.

<!-- change-id: WC3VR-BASE-005 -->
- Verified on a test map that the world view can be shifted briefly on demand and return to its initial view. This is a desktop research milestone.

<!-- change-id: WC3VR-BASE-004 -->
- Verified on Warcraft III Legacy TFT 1.29.2 that the original game camera responds to scripted changes and restores its starting view. A separate diagnostic also opened and closed a headset session. Warcraft III gameplay in the headset is still pending.

<!-- change-id: WC3VR-BASE-003 -->
- Confirmed that the installed Warcraft III Legacy TFT 1.29.2 client presents frames through Direct3D 9 on the tested configuration. Camera changes and headset output are still pending validation.

<!-- change-id: WC3VR-BASE-002 -->
- Prepared repeatable checks for the classic game's renderer and OpenXR availability. The OpenXR probe initialized the local runtime in both 32-bit and 64-bit modes. In-game rendering and headset output are still being verified.

<!-- change-id: WC3VR-BASE-001 -->
- Identified Warcraft III Legacy TFT 1.29.2 as the initial target and began assessing the client for native VR. The project is at the research stage.
