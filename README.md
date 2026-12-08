# SproutJar 105 – sprouting lid and draining stand for 105 mm screw-top jars

![SproutJar 105](images/00_hero_tank_stand.jpg)

**Update, December 8, 2026:** New: tank stand, now printed and tested. It catches the drips.  
*Neu: Die Abtropfwanne ist jetzt gedruckt und getestet, sie fängt die Tropfen auf.*

**Test first:** print the tiny test ring for your jar (about 20 minutes, under 15 g) and check the thread before printing the lid and stand. 105 mm jar, Mason Wide or Mason Regular: `sproutjar105_test_ring.stl`, `sproutjar_mason_wide_test_ring.stl`, `sproutjar_mason_regular_test_ring.stl`.  
Need another jar size? Open an issue here on GitHub with your jar's opening diameter (outside of the thread) and we'll take a look.  
*Zuerst testen: den kleinen Testring für das eigene Glas drucken (rund 20 Minuten, unter 15 g) und das Gewinde prüfen, bevor Deckel und Ständer gedruckt werden. Anderes Glas? Einfach ein Issue hier auf GitHub mit dem Außendurchmesser des Gewindes schicken, wir schauen es uns an.*

![Tank stand, side view](images/18_photo_tank_stand_side.jpg)

Turn a large glass jar with a 105 mm threaded neck into a sprouting jar. A knurled screw ring holds a
removable sieve insert (fine or coarse mesh), and a tilted stand keeps the jar upside down at 45°,
so the rinse water drains off while air reaches the sprouts. Our first batch was broccoli sprouts.
Tested on one jar so far; please check that your jar's thread matches before you print everything.

| Folder | Content |
|---|---|
| [`stl/`](stl) | all printable parts as STL |
| [`3mf/`](3mf) | the Bambu Studio projects we printed from (X1 Carbon, 0.4 mm nozzle) |
| [`images/`](images) | photos, renderings and the dimension drawing |

## Does it fit my jar?

| | |
|---|---|
| **Made for** | glass jars with an external thread of **105 mm major (outside) diameter**, right-hand, single start, **pitch 4.8 mm**. On our jar the 105 mm were measured with a caliper; the pitch was chosen with a fit test of four printed test rings (4.2 / 4.8 / 5.4 / 6.0 mm), and 4.8 mm screwed on cleanly |
| **Tested on** | one jar only. Thread depth and profile of other jars may differ; the ring has 0.5 mm radial and 0.25 mm axial play per flank built in. If unsure, print the test ring `stl/sproutjar105_test_ring.stl` first and try it before printing the rest |
| **Stand** | sized for a jar body of roughly Ø 110 mm and roughly 190 mm length (estimated for our jar, not measured); other jar sizes are untested |
| **Does not fit** | lug (twist-off) closures and any other thread diameter or pitch. North American Mason jars have their own files, see the section below |

Measure your jar before you print: the thread major diameter with a caliper, and the pitch as the
distance between two thread crests (or lay a ruler along the neck over five turns and divide by 5).

## North American Mason jars (Wide Mouth / Regular Mouth)

Same screw ring and sieve design as the 105 mm version, resized for the two common North American Mason jar sizes. The 105 mm version is printed and in use here; **the Mason versions have not been tested on a real Mason jar yet**, because we do not have any. Please print the test ring first, and we would love to hear how it fits.

| | Wide Mouth | Regular Mouth |
|---|---|---|
| Jar thread, outside diameter | about 86 mm (modelled 85.85 mm) | about 70 mm (modelled 69.85 mm), finish 70-450 |
| Pitch | 6.35 mm (4 threads per inch), single start, right-hand | 6.35 mm (4 threads per inch), single start, right-hand |
| Screw ring thread | groove Ø 86.85, crests Ø 83.6 | groove Ø 70.85, crests Ø 67.6 |
| Screw ring | `stl/sproutjar_mason_wide_screw_ring.stl`, Ø 97.3 × 20 | `stl/sproutjar_mason_regular_screw_ring.stl`, Ø 81.3 × 20 |
| Sieve insert, fine mesh 0.8 mm | `stl/sproutjar_mason_wide_sieve_fine_0.8mm.stl`, Ø 82.8 × 2.4 | `stl/sproutjar_mason_regular_sieve_fine_0.8mm.stl`, Ø 66.8 × 2.4 |
| Sieve insert, coarse mesh 2.0 mm | `stl/sproutjar_mason_wide_sieve_coarse_2.0mm.stl`, Ø 82.8 × 2.4 | `stl/sproutjar_mason_regular_sieve_coarse_2.0mm.stl`, Ø 66.8 × 2.4 |
| Test ring (same thread as the screw ring) | `stl/sproutjar_mason_wide_test_ring.stl`, body Ø 96.1 × 10, 96.9 across the raised label | `stl/sproutjar_mason_regular_test_ring.stl`, body Ø 80.1 × 10, 80.9 across the raised label |

