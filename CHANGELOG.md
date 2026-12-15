# Anime Mask update log

Newest first. Each entry gives the panel and engine versions, the date they were published, and what changed.
The panel shows the new entries the first time it opens after an update, and the whole log under
Settings > Updates > Update Log.

## Panel 2.29 · Engine 1.36 · 2026-12-15
- Only characters no longer empties a close-up that SAM 3 recognises as a character on only some frames. On a Dungeon Meshi shot, an extreme close-up of Laios's eye was cut out of the matte on 33 frames; now something SAM 3 called a character stays when no character is confirmed in that part of the shot. Things it never took for a character, like a fireball, still go.
- Only characters keeps a big prop a character holds when SAM 3 took it for a character on some frames. Laios's sword blade was cut from most of the same shot; now it stays, and is filled in on frames where the matte had lost it.
- The job log no longer says shots with no character were left alone when things were removed from them.

## Panel 2.28 · Engine 1.35 · 2026-12-14
- Refine Matte's Brush no longer cuts off something thin the character holds in front of a removed thing, like a dagger held across a creature you removed. It used to treat such a piece as a leftover of the removed thing; now a piece in colours the removed thing doesn't have stays. Real leftovers, in the removed thing's own colours, still go.

## Panel 2.27 · Engine 1.34 · 2026-12-14
- Text behind a character: when you duplicate a masked layer and take the matte off one copy, Refine Matte now follows the copy that still cuts out, instead of opening with nothing selected.
- Remove Background now says when the layer is slowed down with Pixel Motion, Frame Mix, Timewarp or Twixtor. Those made-up in-between frames gave a less exact matte in tests; masking the clip at normal speed in a precomp and slowing the precomp gave a better one.
- Smoother cut edges on new mattes: Refine Edge now starts at Feather 3 and Contrast 65 instead of 1 and 80, which gave a hard, stair-stepped edge. Faint haze around the character is still cleared. Layers you already masked keep their settings; Reset in Refine Matte uses the new values.

## Panel 2.26 · Engine 1.34 · 2026-12-14
- Refine no longer renders the shot again after Remove Background: the Brush starts from the frames the job already rendered (for jobs up to about 4 GB of frames, around 500 at 1080p). They are deleted when Refine closes, as before.

## Panel 2.25 · Engine 1.33 · 2026-12-14
- Tidy-up: the same mattes as before, with less work behind them. Brush strokes, Whole character clicks and the follow pass skip some repeated work, and Refine no longer searches the whole Windows temp folder each time it opens and closes.
- Removed code and comments the panel and engine no longer used.

## Panel 2.24 · Engine 1.32 · 2026-12-11
- Refine: a Whole character click stays on that character. Before, the follow could slowly take in something beside them (on a Dungeon Meshi shot, the red ribbon next to Laios), and the cut-out drifted. Now each followed frame is checked against the character SAM 3 finds there. On that shot a click on the first frame went from matching a hand-made mask 66 % to 93 %.
- Refine: clicking the same character again on a later frame fixes it from there, as a Roto Brush correction does. Before, a second click was added on top and the drift stayed.
- Paint strokes over a Whole character become their own thing, so a held sword or prop you paint in isn't cut away by the check.
- The check is prepared while you look at the picture after the Brush opens, so a click takes no longer than before.
- Whole character: hovering shows the outline of the character a click would take, as Object Matte does. It appears once the Brush has prepared that frame.
- Whole character: drag a box instead of clicking to select what is inside it, such as a held prop or an effect. On a hand holding a glowing orb, a box matched the hand-made mask better (0.89) than a click (0.87) or a paint stroke (0.81).

## Panel 2.23 · Engine 1.31 · 2026-12-10
- Refine opens faster: the Brush tool is ready in about 9 s instead of 15. The engine no longer waits while Python checks every installed file on disk (over 40,000) when it loads SAM 3. Mask jobs start about a second sooner.

## Panel 2.22 · Engine 1.30 · 2026-12-10
- Refine: a new stroke no longer starts a second AI engine while the first is busy. The panel tells the old stroke to stop and waits for it, also after Refine is closed and opened again. Before, a slow stroke could pile up engines that each loaded the models again (one stroke took over 4 minutes).
- Refine: a stroke no longer fails with "Access is denied" when the panel reads its progress at the moment the engine updates it.
- Refine keys in the Brush tool: Ctrl+Z undoes a stroke, X swaps Add and Remove, [ and ] size the brush, O shows or hides the outline, and P / W / E pick Paint, Whole character or Refine edge.

## Panel 2.21 · Engine 1.29 · 2026-12-10
- Best's three matting models now run as one, so they share their working memory on the GPU: 2.35 GB instead of 3.5 GB. Jobs fit better next to After Effects, run as fast or a little faster, and give the same mattes.
- The first job after updating joins the models and optimizes them for your GPU once (about 12 minutes). Without the onnx Python package (`pip install onnx`) the three models load separately, as before.

