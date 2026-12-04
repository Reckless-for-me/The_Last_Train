# The_Last_Train
A deterministic console rescue game written in C++17. The player explores five floors and twenty rooms, rescues a passenger and a cat, repairs Lift 2, discovers the code 427, and prepares the train. Maximum score: 520.
## Build and run

Run all commands **from this project folder**, which contains `data/` and `out/`.
The game uses only the C++ standard library. Python is needed only for tests.

### Ubuntu / Linux

```sh
g++ -std=c++17 -Wall -Wextra -Iinclude src/core/*.cpp -o last_train
./last_train
```

### Windows with g++ / MinGW

The included `last_train.exe` is a Windows x64 build with the compiler runtime
linked statically. To rebuild in PowerShell:

```powershell
.\build.ps1
.\last_train.exe
```

Or compile directly:

```powershell
$sources = Get-ChildItem src/core/*.cpp | ForEach-Object FullName
g++ -std=c++17 -Wall -Wextra -Iinclude $sources -o last_train.exe
.\last_train.exe
```

### Optional CMake build

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
./build/last_train
```

On a multi-configuration Windows generator, the executable can be under
`build/Debug/`. Always launch from the project root, not from inside `build/`.
CMake and Linux execution were not available in the preparation environment.
The direct Windows g++ build and both test suites were executed.

## Playing

At startup enter `new 4 2` to begin at F4-R2, `load` to resume the existing save,
or `quit`. Any structurally reachable starting room is accepted. The tested
winning route starts in F4-R2. A different start can have a different resource
budget and is not guaranteed to be winnable.

| Command | Meaning |
|---|---|
| `move 3 2` | Move directly to F3-R2 if connected and authorized |
| `inspect` | Search the current room and discover any clue |
| `collect <` | Pick up the Master Key, if present |
| `collect %` / `use %` | Pick up the Medical Kit / rescue the passenger at F4-R1 |
| `collect *` / `use *` | Pick up the Fuse / install it at F3-R4 |
| `collect @` / `use @` | Pick up the Cat Carrier / secure the cat at F3-R3 |
| `collect (` | Pick up the Lift Pass |
| `collect $` | Pick up the Emergency Access Card and receive three emergency trips |
| `collect )` | Consume one Energy Pack immediately |
| `collect \` | Consume the Emergency Toolkit immediately |
| `collect &` | Consume the Observation Token immediately |
| `unlock 427` | Open the cabinet at F5-R1 after discovering all clues |
| `collect K` | Pick up the Train Key released by the cabinet |
| `prepare` / `board` | Prepare the train / board at F5-R2 |
| `map` | Show the static blueprint with current-room marker |
| `status` / `objectives` | Show the objective checklist |
| `save` / `load` | Save / restore `out/savegame.txt` |
| `quit` | Save and pause |
| `help` | Print command reference |

Use symbols exactly as shown. Commands and symbols are case sensitive. A clue,
passenger, cat, cabinet, or control panel cannot be added to inventory. Key and
pass checks occur automatically during movement. `use` handles the Fuse,
Medical Kit, and Cat Carrier. You do not need to inspect before collecting a
known item, but discovering clue digits always requires inspection.

The map is a static item blueprint. Collected items are removed from the current
room state, shown by `inspect` and saved to disk. The passenger, cat, panel, and
clue markings remain as fixed room entities. Their completion appears in
`objectives`.

## Rules and documented interpretations

* Initial Energy is 100, Time 50, and Score 0. Both resource caps are **100**, as
  stated in the PDF. `MAX_TIME` in the supplied skeleton and configuration was
  changed from 50 to 100. This does not change the initial Time.
* Successful doors, locked doors, and stairs cost 2 Energy / 1 Time. Windows cost
  3 / 2. A lift transfer costs 4 / 3. Inspection, pickup, use, cabinet interaction,
  preparation, and boarding each cost 1 / 1. Automatic key checks add no extra cost.
* A bonus pickup is one transaction: apply the pickup cost plus its immediate
  bonus, then clamp and check failure. The token therefore gives a net 14 Time.
* Lift 1 is a shared lobby at the R2/R3 boundary on Floors 1 and 2. It permits
  transfer among those lobby rooms, including across the same-floor boundary
  labeled `L1`. Every such transfer pays the lift cost. This resolves the ASCII
  marker and the PDF's R2/R3 wording consistently and is an implementation choice
  that the instructor may clarify differently.
* Lift 2 connects F2-R4, F4-R4, and F5-R4. Before repair it needs the card and a
  remaining emergency trip. After repair it needs the Lift Pass. Trips are spent
  only on successful emergency journeys and are not replenished by save/load.
* The one `)` icon in the supplied map represents the PDF's **two** Energy Packs.
* Code `427` requires all three discovered clues. Unlocking creates item `K` in
  the cabinet room. The key requires a separate pickup.
* Preparing requires the Train Key, both rescues, installed Fuse, and Lift Pass.
  Boarding requires preparation at F5-R2 with positive resources after its cost.
  Preparation awards 100 points, and successful boarding awards the 100-point
  victory bonus. Total possible score is 520.
* Rejected commands cost nothing. Display, save, load, help, and pause cost
  nothing. Repeated inspection still costs resources, but clues score once.
* Energy or Time reaching zero ends the mission. EOF saves a pause, not a defeat.
* The implementation uses no custom classes or structs, preserving the skeleton's
  procedural design. `std::string` and file/console streams are standard-library
  utilities. Main allocates the map/state arrays using `new[]` and frees them with
  `delete[]`, including explicit error paths.

## Reproduce the winning sample

The file `data/test-win.txt` contains the exact input sequence, including the
starting-room command. Linux:

```sh
./last_train < data/test-win.txt > out/sample-console.txt
```

PowerShell:

```powershell
Get-Content data/test-win.txt | .\last_train.exe | Set-Content out/sample-console.txt
```

Expected final state: **F5-R2, Energy 23, Time 2, Score 520, one emergency trip**.
The run writes `out/savegame.txt` and `out/game_summary.txt`. Those files in this
package contain a completed winning sample. Copy them before playing if you want
to preserve them: a later game writes to the same output paths. Loading the
included save displays the completed mission, not a fresh game.

Run `data/test-defeat.txt` in the same way to reproduce a defeat by Time exhaustion.
It overwrites the current save and summary.

## Automated verification

Black-box tests run in temporary directories and do not overwrite the sample:

```sh
python3 tests/run_tests.py ./last_train
```

On Windows:

```powershell
python tests/run_tests.py .\last_train.exe
```

The core test executable is built separately from the game's `main()`:

```sh
g++ -std=c++17 -Wall -Wextra -Werror -Iinclude tests/core_tests.cpp src/core/level.cpp src/core/physics.cpp src/core/switches.cpp src/core/simulator.cpp src/core/logger.cpp src/core/util.cpp src/core/viewer_iface_core.cpp -o core_tests
./core_tests
```

Results: **45 integration checks and 50 core checks passed**. The integration suite
compares byte-identical save and summary files across repeated runs and five
pause/resume points. Details are in `docs/Test_Results.txt`.

## Files

```text
include/       Required modular headers
src/core/      Required eight C++ source files
data/          Building, initial configuration, deterministic inputs
out/           Completed sample save, summary, console transcript
docs/          Project_Diagram.jpg, Flowchart.png, ConsoleUI.png,
               design report, viva guide, and verification evidence
tests/         Core and integration regression tests
TheLastTrain-25i-0149.pptx
STUDENT.txt
SUBMISSION_CHECKLIST.md
CMakeLists.txt
build.ps1
README.md
```

## Attribution and submission

This implementation and its documentation were prepared with AI assistance.
The supplied project brief restricts AI-generated implementation beyond permitted
boilerplate. This package does not establish permission to submit it as original
student work. The student must follow the instructor's permitted-use rules and
understand the implementation for the individual viva.

The public GitHub fork and Classroom submission are separate account actions.
See `SUBMISSION_CHECKLIST.md` for the required repository name, release tag, and
rem
