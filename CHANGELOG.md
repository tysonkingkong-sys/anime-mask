# Anime Mask update log

Newest first. Each entry gives the panel and engine versions, the date they were published, and what changed.
The panel shows the new entries the first time it opens after an update, and the whole log under
Settings > Updates > Update Log.

## Panel 2.30 · Engine 1.36 · 16 Dec 2026
- **Wheel zoom in Refine Matte.** Roll the mouse wheel to zoom in and out at the pointer. Press the wheel and drag to move around when zoomed in. Both work with every tool.
- **Smoother dragging in Refine Matte.** The preview repaints as you drag, so moving around and painting follow the mouse instead of trailing behind it.
- **Cleaner main panel.** The Quality options are a checklist with tick boxes, and the section labels are plain text.
- **Cleaner Refine Matte window.** The tools are a slim row of tabs, so the window is shorter for the same preview. The brush keys and other tips moved into the tooltips.
- **Clearer update log.** Each change now has a short title over one or two plain sentences, in the panel and on GitHub.
- **GPL-3.0 licence.** Anime Mask is credited to yuhframer. Keep the credit "Anime Mask by yuhframer" and the link in every copy and anything built from the code.

## Panel 2.29 · Engine 1.36 · 15 Dec 2026
- **Only characters keeps close-ups.** A close-up recognised as a character on only some frames is no longer emptied. Things never taken for a character, like a fireball, still go.
- **Only characters keeps a big held prop.** A prop such as a sword blade stays through the shot, and is filled in on frames where the matte had lost it.
- **Job log fix.** It no longer says shots with no character were left alone when things were removed from them.

## Panel 2.28 · Engine 1.35 · 14 Dec 2026
- **Brush keeps thin held things.** Something thin held in front of a removed thing, like a dagger across a creature you removed, is no longer cut off. Real leftovers of the removed thing still go.

## Panel 2.27 · Engine 1.34 · 14 Dec 2026
- **Text behind a character.** When you duplicate a masked layer and take the matte off one copy, Refine Matte follows the copy that still cuts out instead of opening with nothing selected.
- **Warning for slowed-down layers.** Remove Background says when the layer uses Pixel Motion, Frame Mix, Timewarp or Twixtor. Masking the clip at normal speed in a precomp and slowing the precomp gives a better matte.
- **Smoother cut edges on new mattes.** Refine Edge starts at Feather 3 and Contrast 65 instead of 1 and 80. Layers you already masked keep their settings; Reset in Refine Matte uses the new values.

## Panel 2.26 · Engine 1.34 · 14 Dec 2026
- **Refine opens without rendering again.** The Brush starts from the frames the job already rendered, for jobs up to about 4 GB of frames (around 500 at 1080p). They are deleted when Refine closes.

## Panel 2.25 · Engine 1.33 · 14 Dec 2026
- **Less work behind the same mattes.** Brush strokes, Whole character clicks and the follow pass skip repeated work, and Refine no longer searches the Windows temp folder each time it opens and closes.
- **Unused code removed.** Code and comments the panel and engine no longer used are gone.

## Panel 2.24 · Engine 1.32 · 11 Dec 2026
- **Whole character stays on the character.** A click no longer slowly takes in something beside them. Each followed frame is checked against the character found there, and a click takes no longer than before.
- **Click again to correct.** Clicking the same character on a later frame fixes it from there, instead of adding a second click on top.
- **Painted props are kept.** Paint strokes over a Whole character become their own thing, so a held sword you paint in isn't cut away by the check.
- **Hover outline for Whole character.** Hovering shows the outline of the character a click would take, once the Brush has prepared that frame.
- **Drag a box in Whole character.** Drag a box instead of clicking to select what is inside it, such as a held prop or an effect.

## Panel 2.23 · Engine 1.31 · 10 Dec 2026
- **Refine opens faster.** The Brush tool is ready in about 9 seconds instead of 15, and mask jobs start about a second sooner.

## Panel 2.22 · Engine 1.30 · 10 Dec 2026
- **One engine per stroke.** A new stroke no longer starts a second AI engine while the first is busy. The panel stops the old stroke and waits for it.
- **Stroke "Access is denied" fixed.** A stroke no longer fails when the panel reads its progress at the moment the engine updates it.
- **Brush keys.** Ctrl+Z undoes a stroke, X swaps Add and Remove, [ and ] size the brush, O shows or hides the outline, and P / W / E pick Paint, Whole character or Refine edge.

## Panel 2.21 · Engine 1.29 · 10 Dec 2026
- **Best uses less GPU memory.** Its three matting models run as one and share their working memory: 2.35 GB instead of 3.5 GB. Jobs fit better next to After Effects and give the same mattes.
- **One-time setup after updating.** The first job joins the models and optimizes them for your GPU, which takes about 12 minutes. Without the onnx Python package (pip install onnx) the three models load separately, as before.

## Panel 2.20 · Engine 1.28 · 9 Dec 2026
- **Update log.** After an update, the panel shows what changed the first time it opens. The whole log is under Settings > Updates > Update Log, and on GitHub as CHANGELOG.md.

