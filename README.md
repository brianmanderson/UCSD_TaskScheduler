# UCSD_TaskScheduler (QCLCalendarMaker)

Windows desktop tool for recommending when a radiation therapy patient can start
treatment. Given a simulation date, treatment modality (3D, IMRT, SBRT, ...), and
treatment site, it lays out the planning-task timeline — e.g. SIM review/contouring,
planning, and a highlighted "recommended earliest start" — counting business days and
skipping weekends and US federal holidays.

## How it works

- `MainWindow`: pick the simulation date, modality, and site; the app generates the
  dated task schedule from per-site task sets.
- Task sets (task name + days needed per step) are defined per modality/site and are
  editable in-app (`TaskSetWindow`, `ModalitySiteWindow`); edits persist to a local
  `Modalities.json`. Built-in defaults carry over from the project's UNC origins
  (the repo previously carried the title `UNC_QCLCalendar`).
- Holidays: US federal holidays are computed in `HolidayChecker.cs` (weekend holidays
  shifted to the observed weekday) and can be customized via the `HolidayEditor`
  window, persisting to `Holidays.json`.

## Tech stack

- C# / WPF, .NET Framework 4.8 (`QCLCalendarMaker/QCLCalendarMaker.sln`)
- Newtonsoft.Json and System.Text.Json for local settings persistence; no
  clinical-system connection — all schedule data lives in local JSON files.

## Usage

Open `QCLCalendarMaker/QCLCalendarMaker.sln` in Visual Studio and build; run the
resulting `QCLCalendarMaker.exe`. Small internal clinic utility.
