<div align="center">

<img src="media/banner.png" alt="RVGL Track Importer: race tracks from other games for RVGL" width="100%">

<p>
  <a href="https://github.com/6up3r/rvgl-track-importer-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/6up3r/rvgl-track-importer-releases?label=release&style=for-the-badge&color=f5a623"></a>
  <a href="https://github.com/6up3r/rvgl-track-importer-releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/6up3r/rvgl-track-importer-releases/total?style=for-the-badge&color=e8502a"></a>
  <img alt="Windows" src="https://img.shields.io/badge/Windows-x64%20%C2%B7%20x86%20%C2%B7%20ARM64-0078D4?style=for-the-badge&logo=windows&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-AppImage-FCC624?style=for-the-badge&logo=linux&logoColor=black">
  <img alt="macOS" src="https://img.shields.io/badge/macOS-Apple%20Silicon%20%C2%B7%20Intel-111111?style=for-the-badge&logo=apple&logoColor=white">
</p>

<b>Your own game disc in, RVGL tracks out.</b><br>
Read the disc, browse its circuits, see each one exactly as RVGL will draw it, export it in one click and race it against CPU cars.

<p>
  <a href="#-download"><b>Download</b></a> ·
  <a href="#-what-it-does"><b>What it does</b></a> ·
  <a href="#-supported-games"><b>Games</b></a> ·
  <a href="#-a-tour-of-the-app"><b>Tour</b></a> ·
  <a href="#-reporting-a-problem"><b>Report</b></a> ·
  <a href="#-faq"><b>FAQ</b></a>
</p>

<img src="media/hero.gif" alt="One second of each of the 24 games' converted tracks raced in RVGL, oldest game first: Ridge Racer, Destruction Derby, Ridge Racer Revolution, The Need for Speed, Destruction Derby 2, Need for Speed II, TOCA Touring Car Championship, Gran Turismo, Need for Speed III: Hot Pursuit, R4: Ridge Racer Type 4, Ridge Racer High Spec Ver., TOCA 2 Touring Cars, Rollcage, Need for Speed: High Stakes, Test Drive 6, Gran Turismo 2, NASCAR Rumble, Rollcage Stage II, Need for Speed: Porsche Unleashed, Destruction Derby Raw, TOCA World Touring Cars, RC Revenge, RC Revenge Pro, F1 2000 - Championship Edition" width="800">

</div>