- The thread values are derived from one published 70-450 closure drawing, published CAD data and measurements and fit tests by other makers; none comes from our own jar. The Wide Mouth pitch is the least certain value.
- **Print the test ring first** and screw it onto your jar. If it runs on smoothly and sits snug, print the ring and the sieves. If it is too tight or too loose, please tell us.
- Print settings as above (0.20 mm layers, 3 walls, 15 % infill, no supports). The screw ring prints top face down like the 105 mm ring. Slicer estimate for all eight Mason parts on one plate: about 5 h 45 min and 110 g (not printed by us yet).
- The sieves carry an English label on the rim: FINE 0.8 or COARSE 2.0, followed by W (Wide Mouth) or R (Regular Mouth). The sieve rests on the inner ledge of the ring, and the rim of the jar presses it in place.
- The open draining stand is sized for our 105 mm jar. For Mason jars, use the tank stand versions below.

## Tank stand (second option)

The same tilted stand, with the space between the legs closed by a floor and walls: a small tank right
under the lid catches the rinse water, so the jar needs no plate underneath and no trip to the sink.
The inside has rounded corners, so it is easy to empty and wipe clean. Thanks to Joe for the idea! We have now printed the 105 mm version and tested it: the drips land in the tank.

| | 105 mm jar | Mason Wide Mouth | Mason Regular Mouth |
|---|---|---|---|
| File | `sproutjar105_tank_stand.stl` | `sproutjar_mason_wide_tank_stand.stl` | `sproutjar_mason_regular_tank_stand.stl` |
| Holds | the 105 mm screw ring | the Wide Mouth screw ring | the Regular Mouth screw ring |
| Size (mm) | 137.4 × 130 × 128.7 | 143.1 × 130 × 124.9 | 147.3 × 130 × 118.9 |
| Tank, inside (mm) | 129.9 × 65, rim 19 high | 135.6 × 65, rim 19 high | 139.8 × 55, rim 19 high |
| Usable volume | about 110 ml | about 115 ml | about 100 ml |
| Slicer estimate | 5 h 23 min, 153 g | 5 h 37 min, 160 g | 5 h 13 min, 149 g |

- Print it on its feet like the open stand, no supports, 5 mm brim. Use 6 walls and 12 solid bottom
  layers, so the tank stays watertight.
- The Mason versions are sized for a typical 1 quart jar (body about Ø 104 mm Wide Mouth, Ø 98 mm
  Regular Mouth). If your jar sits differently, we would love to hear about it.
- Empty the tank after rinsing and let it dry, standing water is no friend of sprouts.

## Parts

| Part | File | Size (mm) | Material we used |
|---|---|---|---|
| Screw ring | `stl/sproutjar105_screw_ring.stl` | Ø 116.4 × 20, opening Ø 88 | PLA Matte, green |
| Sieve insert, fine mesh 0.8 mm (cress, alfalfa, broccoli, rocket) | `stl/sproutjar105_sieve_fine_0.8mm.stl` | Ø 101.4 × 2.4 | PLA Matte, ivory white |
| Sieve insert, coarse mesh 2.0 mm (mung beans, lentils, chickpeas) | `stl/sproutjar105_sieve_coarse_2.0mm.stl` | Ø 101.4 × 2.4 | PLA Matte, ivory white |
| Draining stand | `stl/sproutjar105_draining_stand.stl` | 137.4 × 130 × 128.7 | PLA Matte, green |
| Test ring (same thread as the screw ring) | `stl/sproutjar105_test_ring.stl` | Ø 115.2 × 7.5 (116.0 across the label), about 19 min, 12.6 g, no brim | PLA Matte |

The sieves carry a small engraved label on the rim: `FEIN 0,8` and `GROB 2,0` (German for fine and
coarse). The screw ring has six shallow grooves in its top face, so water can still run off when the
jar stands upside down on a flat plate instead of the stand.

![dimension drawing](images/11_dimension_drawing.png)

## Print settings

All projects in [`3mf/`](3mf) are the ones we printed on a Bambu Lab X1 Carbon with a 0.4 mm nozzle:
0.20 mm layers, 3 walls, 15 % infill, outer walls at 60 mm/s, **no supports**.

| Project | Slicer estimate | Filament | Notes |
|---|---|---|---|
| `sproutjar105_screw_ring_x1c_pla_matte.3mf` | 1 h 59 min | 40 g | printed top face down on the bed |
| `sproutjar105_sieves_fine_coarse_x1c_pla_matte.3mf` | 1 h 04 min | 19 g | both sieves on one plate |
| `sproutjar105_draining_stand_x1c_pla_matte.3mf` | 3 h 47 min | 89 g | 5 mm brim (outer only), the feet are narrow |
| **Total** | **about 6 h 50 min** | **about 150 g** | |

Print orientation: the screw ring with its top face (the side with the drain grooves) on the bed, the
sieves flat, the stand on its feet as it stands on the table. Units are millimetres. Remove the brim
of the stand cleanly and check the sieve openings in the slicer preview: the 0.8 mm mesh needs a
0.4 mm nozzle and a well calibrated printer, otherwise the openings close up.

## How to use it

1. Put the seeds into the jar. Drop the sieve insert into the screw ring (either side up, it rests on
   the inner ledge) and screw the ring onto the jar.
