# Hands On

![Hands On](images/preview.png)

**Weapon handling for Arma Reforger multiplayer** (formerly Bodycam Reforger). Your rifle is carried, not glued to the
mouse: it sways with your movement, kicks with Arma's own recoil, gets heavier the longer you aim and settles when you
rest it. On foot your view moves softly with your body. Movement, menus, rocket launchers and vehicles stay Arma's.

**[Get it on the Arma Reforger Workshop](https://reforger.armaplatform.com/workshop/F26C9CD1DDF4D30E)** – in game:
Workshop → search "Hands On" → subscribe. Servers list it like any other mod (mod ID `F26C9CD1DDF4D30E`, the same item
as Bodycam Reforger); players download it automatically. Version **2.2.0** – new in 2.2: high ready across
the chest, a much bigger deadzone with a soft edge (also from the hip), close ready on new keys, an on / off switch for
the weapon sway in the admin settings. New in 2.1: camera views – Vanilla, Bodycam
on the chest or Helmetcam on the helmet, and admins can switch each camera off. New in 2.0: edge blur and quieter voices
under fire, wounded arms, carried load, the close ready pose and a view that turns along round the corner; 2.0.6 lets
admins switch off each hold and canting for everyone; in 2.0.7 your view moves softly with your body; 2.0.8 makes every
slider work with a controller, keeps your own settings between games and leaves the view motion off until you turn
it up; 2.0.9 saves them right after each change, even if the game ends with the menu open. All changes:
[Workshop change log](https://reforger.armaplatform.com/workshop/F26C9CD1DDF4D30E/changelog).

![Weapon in hand](images/hands.jpg)

## Sway – the weapon moves with you

- Turning, walking, strafing and leaning move the weapon in your hands; on fast turns it lags and lowers.
- From the hip the same soft sway as aimed, no invisible wall.
- Stop turning and it swings a little past, then settles exactly where you stopped.
- Crouched and prone it calms down; rested on cover or a bipod it stays almost still.

## Recoil – Arma's own, your server's settings

- Every weapon keeps its own Arma recoil – per weapon, stance and aim, Workshop weapons included.
- On top, admins scale kick and climb – for all weapons and per class (rifles, SMGs, MGs, marksman rifles, pistols,
  shotguns, bolt-action rifles). Medium = Arma's recoil.
- Attachments you mount make the weapon heavier, so it kicks a little less (at most 20 %). The magazine and the parts a
  weapon comes with don't count.

## Arm stamina – aiming makes your arms tired

- Aiming uses up arm stamina: fastest standing, slower crouched, prone, rested on cover, slowest lying on a rested bipod.
  Only a bipod that really rests on something counts.
- Under 60 % the weapon swings with your breath – less crouched, prone or rested. Off the sights your arms recover,
  twice as fast in high or close ready or with the weapon lowered.
- **Hold breath** – `Shift` (controller: hold `A`) while aiming: after 0.6 s the aim stands still, as long as your arms
  allow (6 s fresh, 2.4 s tired) or until you fire.
- **Wounded arms** tire faster and hold the breath shorter – from Arma's own arm damage, tourniquets included: an arm at
  70 % health → 1.2× as fast, a tourniquet → 2.4×. Healing takes it back. Arma's health and medical stay untouched.
- **A heavy load** tires the arms a little faster: nothing up to 12 kg, at most 1.4× (a standard rifleman ≈ 1.1×).
- A small arm stamina bar bottom left (not your sprint stamina), hidden when full. Admins can turn it off.

## Under fire

- Bullets passing close to your head blur the edges of your view for a few seconds – the closer and the more, the
  stronger; the centre stays sharp. Behind cover a shot counts less; your own shots and shots from behind don't count.
- Voice chat and radio get quieter, up to 30 % under the heaviest fire; whoever leads the fight hears the team better.
  Gunfire, footsteps and every other sound stay as loud – nobody hears the enemy better.
- Only your own picture and sound change: aim, bullets and recoil stay, nothing goes over the network.
- Both end the moment you die or pass out and don't build up while you are down.

## View motion – your view moves with your body

- On foot and not aiming, your first-person view gives a little at each step – more when running, less crouched –
  and leans into starting, stopping, side steps and quick turns.
- It dips after a fall, nods when you jump, climb, change weapon or magazine, sways slowly while you reload and breathes
  when you stand still – faster when you are out of breath.
- Every motion runs through a soft, well damped spring: it flows and barely shows (walking tilts the view about a
  quarter of a degree).
- Aimed, nothing of this moves your view: hold breath still makes the aim completely still. Only your own picture
  moves – aim, bullets and what others see stay the same.
- Off by default: each player turns it up for himself (Settings → Controls → "Hands On - Keys" → "View motion on
  foot").

## Camera views – Vanilla, Bodycam, Helmetcam

- Each player picks his camera in Settings → Controls → "Hands On - Keys" → **Camera**: Vanilla (Arma's view, the
  default), Bodycam on the chest or Helmetcam on the right of the helmet. There is no key for it.
- On foot and not aiming, the picture glides softly to the camera. The Bodycam has a wide-angle lens (105°), sits just
  under your eyes and points a little up, so the weapon sits low and you see over its sight. The Helmetcam uses Arma's
  widest field of view. No lens effects.
- Aiming down sights, vehicles and what other players see stay Arma's.
- Admins switch Bodycam and Helmetcam off, each on its own: a player using it goes back to Vanilla at once, and the
  Camera row offers only what is allowed. Switched on again, his pick is back.

## Attachments – pros and cons

- Brakes, compensators and suppressors keep their own recoil effect, at most 20 % less.
- Angled foregrips steady the aim a little; stocks slow arm fatigue.
- A suppressor makes the weapon front-heavy and tires the arms faster; an under-barrel launcher or a bipod makes it
  sway more.

## Poses – every player sees them

| Pose | Keyboard | Controller | |
|---|---|---|---|
| **High ready** | `Ctrl + Mouse 5` | `RB + R3` | across the chest, muzzle up; looking far up or down it glides back to the normal hold |
| **Close ready** | `Ctrl + Mouse 4` | `RB + L3` | pulled in at the chest, muzzle down – for indoors |
| **Blind fire over the head** | `Ctrl + X` | `RB + Y` | lean to fire round the left or right corner |
| **Blind fire round the corner** | `Shift + Mouse 5` | `RB + D-pad left` | across the body round the left corner; your view turns along |
| **Point shooting** | `Ctrl + Middle mouse` | `RB + A` | canted at the hip for quick close shots |
| **Canted carry** | `Alt + Middle mouse` | `RB + View` | tilted low in view, to walk with |
| **Canting** | `Alt + Mouse 5` / `Alt + Mouse 4` | `RB + X` / `RB + B` | tilts the weapon 30° left / right |

Combine them: lean in any pose, cant + lean the same way reaches further out; the cant keys pick the side for point
shooting and the canted carry. Aiming ends any pose. The support hand stays on its grip. In high and close ready the
trigger brings the weapon up first and holds the shot.

## Controls

![Controls](images/controls.jpg)

Every key has a keyboard and a controller default (`RB` is the modifier). Each player rebinds everything in
**Settings → Controls → "Hands On - Keys"** – no admin rights needed.

Below the keys each player sets – with mouse or controller, saved right after each change and kept from one game to the
next:

- **Deadzone** (off by default), one switch for aiming (iron sights, red dots, holo sights) and one for the hip – small
  mouse moves move the weapon in the picture and only a bigger one turns the view; towards the edge the view takes over
  smoothly. 2° sideways and 0.6° up and down by default, adjustable up to 35° and 20°. Scopes are unchanged.
- **Edge blur under fire** (on by default).
- **Blind fire round the corner: turn the view** (on by default).
- **View motion on foot** (0 % = off by default) – turn it up for a view that moves with your body.
- **Camera** (Vanilla by default) – Bodycam or Helmetcam, if your server allows them.

Only your own view changes – the bullets still go where the sight points, and other players see nothing
different.

## Server settings – admins only

![Server settings](images/admin_settings.jpg)

Pause menu → **Hands On**. Only admins see it (the host, `#login` or the server's admin list).

- Every setting explains what it does and its default. 0 % switches a feature off.
- Recoil preset Light / Medium / Heavy (Medium = Arma's recoil, Light 30 % less, Heavy 30 % more), or kick and climb per
  weapon class. "Hands On recoil" Off = Arma's plain recoil.
- **Weapon sway** on / off and its strength (0–200 %), the same for every player.
- Weapon physics, posture and rest, cant angle, hold-breath time, arm fatigue, hit reaction, stress and voices
  under fire (the quieter voices are set only here, for everyone), wounded arms, carried load, whether Bodycam
  and Helmetcam are allowed and more.
- Each hold can be switched off on its own – canting, high ready, close ready, point shooting, canted carry
  and blind fire – at once for everyone; the server checks it too. Every pose can be moved for everyone (one switch
  turns all offsets off), and a slider that does nothing while what it needs is off is greyed out.
- Saved on the server, kept after a restart, sent to every player – late joiners included. A cut-off save or an
  oversized file keeps every value it can read, and the log says what was skipped.

## Multiplayer

- Hit registration stays Arma's: bullets leave where your barrel points, also in blind fire. Tested on a dedicated
  server with two players: server and client agree on every shot.
- Poses and canting reach every player. The sway, the edge blur, the quieter voices, the view motion and the camera
  run only on your own PC.

## Compatibility

- Workshop weapons: tested with 2,852 – firearms on Arma's weapon bases and ones built from scratch get its handling.
  Their attachments get the same pros and cons as Arma's.
- Rifles that fire from a muzzle of their own beside Arma's get it too.
- Hands On has its own key set: a mod that replaces Arma's weapon key list can't switch its keys off.
- Under-barrel launchers get it all; rocket launchers keep Arma's handling, lock-on included.
- Other sway, recoil or pose mods stack with it – not recommended together.

## Deutsch

Waffenhandling für Arma Reforger Multiplayer (früher Bodycam Reforger): Die Waffe schwankt mit deiner Bewegung, schlägt
mit Armas eigenem Rückstoß aus, wird beim langen Zielen schwer (Arm-Ausdauer, Atem anhalten mit `Shift`) und kommt
aufgelegt oder auf dem Zweibein zur Ruhe. Verletzte Arme und schweres Gepäck machen beim Zielen schneller müde. Unter
Beschuss verschwimmen die Bildränder kurz, und Sprachchat und Funk werden leiser – Schüsse und Schritte bleiben gleich
laut. Anbauteile haben Vor- und Nachteile. Zu Fuß bewegt sich dein Blick sanft mit dem Körper – bei jedem Schritt, beim
Anfahren und Bremsen, nach Stürzen und beim Atmen im Stand; beim Zielen bleibt er ruhig. Posen, für alle Spieler
sichtbar: High Ready, Close Ready, Blind Fire über den Kopf und um die Ecke (der Blick dreht mit), Point
Shooting, schräge Trageweise und Kanten – kombinierbar mit Lehnen. Jede Taste hat eine Tastatur- und
Controller-Belegung; jeder Spieler belegt sie selbst um unter Einstellungen → Steuerung → „Hands On - Keys“ und schaltet
dort Deadzone, Rand-Unschärfe, leisere Stimmen und den mitdrehenden Blick ein oder aus, stellt die Blickbewegung ein und
wählt die Kamera: Vanilla, Bodycam an der Brust (Weitwinkel, die Waffe liegt tief im Bild) oder Helmetcam am Helm.
Admins stellen im Pausemenü unter „Hands On“ alles für alle Spieler ein (Rückstoß-Preset Leicht / Mittel / Schwer,
Mittel = Armas Rückstoß) und können jede Haltung sowie Bodycam und Helmetcam einzeln abschalten. Die Trefferabfrage bleibt Armas – die Kugeln gehen
genau dahin, wo dein Lauf zeigt, auch auf dem Server. Mod im Spiel unter **Workshop → „Hands On“**.

## License

© 2026 VAST-ON-GIT-OPENSOURCE. The mod "Hands On" (formerly "Bodycam Reforger"), this page, its texts and images:
**all rights reserved** – no reuploads, edits or redistribution.

Not affiliated with Bohemia Interactive (Arma Reforger).