## Panel 2.19 · Engine 1.28 · 9 Dec 2026
- **Follow shot leaves dropped scenery out.** A missing part is filled only where a character is seen on that frame, so scenery beside a character no longer comes back.
- **Only characters drops stray big pieces.** A big piece beside a character (over 3 % of the frame) that the matte keeps on only some frames now goes. Small held things and ones kept throughout, like a sword, stay.
- **Quick double undo in Refine.** An undo cut short by a second quick undo is finished properly, so the undone correction no longer stays on later frames.

## Panel 2.19 · Engine 1.27 · 29 Nov 2026
- **Brush follows what is left too.** When something kept passes in front of something removed (an arm across a character), the cut-off part of the removed thing no longer comes back.
- **No error on a quick close.** Closing Refine Matte the moment it starts getting ready no longer logs an error.

## Panel 2.19 · Engine 1.26 · 26 Nov 2026
- **Safety pass.** The panel only reads its own files when they are plain data, opens debug reports only inside the job's folder, and checks the update repository name. The engine only empties its own temporary frame folders.
- **Release notes through a file.** The updater gets release notes from a file instead of the command line.

## Panel 2.18 · Engine 1.25 · 26 Nov 2026
- **Cleaner edge next to removed things.** With Only characters and Follow shot, the matte next to a removed thing ends at the character's outline.
- **Newest brush stroke wins.** Green over red brings it back.
- **Brush follows the whole shot by default.** Follow is Whole shot, up to 8 seconds each way.
- **Fewer cache prompts.** The panel only offers to clear After Effects' caches (and Undo) when the GPU is well short of room.

## Panel 2.17 · Engine 1.24 · 23 Nov 2026
- **Updates in Settings.** Check for, install and publish new versions from Settings > Updates.
- **Brush sees cuts between similar shots.** A cut between two shots of similar colours is now seen as a cut.
- **Corrections stay on their side.** Brush corrections only change frames on their own side of the first stroke, and undo puts frames back exactly.
- **Repeated undo.** Several quick Undo Last Stroke presses undo that many strokes.
- **Dashes and dots fixed.** They no longer show as "Â·".

## Panel 2.16 · Engine 1.23 · 23 Nov 2026
- **Brush is 3-14 times faster.** Image features are kept for the shot, corrections only redo the frames past them, and frames are written on their own threads.

## Panel 2.15 · Engine 1.22 · 23 Nov 2026
- **Refine edge in the Brush.** For soft edges like hair, using the ViTMatte model.

## Panel 2.14 · Engine 1.21 · 23 Nov 2026
- **Faster first stroke.** It shows in about 0.3 seconds, the preview updates while it is followed, and an orange outline of the cut-out is drawn.
- **Ctrl-drag sets the brush size.** Whole character also fills gaps inside the outline.

## Panel 2.13 · Engine 1.20 · 23 Nov 2026
- **Whole character in the Brush.** Click once on a character to add or remove all of them through the shot.
- **Black and orange layout.** New in panel 2.12: top bar, layer line, Keep and Shot tiles, quality chips, and one button with a time estimate.

## Panel 2.11 · Engine 1.19 · 21 Nov 2026
- **Only characters keeps bodies solid.** It keeps a character's whole body solid and confirms what counts as a character.

## Panel 2.11 · Engine 1.17 · 20 Nov 2026
- **Only characters.** Keeps only the characters and what they hold, dropping everything else on every frame.
- **Follow shot on redrawn shots.** A shot redrawn every frame is followed as one shot.

## Panel 2.10 · Engine 1.16 · 20 Nov 2026
- **Brush on redrawn shots.** The Brush works on shots whose whole picture is redrawn every frame.
- **No accidental strokes.** A press that never became a drag is no longer sent as a stroke, and a stroke painted while the engine is busy waits for it.

## Panel 2.9 · Engine 1.15 · 18 Nov 2026
- **Jobs take 6-13 % less time.** SAM 3 runs beside the three matting models.
- **GPU memory setting.** Choose what happens when After Effects holds too much of the card.

## Panel 2.8 · Engine 1.14 · 16 Nov 2026
- **Follow shot.** Follows each character and kept piece through the shot and fills frames where the matte lost them.

## Panel 2.7 · Engine 1.13 · 15 Nov 2026
- **Python closes after a mask.** It closes as soon as a mask is done; Keep Engine Loaded is off by default.

## Panel 2.6 · Engine 1.13 · November 2026
- **Brush tool in Refine Matte.** Paint to add or remove, and SAM 3 follows the stroke through the shot.

## Panel 2.5 · Engine 1.12 · 13 Nov 2026
- **Recover lost character, one by one.** It brings back each character separately.

## Panel 2.5 · Engine 1.11 · 11 Nov 2026
- **Still scenery dropped.** Scenery joined to a character who barely moves (shelves, pillows, wagons) is dropped.

## Panel 2.5 · Engine 1.10 · 10 Nov 2026
- **Character check drops bars and cars.** Window bars and parked cars go, using reach and motion.

## Panel 2.5 · Engine 1.9 · 10 Nov 2026
- **Recover lost character.** Brings back a character the models lost on dark or blurred frames.

## Panel 2.4 · Engine 1.8 · 10 Nov 2026
- **Steady matte.** Fewer flickering regions from frame to frame.

Versions before these are described in the README.