2. Soak the seeds, pour the water off through the sieve.
3. Set the jar upside down into the stand. Rinse and drain two or three times a day.
4. To clean, unscrew the ring and lift the sieve out.

## Food contact

These parts touch food and water, and sprouts grow in a warm, moist environment where germs multiply
easily. A finished FDM print is **not** food safe just because the filament is: layer lines and
fine mesh openings are hard to clean, and colourants, additives and the nozzle also matter. We make no
claim that these parts are food safe. If you print them for food use, choose a filament whose
manufacturer states food contact suitability, print with a clean nozzle and extruder path suited for
food contact (for example a stainless steel nozzle, no leftovers of other materials), clean the parts by hand right after every use (PLA
softens in a hot dishwasher), let them dry completely, and replace them as soon as they show cracks,
rough spots or discolouration.

## Photos

| | |
|---|---|
| ![three-quarter view](images/02_photo_three_quarter.jpg) | ![side view](images/03_photo_side.jpg) |
| Broccoli sprouts draining at 45° | Side view: the ring rests in the cradle of the stand |
| ![front view](images/04_photo_front.jpg) | ![back view](images/05_photo_back.jpg) |
| Front view: knurled screw ring with the sieve inside | Back view: jar bottom up |

Renderings: [sieve inserts](images/06_render_sieve_inserts.png),
[fine mesh detail](images/07_render_fine_mesh_detail.png),
[screw ring top](images/08_render_screw_ring_top.png),
[screw ring thread side](images/09_render_screw_ring_thread_side.png),
[lid on a jar](images/10_render_lid_on_jar.png),
[tank stand 105 mm](images/14_render_tank_stand_105.png),
[tank stand Mason Wide](images/15_render_tank_stand_mason_wide.png),
[tank stand Mason Regular](images/16_render_tank_stand_mason_regular.png),
[tank from above](images/17_render_tank_stand_empty_top.png).

## Kurzfassung auf Deutsch

Sprossendeckel und Abtropfständer für große Schraubgläser mit **105 mm Gewinde-Außendurchmesser,
Steigung 4,8 mm** (rechtsgängig, eingängig). Ein gerändelter Schraubring hält einen herausnehmbaren
Siebeinsatz (fein 0,8 mm für Kresse, Alfalfa, Brokkoli; grob 2,0 mm für Mungbohnen, Linsen,
Kichererbsen). Der Ständer hält das Glas mit 45° kopfüber, damit das Spülwasser abläuft.

**Gemacht für:** Gläser mit 105 mm Gewinde-Außendurchmesser (gemessen) und 4,8 mm Steigung (mit
Probedrucken ermittelt), getestet an einem einzigen Glas; Ständer für einen Glaskörper von grob
Ø 110 × 190 mm (geschätzt). Im Zweifel zuerst den Testring drucken und probieren.
**Passt nicht für:** Twist-off-Deckel (Nockengewinde), andere Gewindedurchmesser oder
Steigungen. Gedruckt aus PLA Matt auf einem Bambu Lab X1 Carbon, 0,20 mm, 3 Wände, 15 % Füllung,
ohne Stützen; der Ständer braucht einen Brim (5 mm). Zusammen rund 6 h 50 min und 150 g Filament.
Ein FDM-Druck ist nicht automatisch lebensmittelecht: Filament mit Herstellerfreigabe für
Lebensmittelkontakt wählen, mit sauberer, für Lebensmittel geeigneter Düse drucken (etwa Edelstahl), nach jeder Nutzung von Hand reinigen, ganz trocknen lassen, nicht in den
heißen Geschirrspüler und bei Rissen oder rauen Stellen neu drucken.

**Nordamerikanische Mason Jars:** eigene Dateien für Wide Mouth (rund 86 mm) und Regular Mouth (rund 70 mm, Finish 70-450), Steigung 6,35 mm, je Schraubring, Sieb fein und grob sowie Testring. Gleiche Grundkonstruktion wie die erprobte 105-mm-Version; die Mason-Passform ist noch nicht erprobt: zuerst den Testring drucken und aufschrauben, Rückmeldung zur Passung ist willkommen.

**Abtropfwanne als zweite Option:** derselbe schräge Ständer, zwischen den Beinen mit Boden und Wänden geschlossen, darunter fängt eine kleine Wanne das Spülwasser auf (rund 100 bis 115 ml, runde Innenecken). Passt für das 105-mm-Glas sowie für Mason Wide Mouth und Regular Mouth (ausgelegt für ein übliches 1-Quart-Glas). Druck auf den Füßen ohne Stützen, 5 mm Brim, 6 Wände und 12 volle Bodenlagen, damit die Wanne dicht bleibt. Die Wanne nach dem Spülen leeren und trocknen lassen.

## Licence

© 2026 Bertlab. 3D models (`stl/`), project files (`3mf/`), photos, renderings and drawings
(`images/`) and this README are licensed under
[CC BY-NC-SA 4.0](LICENSE): share and adapt for non-commercial use, with attribution, under the same
licence.