> [!NOTE]
> An early version: some tracks may still show bugs. [Reporting them](#-reporting-a-problem) is how they get fixed.

## 🏁 What it does

<table>
  <tr>
    <td align="center" width="33%"><h3>💿 1. Open your disc</h3>A disc image (<code>.cue</code>/<code>.bin</code>, <code>.iso</code>, <code>.img</code>), the CD in the drive or a folder of the disc's files. The app ships no game data.</td>
    <td align="center" width="33%"><h3>🔍 2. Pick a track</h3>Every race circuit on the disc, shown in a real-time preview as RVGL will draw it: <b>367 tracks</b> from the 24 supported games.</td>
    <td align="center" width="33%"><h3>🏎️ 3. Export to RVGL</h3>The world with the game's textures and colours, its walls, a start grid for RVGL's 16 cars, the race data the CPU cars drive by, pickups, replay cameras, the game's sky and its pictures, straight into RVGL's <code>levels</code> folder.</td>
  </tr>
</table>

## 🎮 Supported games

Twenty-four games and 367 tracks, the twin of [RVGL Car Importer](https://github.com/6up3r/rvgl-car-importer-releases), which converts cars of these games at the same scale. Every track is scaled to the size of RVGL's cars, so a circuit keeps its proportions without being needlessly huge to race; a slider makes it larger if you want it so.

<table>
  <tr>
    <td width="33%" valign="top"><img src="media/rr.gif" alt="Ridge Racer's Beginner / Mid-Level course in RVGL: a red car starts from the ramp beside the packed grandstand and races down between the skyscrapers" width="100%"><h3>Ridge Racer</h3><sub>PlayStation · Europe SCES-00001, Japan SLPS-00001, USA SCUS-94300</sub><br><br>
      The course in its <b>2 layouts</b>: the short one of Beginner and Mid-Level and the long one of High-Level and T.T.
      <ul>
        <li>the hotel, the skyscrapers, the lighthouse, the billboards and the flyovers where the game places them</li>
        <li>started on the ramp, as in the game</li>
        <li><b>the game's own reverse</b>, its extra races run from the beach</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/dd.gif" alt="Destruction Derby's Speedway I in RVGL: a blue-and-white car follows the pack between red-and-white walls, past the crowded grandstands" width="100%"><h3>Destruction Derby</h3><sub>PlayStation · Europe SCES-00008, USA SCUS-94302</sub><br><br>
      <b>11 tracks</b>: both layouts of Speedway, Crossover, Ocean Drive, Cactus Creek and City Heat, and Ruined Monastery.
      <ul>
        <li>the layouts laid out by the game's own setup code</li>
        <li><b>the game's own reverse</b> on ten of them</li>
        <li>the night of Crossover, Cactus Creek and City Heat; the two arenas are left out</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/rrr.gif" alt="Ridge Racer Revolution's Novice course in RVGL: a red car leaves the lit tunnel for the seaside road, between palm trees and beach huts" width="100%"><h3>Ridge Racer Revolution</h3><sub>PlayStation · Europe SCES-00242, Japan SLPS-00150, USA SLUS-00214</sub><br><br>
      All <b>5 courses</b>: Novice, Intermediate, Expert and the two extra courses.
      <ul>
        <li><b>the game's own reverse race</b> on each</li>
        <li>the buildings, gantries and signs along the road, each direction its own</li>
        <li>the grandstands of the start straight with their crowd</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/nfs1.gif" alt="The Need for Speed's Rusty Springs in RVGL: a car starts with the pack and drives under the gantry onto a desert road with red cliffs and cacti" width="100%"><h3>The Need for Speed</h3><sub>PlayStation · Europe SLES-00223, USA SLUS-00204</sub><br><br>
      <b>15 tracks</b>: the circuits Rusty Springs, Autumn Valley, Vertigo Ridge and Lost Vegas, the hidden Lunar Springs and Oasis Springs, and City, Coastal and Alpine in three segments each.
      <ul>
        <li>the open-road segments as <b>RVGL sprint tracks</b>, one run from end to end</li>
        <li>the waterfalls run, the flags wave, the neon signs flash</li>
        <li>every track raced the other way too</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/dd2.gif" alt="Destruction Derby 2's Pine Hills Raceway in RVGL: a white car takes a banked turn and runs under the Wild Bill's gantry" width="100%"><h3>Destruction Derby 2</h3><sub>PlayStation · Europe SLES-00299, USA SCUS-94350</sub><br><br>
      All <b>7 race circuits</b>, from Pine Hills Raceway to S.C.A. Motorplex.
      <ul>
        <li>the pit lanes open to drive, a lap through them still counted</li>
        <li>trees and spectators turned towards the camera as the game turns them</li>
        <li>every circuit raced the other way too; the bowls are left out</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/nfs2.gif" alt="Need for Speed II's Monolithic Studios in RVGL: a black car leaves a studio tunnel past a blue ring of planets, towards a film set of green and red towers" width="100%"><h3>Need for Speed II</h3><sub>PlayStation · Europe SLES-00658, USA SLUS-00276</sub><br><br>
      All <b>7 circuits</b>: Proving Grounds, Outback, North Country, Pacific Spirit, Mediterraneo, Mystic Peaks and Monolithic Studios.
      <ul>
        <li>its trains, boats, windmills, shuttles and flying cars move</li>
        <li>every circuit raced the other way too, which the game never does</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/toca.gif" alt="TOCA Touring Car Championship's Donington GP in RVGL: a red-and-white car starts in the pack on the straight with blue-and-white kerbs" width="100%"><h3>TOCA Touring Car Championship</h3><sub>PlayStation · Europe SLES-00376; TOCA Championship Racing, USA SLUS-00611</sub><br><br>
      All <b>10 circuits</b>: the nine of the 1997 British championship and the secret Lavaland.
      <ul>
        <li>the pit lanes open to drive, a lap through them still counted</li>
        <li>the game's sky dome and its light, measured circuit by circuit</li>
        <li>every circuit raced the other way too</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/gt1.gif" alt="Gran Turismo's High Speed Ring in RVGL: a red car and its rivals leave the chequered start line between sponsor boards and grandstands" width="100%"><h3>Gran Turismo</h3><sub>PlayStation · Europe SCES-00984, USA v1.0 SCUS-94194</sub><br><br>
      All <b>11 circuits</b>: the ten courses and the Test Course.
      <ul>
        <li><b>the game's own «II»</b> as the Reversed mode of each of the ten courses</li>
        <li>the trees and the billboards as the game draws them</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/nfs3.gif" alt="Need for Speed III's Atlantica in RVGL: a yellow car races through a white seaside city, between palm trees and the water" width="100%"><h3>Need for Speed III: Hot Pursuit</h3><sub>PlayStation · Europe SLES-01154, USA SLUS-00620</sub><br><br>
      All <b>14 tracks</b>: the nine of the game, from Hometown to Empire City, and the five bonus tracks, from The Room to Scorpio-7.
      <ul>
        <li>Atlantica's airship and monorails, Empire City's trains and helicopters, The Summit's cable cars move</li>
        <li>every track raced the other way too</li>
      </ul></td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%" valign="top"><img src="media/r4.gif" alt="R4's Wonderhill in RVGL: a yellow car starts at dusk side by side with two rivals and reaches the cable-stayed bridge" width="100%"><h3>R4: Ridge Racer Type 4</h3><sub>PlayStation · Japan SLPS-01800, USA SLUS-00797, Europe SCES-01706</sub><br><br>
      All <b>8 courses</b>, from Helter Skelter to Shooting Hoops.
      <ul>
        <li>each course at the scale of the cars the twin app converts</li>
        <li>every course raced the other way too, which the game never does</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/rrhs.gif" alt="Ridge Racer High Spec Ver.'s Beginner / Mid-Level course in RVGL: a red-and-green car runs along green cliffs and over the cable-stayed bridge" width="100%"><h3>Ridge Racer High Spec Ver.</h3><sub>PlayStation · Japan SLPS-01801 (R4's bonus disc)</sub><br><br>
      Ridge Racer's course redrawn, in the same <b>2 layouts</b>.
      <ul>
        <li>started on the ramp, as in the game, with <b>the game's own reverse</b></li>
        <li>without the game's own sky: choose one of RVGL's five</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/toca2.gif" alt="TOCA 2's Thruxton in RVGL: a car passes the pack in the first corner and leads through open green fields" width="100%"><h3>TOCA 2 Touring Cars</h3><sub>PlayStation · Europe SLES-01542; TOCA 2 Touring Car Challenge, USA SLUS-00996</sub><br><br>
      All <b>15 circuits</b>: the eleven layouts of the 1998 British championship, Oulton Park's Island among them, and the four bonus circuits.
      <ul>
        <li>the pit lanes open to drive, a lap through them still counted</li>
        <li>every circuit raced the other way too</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/rollcage.gif" alt="Rollcage's G-Force in RVGL: a green car races through a blue, icy rock tunnel" width="100%"><h3>Rollcage</h3><sub>PlayStation · USA SLUS-00800</sub><br><br>
      <b>15 tracks</b>: fourteen of the game's race tracks and a circuit no menu lists.
      <ul>
        <li>raced on the floor of the game's tubes</li>
        <li>eleven of them the other way too; four have a jump that only goes one way</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/nfs4.gif" alt="High Stakes' Kindiak Park in RVGL: the race starts beside a steam train that runs along the forest road" width="100%"><h3>Need for Speed: High Stakes</h3><sub>PlayStation · USA SLUS-00826, Europe (Road Challenge) SLES-01788, SLES-01789</sub><br><br>
      All <b>10 circuits</b>: Landstrasse, Route Adonf, Kindiak Park, Durham Road, Celtic Ruins, Dolphin Cove, Snowy Ridge and the three Raceways.
      <ul>
        <li>Kindiak Park's trains, Route Adonf's balloons and Snowy Ridge's cable cars move</li>
        <li>the normal version of each, not its weather or night one</li>
        <li>every circuit raced the other way too</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/td6.gif" alt="Test Drive 6's Paris in RVGL: a blue Viper with white stripes turns with the pack and drives under the Eiffel Tower" width="100%"><h3>Test Drive 6</h3><sub>PlayStation · USA SLUS-00839</sub><br><br>
      All <b>17 courses</b>: Paris, New York, Rome, Hong Kong and London, and twelve circuits, from Pelton Raceway to the Caribbean.
      <ul>
        <li>the five cities as <b>RVGL sprint tracks</b>, with their side streets raced</li>
        <li><b>the game's own backward race</b> on each, with its own light, sky and textures</li>
        <li>the traffic, the police and what cars knock over are left out</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/gt2.gif" alt="Gran Turismo 2's Rome Short Course in RVGL: a red car on the street circuit past trees, sponsor boards and the Colosseum" width="100%"><h3>Gran Turismo 2</h3><sub>PlayStation · disc 2 · Europe SCES-12380, Japan SCPS-10117, USA SCUS-94488 v1.0, v1.1, v1.2</sub><br><br>
      <b>28 courses</b>: the 27 closed courses and Pikes Peak Hill Climb.
      <ul>
        <li><b>the game's own Reverse</b> on 25 courses</li>
        <li>Pikes Peak as an <b>RVGL sprint track</b>, the Downhill as its Reversed mode</li>
        <li>the road split finely enough for RVGL's pickup lights</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/nrumble.gif" alt="NASCAR Rumble's Copper Canyon in RVGL: a yellow stock car runs between red rocks and pines into a green-tiled tunnel" width="100%"><h3>NASCAR Rumble</h3><sub>PlayStation · USA SLUS-01068</sub><br><br>
      All <b>21 tracks</b>: three in each of the six regions and the three Bonus ones.
      <ul>
        <li>the shortcuts open to drive</li>
        <li>its objects turn and its water runs</li>
        <li>every track raced the other way too, which the game never does</li>
        <li>the power-ups and what cars break through are left out</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/rollcage2.gif" alt="Rollcage Stage II's Full Force in RVGL: a yellow car and its rivals cross a red canyon under a crimson sky" width="100%"><h3>Rollcage Stage II</h3><sub>PlayStation · USA SLUS-00867</sub><br><br>
      <b>19 race courses</b> of the game's twenty.
      <ul>
        <li>raced on the floor of the game's tubes</li>
        <li>fifteen of them the other way too; four have a drop or a jump that only goes one way</li>
      </ul></td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%" valign="top"><img src="media/nfs5.gif" alt="Porsche Unleashed's Riviera in RVGL: an orange car in traffic on a harbour road between the sea and ochre buildings" width="100%"><h3>Need for Speed: Porsche Unleashed</h3><sub>PlayStation · USA SLUS-01104, Europe (Porsche 2000) SLES-02689, SLES-02700</sub><br><br>
      <b>53 tracks</b>: the 20 of its five areas and the three circuits, in the Modern era and in their Golden and Classic versions.
      <ul>
        <li>every track raced the other way too</li>
        <li>the road signs single-sided as the game models them, so they do not flicker</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/ddraw.gif" alt="Destruction Derby Raw's Karsutra in RVGL: cars bunch through a dockyard past a ship's hull, cranes and yellow-black kerbs" width="100%"><h3>Destruction Derby Raw</h3><sub>PlayStation · Europe SCES-02060, USA SLUS-00912</sub><br><br>
      All <b>25 race courses</b>, the short and the long layouts as the game lists them.
      <ul>
        <li>seventeen of them the other way too; eight have a step or a jump that only goes one way</li>
        <li>the arenas are left out</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/wtc.gif" alt="TOCA World Touring Cars' Suzuka in RVGL: a red-and-white car through curves edged by sand traps and red kerbs" width="100%"><h3>TOCA World Touring Cars</h3><sub>PlayStation · Europe SLES-02572</sub><br><br>
      All <b>23 circuits</b>, from Silverstone to Catalunya by way of Bathurst, Suzuka and Laguna Seca.
      <ul>
        <li>the pit lanes open to drive, a lap through them still counted</li>
        <li>every circuit raced the other way too</li>
      </ul></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="media/rcr.gif" alt="RC Revenge's Trials from the Crypt in RVGL: an RC buggy races through a haunted graveyard of twisted trees and tombs" width="100%"><h3>RC Revenge</h3><sub>PlayStation · USA SLUS-01168</sub><br><br>
      All <b>15 land tracks</b>.
      <ul>
        <li><b>the game's own reverse</b> on each</li>
        <li>the game's glows, lava and light cones added to the picture as the game adds them</li>
        <li>the boat races are left out</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/rcrpro.gif" alt="RC Revenge Pro's Cut-Throttle Island in RVGL: an RC buggy crosses a sandy beach among wooden pirate structures at dusk" width="100%"><h3>RC Revenge Pro</h3><sub>PlayStation 2 · USA SLUS-20153</sub><br><br>
      All <b>17 car tracks</b>: the 14 land tracks and three amphibious ones on their land route.
      <ul>
        <li><b>the game's own reverse</b> on each</li>
        <li>the boat races are left out</li>
      </ul></td>
    <td width="33%" valign="top"><img src="media/f12000.gif" alt="F1 2000's Monaco in RVGL: a red and a yellow Formula 1 car side by side past the palaces and the grandstand full of spectators" width="100%"><h3>F1 2000 - Championship Edition</h3><sub>PlayStation 2 · USA SLUS-20103</sub><br><br>
      All <b>17 circuits</b> of the 2000 championship, from Albert Park to Sepang.
      <ul>
        <li>the spectators in the stands</li>
        <li>the pit lanes open to drive, a lap through them still counted</li>
        <li>every circuit raced the other way too, which the game never does</li>
      </ul></td>
  </tr>
</table>

351 of the 367 tracks race both ways in RVGL's Reversed mode: 104 carry the game's own reverse course, with its own mesh, walls and start grid where the game changes them; the others are the same track the other way, with a start grid, CPU lines, turn arrows and pickups made for that direction. Sixteen tracks have a step, a drop or a jump no car can take backwards and race one way only. Every track is listed in [COMPATIBILITY.md](COMPATIBILITY.md).

More games are to come.

<p align="center"><img src="media/overview.png" alt="The app's window on Gran Turismo 2's Laguna Seca Raceway, the camera along the track with the AI nodes and the start grid drawn, the track size slider under it; below, one frame of a converted track raced in RVGL from each of the twenty-four games, named by game and track" width="900"></p>

## 🎬 A tour of the app

<table>
  <tr>
    <td width="50%"><img src="media/open.gif" alt="The importer on Gran Turismo 2's disc: the Open menu, with a disc image, a folder and the CD drive, opens and closes, then Laguna Seca Raceway is chosen in the track list" width="100%"></td>
    <td width="50%"><h3>Open the disc, pick a track</h3>A disc image, a folder of the disc's files or the CD in the drive. Search the list by name; each track says how it races reversed.</td>
  </tr>
  <tr>
    <td width="50%"><h3>See it as RVGL draws it</h3>A real-time preview with the game's textures, colours and sky: drag to orbit, wheel to zoom, right-drag with W A S D to fly, or steer with the mouse alone in the immersive view.</td>
    <td width="50%"><img src="media/preview.gif" alt="The live preview of Laguna Seca Raceway: the textured circuit spun, zoomed and tilted until the sky and the hills show" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="media/along.gif" alt="The camera rides along Laguna Seca Raceway at road level, past the bridge and the grandstands" width="100%"></td>
    <td width="50%"><h3>Ride along the track</h3>«Camera along the track» runs the whole lap at road level; the slider or the wheel moves it.</td>
  </tr>
  <tr>
    <td width="50%"><h3>Check the race before you race</h3>AI nodes, position nodes, zones, triggers, pickups, the start grid of RVGL's 16 cars with its pole, the replay cameras and the collision, each drawn over the track.</td>
    <td width="50%"><img src="media/racedata.gif" alt="Laguna Seca Raceway's start in the preview with the AI nodes and the numbered start grid, then the collision surfaces with their legend, switched on" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="media/cameras.gif" alt="Laguna Seca Raceway with the Cameras box ticked: the numbered replay cameras stand along the road, and the view rides past them" width="100%"></td>
    <td width="50%"><h3>See the replay cameras</h3>Every track gets replay cameras, both ways. «Cameras» shows where each one stands and the stretch of road it shows.</td>
  </tr>
  <tr>
    <td width="50%"><h3>Choose how big it is</h3>From 1x, the size of RVGL's cars, up to the most RVGL takes for that track; the cars keep theirs. Beside the slider stands the length you will read in RVGL.</td>
    <td width="50%"><img src="media/size.gif" alt="Rome Short Course's start in the preview while the size slider moves: from 1.00x, lap 378 m, to 4.90x, lap 1858 m; the road grows and the start grid's places keep their size" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="media/export.gif" alt="The whole window: Export track is clicked, the track gets its EXPORTED badge and the button becomes Re-export track" width="100%"></td>
    <td width="50%"><h3>One-click export</h3>Choose the destination, the size, the sky (the game's own, one of RVGL's five, or none) and whether to place pickups; <b>Export track</b> writes the track, <b>Export all</b> every track of the disc after one confirmation.</td>
  </tr>
  <tr>
    <td width="50%"><h3>A guided tour, in 13 languages</h3>At the first start, and from <b>? &gt; Guided tour...</b> at any time, the app walks you through its window, in your system's language.</td>
    <td width="50%"><img src="media/tour.gif" alt="The guided tour on TOCA World Touring Cars' disc steps through the window's controls, one popup after another" width="100%"></td>
  </tr>
  <tr>
    <td width="50%"><img src="media/whatsnew.gif" alt="The What's new window over the app, the notes of version 0.150 scrolled from the three new games to the fixes" width="100%"></td>
    <td width="50%"><h3>What's new, and updates</h3>After an update the app shows once what changed; <b>? &gt; What's new...</b> shows it again. At start, and from <b>File &gt; Check for updates...</b>, it tells you when a new version is out and puts it in place if you say so.</td>
  </tr>
</table>

## 📦 Download

No installer and nothing else to install: download the one file for your system and run it. Every file is in the [latest release](https://github.com/6up3r/rvgl-track-importer-releases/releases/latest).

| Your system | Download | First start |
| --- | --- | --- |
| **Windows 11**, or Windows 10 LTSC/Enterprise, 64-bit | [**win-x64.exe**](https://github.com/6up3r/rvgl-track-importer-releases/releases/latest/download/rvgl-track-importer-win-x64.exe) | If SmartScreen shows «Windows protected your PC», click **More info**, then **Run anyway** |
| **Windows 10 LTSC/Enterprise**, 32-bit | [**win-x86.exe**](https://github.com/6up3r/rvgl-track-importer-releases/releases/latest/download/rvgl-track-importer-win-x86.exe) | The same |
| **Windows 11 on ARM** | [**win-arm64.exe**](https://github.com/6up3r/rvgl-track-importer-releases/releases/latest/download/rvgl-track-importer-win-arm64.exe) | The same |
| **Linux**, x64 | [**linux-x64.AppImage**](https://github.com/6up3r/rvgl-track-importer-releases/releases/latest/download/rvgl-track-importer-linux-x64.AppImage) | Make it executable (`chmod +x`), then run it |
| **macOS 14+**, Apple Silicon | [**osx-arm64.zip**](https://github.com/6up3r/rvgl-track-importer-releases/releases/latest/download/rvgl-track-importer-osx-arm64.zip) | Unzip and open `RVGL Track Importer.app`. The app is not notarized, so macOS blocks it once: go to System Settings > Privacy & Security and click **Open Anyway** |
| **macOS 14+**, Intel | [**osx-x64.zip**](https://github.com/6up3r/rvgl-track-importer-releases/releases/latest/download/rvgl-track-importer-osx-x64.zip) | The same |

<details>
<summary><b>Not sure which file you need?</b></summary>
<br>

- **Windows**: Settings > System > About, «System type». «64-bit operating system, x64-based processor» takes `win-x64`, «32-bit operating system» `win-x86`, «ARM-based processor» `win-arm64`.
- **macOS**: Apple menu > About This Mac. «Chip: Apple M…» takes `osx-arm64`, «Processor: Intel» takes `osx-x64`.
</details>

<details>
<summary><b>What Linux needs</b></summary>
<br>

The libraries .NET lists for self-contained apps, which desktop distributions usually have already: `libc6`, `libgcc-s1`, `libstdc++6`, `libssl3`, `ca-certificates`, `tzdata`, `zlib1g`, `libgssapi-krb5-2`. Then X11 for the window and FUSE to mount the AppImage. Without FUSE, start it with `--appimage-extract-and-run`.
</details>

> [!TIP]
> From 0.150 on the app tells you when a new version is out and updates itself if you say so. 0.100 does not: download this version by hand, and export again the tracks you made with 0.100 to get their fixes.

## 🛠️ Reporting a problem

Three hundred and sixty-seven tracks are more than anyone can drive in every corner, both ways: your reports are how they get fixed. Before reporting, download the latest release: the problem may already be fixed.

### 🛣️ A track looks or races wrong

1. Open the [track report form](https://github.com/6up3r/rvgl-track-importer-releases/issues/new?template=track.yml).
2. Name the track (its name in the app's list and its folder under `levels`), the disc and the app's version, which is in the window's title.
3. Choose the category, say where it shows (in the app or in RVGL) and where on the track, describe what you see and attach a screenshot; one of the same place in the game helps.

One report per track and per problem: two problems on one track are two reports.

**What happens next:** the authors read every report and label the ones they accept; the fix comes in a later release, and [COMPATIBILITY.md](COMPATIBILITY.md) lists the reports still open.

## ❓ FAQ

<details>
<summary><b>Does the app contain any game data?</b></summary>
<br>
No. It reads your own copy of the disc, an image or the CD in the drive, and converts the tracks on your computer.
</details>

<details>
<summary><b>Which discs does it read?</b></summary>
<br>

- **Ridge Racer**, PlayStation: Europe SCES-00001, Japan SLPS-00001, USA SCUS-94300.
- **Destruction Derby**, PlayStation: Europe SCES-00008, USA SCUS-94302.
- **Ridge Racer Revolution**, PlayStation: Europe SCES-00242, Japan SLPS-00150, USA SLUS-00214.
- **The Need for Speed**, PlayStation: Europe SLES-00223, USA SLUS-00204.
- **Destruction Derby 2**, PlayStation: Europe SLES-00299, USA SCUS-94350.
- **Need for Speed II**, PlayStation: Europe SLES-00658, USA SLUS-00276.
- **TOCA Touring Car Championship**, PlayStation: Europe SLES-00376; TOCA Championship Racing, USA SLUS-00611.
- **Gran Turismo**, PlayStation: Europe SCES-00984, USA v1.0 SCUS-94194.
- **Need for Speed III: Hot Pursuit**, PlayStation: Europe SLES-01154, USA SLUS-00620.
- **R4: Ridge Racer Type 4**, PlayStation: Japan SLPS-01800, USA SLUS-00797, Europe SCES-01706.
- **Ridge Racer High Spec Ver.**, PlayStation: Japan SLPS-01801 (R4's bonus disc).
- **TOCA 2 Touring Cars**, PlayStation: Europe SLES-01542; TOCA 2 Touring Car Challenge, USA SLUS-00996.
- **Rollcage**, PlayStation: USA SLUS-00800.
- **Need for Speed: High Stakes**, PlayStation: USA SLUS-00826, Europe (Road Challenge) SLES-01788, SLES-01789.
- **Test Drive 6**, PlayStation: USA SLUS-00839.
- **Gran Turismo 2**, PlayStation: disc 2, Europe SCES-12380, Japan SCPS-10117, USA SCUS-94488 v1.0, v1.1, v1.2.
- **NASCAR Rumble**, PlayStation: USA SLUS-01068.
- **Rollcage Stage II**, PlayStation: USA SLUS-00867.
- **Need for Speed: Porsche Unleashed**, PlayStation: USA SLUS-01104, Europe (Porsche 2000) SLES-02689, SLES-02700.
- **Destruction Derby Raw**, PlayStation: Europe SCES-02060, USA SLUS-00912.
- **TOCA World Touring Cars**, PlayStation: Europe SLES-02572.
- **RC Revenge**, PlayStation: USA SLUS-01168.
- **RC Revenge Pro**, PlayStation 2: USA SLUS-20153.
- **F1 2000 - Championship Edition**, PlayStation 2: USA SLUS-20103.

«? > Compatible games» in the app lists them with their serials; a disc it does not read is refused with that list.
</details>

<details>
<summary><b>Where do the exported tracks go?</b></summary>
<br>
Into the <code>levels</code> folder of the destination you choose, usually your RVGL's; the track's picture for RVGL's track selection goes into the <code>gfx</code> folder beside it. Exporting a track again replaces it, after asking.
</details>

<details>
<summary><b>How big are the tracks?</b></summary>
<br>
Scaled to RVGL's cars. Each circuit is brought to the size at which a car of RVGL sits on its road as a real car sits on the real one, the same scale RVGL Car Importer gives the cars of these games, so a game's cars and its tracks belong together and no track is needlessly huge to race. The tracks of the two RC Revenge games are one and a half times that size.
<br><br>
Want them larger? The «Track size» slider goes up to the most RVGL takes for that track, and the length beside it is the one RVGL will show. «Export all» gives every track the size chosen, or its own largest where that is less.
</details>

<details>
<summary><b>How do I race a track the other way?</b></summary>
<br>
With RVGL's own <b>Reversed</b> mode in its track selection. The app's list says how each track races reversed: «Official reverse» is the game's own reverse course, «Generated reverse» the same track the other way, and a track with no mark races one way only.
</details>

<details>
<summary><b>Can the CPU cars race these tracks?</b></summary>
<br>
Yes. Every track comes with a start grid for RVGL's 16 cars, the lines the CPU cars follow, lap counting, turn arrows, the boxes that put a car that left the track back on it, replay cameras, and pickups if you ask for them.
</details>

<details>
<summary><b>What is the signature in a track's <code>.inf</code>?</b></summary>
<br>
The list of the track's files with their SHA-256, signed by the app. When the destination already holds the track, the window says whether it is as the app exported it or was changed since. It guards against a casual edit, not against a determined forger: the key is in the app.
</details>

<details>
<summary><b>Where does the app keep its settings?</b></summary>
<br>
In <code>settings.txt</code> of your application data folder (<code>%APPDATA%\rvgl-track-importer</code> on Windows, <code>~/.config/rvgl-track-importer</code> on Linux, <code>~/Library/Application Support/rvgl-track-importer</code> on macOS).
</details>

<div align="center">
<br>
<sub>Made by <b>6Up3r</b> · an alpha version: more games to come</sub>
</div>