## Panel 2.20 · Engine 1.28 · 2026-12-09
- Update log: after an update, the panel shows what changed the first time it opens. The whole log is under Settings > Updates > Update Log, and on GitHub as CHANGELOG.md.

## Panel 2.19 · Engine 1.28 · 2026-12-09
- Follow shot no longer fills scenery back in that the matte had rightly dropped. A character's followed outline can take in things beside them (red ribbons of liquid around Laios); a missing part is now filled only where SAM 3 sees a character on that frame. On your hand-masked Laios shot the match went from 73 % to 91 %.
- Only characters: a big piece beside a character (over 3 % of the frame) that the matte keeps on only some frames now goes, instead of counting as something they hold. Small held things (a fist coming into frame) and ones kept throughout (a sword) stay.
- Refine: an undo cut short by a second quick undo is finished properly. Before, the undone correction could stay on the frames after it.

## Panel 2.19 · Engine 1.27 · 2026-11-29
- Brush: what is left is followed too. When something kept passes in front of something removed (an arm across a character), the cut-off part of the removed thing no longer comes back.
- Closing Refine Matte the moment it starts getting ready no longer logs an error.

## Panel 2.19 · Engine 1.26 · 2026-11-26
- Safety pass: the panel only reads its own files when they are plain data, opens debug reports only inside the job's folder, and checks the update repository name. The engine only empties its own temporary frame folders.
- Release notes go to the updater through a file.

## Panel 2.18 · Engine 1.25 · 2026-11-26
- Only characters and Follow shot: the matte next to a removed thing now ends at the character's outline (a band of jar lid stayed inside both hands).
- Brush: the newest stroke wins, so green over red brings it back.
- Brush: Follow is Whole shot (up to 8 s each way) by default.
- The panel only offers to clear After Effects' caches (and Undo) when the GPU is well short of room.

## Panel 2.17 · Engine 1.24 · 2026-11-23
- Updates: check, install and publish new versions from Settings > Updates.
- Brush: a cut between two shots of similar colours is now seen as a cut.
- Brush: corrections only change frames on their own side of the first stroke, and undo puts frames back exactly.
- Brush: several quick Undo Last Stroke presses undo that many strokes.
- Dashes and dots no longer show as "Â·".

## Panel 2.16 · Engine 1.23 · 2026-11-23
- Brush is 3-14 times faster: image features are kept for the shot, corrections only redo the frames past them, and frames are written on their own threads.

## Panel 2.15 · Engine 1.22 · 2026-11-23
- Brush: Refine edge, for soft edges like hair, using the ViTMatte model.

## Panel 2.14 · Engine 1.21 · 2026-11-23
- Brush: the first stroke shows in about 0.3 s, the preview updates while it is followed, and an orange outline of the cut-out is drawn.
- Ctrl-drag sets the brush size. Whole character fills gaps inside the outline.

## Panel 2.13 · Engine 1.20 · 2026-11-23
- Brush: Whole character. Click once on a character to add or remove all of them through the shot.
- New black and orange layout (panel 2.12): top bar, layer line, Keep and Shot tiles, quality chips, and one button with a time estimate.

## Panel 2.11 · Engine 1.19 · 2026-11-21
- Only characters keeps a character's whole body solid and confirms what counts as a character.

## Panel 2.11 · Engine 1.17 · 2026-11-20
- Only characters: keeps only the characters and what they hold, dropping everything else on every frame.
- Follow shot follows a shot redrawn every frame as one shot.

## Panel 2.10 · Engine 1.16 · 2026-11-20
- Brush works on shots whose whole picture is redrawn every frame.
- A press that never became a drag is no longer sent as a stroke, and a stroke painted while the engine is busy waits for it.

## Panel 2.9 · Engine 1.15 · 2026-11-18
- Jobs take 6-13 % less time: SAM 3 runs beside the three matting models.
- GPU memory setting: what to do when After Effects holds too much of the card.

## Panel 2.8 · Engine 1.14 · 2026-11-16
- Follow shot: follows each character and kept piece through the shot and fills frames where the matte lost them.

## Panel 2.7 · Engine 1.13 · 2026-11-15
- Python closes as soon as a mask is done (Keep Engine Loaded is off by default).

## Panel 2.6 · Engine 1.13 · November 2026
- Brush tool in Refine Matte: paint to add or remove, and SAM 3 follows the stroke through the shot.

## Panel 2.5 · Engine 1.12 · 2026-11-13
- Recover lost character brings back each character separately.

## Panel 2.5 · Engine 1.11 · 2026-11-11
- Still scenery joined to a character who barely moves (shelves, pillows, wagons) is dropped.

## Panel 2.5 · Engine 1.10 · 2026-11-10
- Character check drops window bars and parked cars, using reach and motion.

## Panel 2.5 · Engine 1.9 · 2026-11-10
- Recover lost character: brings back a character the models lost on dark or blurred frames.

## Panel 2.4 · Engine 1.8 · 2026-11-10
- Steady matte: fewer flickering regions from frame to frame.

Versions before these are described in the README.
