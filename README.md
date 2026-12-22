# Building a USB RC Meter

Files for the YouTube series **Building a USB RC Meter** by Dr. Hamzah Naser Mahmood on [WASLA | وصلة](https://www.youtube.com/@WaslaEngineering) (Arabic for a link, an electrical connection).
The series rebuilds my 2014 B.Eng. (Hons) final-year project (Northumbria University / KDU College, Penang):
a USB-powered meter that measures resistance and capacitance, with a PIC16F886 and a small Windows app.
Playlist: https://www.youtube.com/playlist?list=PLEHYL5zzZdWA

Explore every number interactively on the companion dashboard: https://hamzah-n-mahmood.github.io/usb-rc-meter/ (the page is also in `docs/`)

## Episodes

| # | Episode | Video | Worksheet | Data |
|---|---|---|---|---|
| EP00 | Why I'm Rebuilding My 2014 Degree Project (meet your host) | [watch](https://youtu.be/T8Z1g2HkXbM) |  |  |
| EP01 | Why build a meter? How instruments measure R and C | [watch](https://youtu.be/Xer41S_MS28) | [worksheet](worksheets/EP01_Worksheet.pdf) | [data](data/EP01/) |
| EP02 | The transistor as a constant-current source | [watch](https://youtu.be/1h4IkziB8LQ) | [worksheet](worksheets/EP02_Worksheet.pdf) | [data](data/EP02/) |
| EP03 | Auto-ranging: current stages, analog switches and the ADC | [watch](https://youtu.be/d4ut5oadKI8) | [worksheet](worksheets/EP03_Worksheet.pdf) | [data](data/EP03/) |
| EP04 | Measuring capacitance with time | [watch](https://youtu.be/KvUuEQj5D48) | [worksheet](worksheets/EP04_Worksheet.pdf) | [data](data/EP04/) |
| EP05 | Firmware, UART and the PC app (and two bugs) | [watch](https://youtu.be/1U822wpmmNM) | [worksheet](worksheets/EP05_Worksheet.pdf) | [data](data/EP05/) |
| EP06 | Does it actually work? Testing, accuracy and a 2026 redesign | [watch](https://youtu.be/UuA0ndIvHeA) | [worksheet](worksheets/EP06_Worksheet.pdf) | [data](data/EP06/) |

## What's in this repository

| Folder | What it holds |
|---|---|
| `worksheets/` | One worksheet per episode, with answers (Word and PDF) |
| `data/` | The measurement data used in each episode, as CSV files. See [data/README.md](data/README.md) |
| `firmware/` | `CapResMeter.c`: my original 2014 firmware for the PIC16F886 (mikroC PRO for PIC), unchanged |
| `pc_app/` | My original 2014 Windows app (VB.NET, Visual Studio 2012, .NET 4.5), source files only, unchanged |

The code is published as it was in 2014, mistakes included: Episode 5 walks through them. Known issues:
- **Clock: 4 MHz, not 8.** The firmware never writes OSCCON, so the PIC16F886 stays at its 4 MHz reset default instead of the 8 MHz the project settings assume. This is worked out from the files, not measured on a board. Three later patches fit that: the app opens the port at 4800 baud (`Form1.vb`, line 104), it doubles the capacitance (line 256), and the firmware's overflow limit is 55 instead of 110. The firmware and the app work together as published. To run at 8 MHz, change both sides together: `OSCCON = 0x70;` at the start of `main` and the limit back to 110 in the firmware; 9600 baud and no doubling in the app. Changing only one side breaks the serial link. Then verify the timing: toggle a pin, or measure a known capacitor.
- Interrupts are enabled (GIE, PEIE, RCIE, TMR1IE) but no interrupt routine is written. Fix: keep them off while polling (delete `GIE_bit = 1` in `main` and `INTCON= 0xC0` in `Initialize_Timer`), or write a handler.
- Capacitance is timed by software polling. One trip round the loop takes 18 Timer1 counts, so the timer stops 4–22 counts late; it also starts 2 counts late, so a reading is 2–20 counts high (worked out from the compiled code). The app subtracts a fixed 5. Better, but untested: let comparator C2 gate Timer1 (T1GSS = 0, TMR1GE = 1).
- The app finds the USB–UART bridge by its device name, which only works with that adapter's driver.

### Building the PC app
- Open `pc_app/RC_Measurement/RC_Measrement.sln` in Visual Studio (the original spelling of the file name is kept).
- Signing and the local publish path are switched off, and build output is not included.
- The form's background picture is not included (it was a downloaded wallpaper). Add any image at
  `pc_app/RC_Measurement/Resources/cool-background-photos-2-2-s-307x512.jpg`, or remove the form's background image in the designer.

## Licence
Everything here is © 2014, 2026 Hamzah Naser Mahmood, licensed under
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): free to share and adapt with credit, not for commercial use.
See [LICENSE](LICENSE).

## The thesis
"Computer-Based RC Meter", B.Eng. (Hons) final-year project, April 2014. A copy should still be in the KDU College library archives.
