# TESA-VISTA on Debian

An independent replacement for the Windows XP software of a **TESA Visio 300** video measuring
machine, running on Debian Linux on the machine's original PC and with its original cards.

This repository only presents the project: what it is, what it does today, and what it looks like.
It contains no program code, no firmware, no files from the machine and no disk images.

![Main screen](screens/02-main.png)

**It is real, and it works.** The pictures here were taken on a simulated machine and in a
virtual PC, because that is the easy place to take pictures. The real thing exists: the system
boots on the actual measuring machine, drives its original cards, shows the live camera picture
and measures real parts.

## Why

The machine is mechanically sound and in daily use, but its PC runs Windows XP and its measuring
program is no longer maintained. Replacing the machine was not the plan; replacing the software
was. The goal is the same machine, the same cards and the same way of working, on a system that
can be kept alive.

## What it is

- A measuring program written from scratch (Python and Qt), laid out like the original so the
  operator does not have to learn a new screen.
- A small Linux layer for the machine's two original PCI cards: the axis card that reads the X, Y
  and Z scales and drives the zoom and the lights, and the frame grabber for the camera.
- A Debian system that starts straight into the program: no desktop, no log-in, nothing to type.

The hardware is not changed. The original Windows disk stays as it is; the new system runs from a
second disk that is swapped in.

## Where it stands

It has run on the real machine: start-up, camera picture, lights, zoom, axis readout after the
reference marks, and measuring in X-Y, which was checked against the original program on the same
part.

Still to do before it can replace the original for good:

- comparing every kind of measured element with the original program, one by one;
- trying on the real machine the functions so far tried only in simulation (USB stick, network
  folder, printer, the configuration and scale-signal screens);
- the machine's calibration procedures, which still need the original software.

It is a working project, not a product.

## A tour

### Start-up

Power on, a logo, then the program. Holding the exit button switches the PC off.

![Start-up](screens/01-boot.png)

### Measuring

The main screen has the live camera picture with the crosshair, the three axes, lights and zoom,
the measuring functions (point, line, circle, arc, distance, angle, alignment and the
constructions between them), a drawing of what was measured and the list of results. Series can
be saved and loaded, and results exported.

![Edge-detector calibration on the main screen](screens/13-edge-detector-calibration.png)

### Reports

Measured elements go into a report that can be previewed, printed or saved as PDF.

![Report viewer](screens/15-report.png)

### Getting files off the machine

Plugging in a USB stick opens a screen to choose what to copy; nothing is copied unasked.

![USB stick](screens/08-usb-stick.png)

The network address, a network folder for the results and a printer are set from the program
itself, with the on-screen keyboard.

![Connections](screens/06-connections.png)
![Entry with the on-screen keyboard](screens/07-network-folder-entry.png)
![Choice of a printer driver](screens/14-printer-driver.png)

### Set-up and service

The operator's settings, the description of how the machine is built (saved only with a
password), and a view of the scales' signals to see whether a scale is dirty or worn.

![Set-up](screens/03-setup.png)
![Machine configuration](screens/04-machine-configuration.png)
![Password](screens/05-password.png)
![Scale signals](screens/09-scale-signals.png)

### Small things

![List](screens/10-list.png)
![Question](screens/11-question.png)
![Keyboard](screens/12-keyboard.png)

## About the pictures

All pictures except the start-up screen are drawn by the program on a simulated machine, with
made-up data. The start-up picture is a grab of the real system booting in a virtual PC. They
show the same program that runs on the real machine; only the machine behind it is simulated.

## Not affiliated

This is an independent project. It is not made, endorsed or supported by TESA, Hexagon, Metronics
or Matrox. TESA, TESA-VISTA and the logo shown on the start-up screen are their owners' names and
marks; they appear here only to say which machine this is about.
