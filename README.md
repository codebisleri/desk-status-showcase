# DeskStatus

## Overview

DeskStatus is a Windows desktop application that sends animated status frames over USB/serial to an ESP32 device with a 128 × 160 TFT display. It puts availability states on a physical desk display rather than relying only on an on-screen status indicator.

## Problem Statement

A person's availability can be difficult to notice without interrupting them. DeskStatus uses a dedicated desk display to communicate an available or busy status at a glance.

## Project Objectives

- Let users select status artwork from a categorized media library.
- Send processed status frames to an ESP32 TFT display over USB/serial.
- Provide controls for the display and configurable automatic status reversion.
- Package the desktop interface for Windows.

## Key Features

- Electron desktop dashboard.
- USB/serial device detection and connection status.
- Categorized GIF, image, and cartoon media library.
- Available and Busy statuses prioritized in the selection list.
- Automatic status reversion after 15, 30, 45, or 60 minutes.
- Display brightness and hardware reset controls.
- GIF frame processing and desktop notifications.
- Windows packaging workflow.

## How the System Works

1. The user connects a compatible ESP32 TFT device to the computer over USB.
2. The desktop application detects the serial device and reports its connection state.
3. The user selects a status design from the categorized media library.
4. The application decodes and processes image or GIF frames, then sends them to the display over the serial connection.
5. Optional timers can return the display to an available state; the interface also exposes brightness and reset controls.

## Technical Architecture

The application separates the Electron main process from its renderer interface. The main process handles desktop and device-facing work through IPC, while the renderer presents the dashboard. A serial service handles device communication and frame delivery; the bundled design library supplies the selectable media.

## Technology Stack

- Electron
- JavaScript, HTML, and CSS
- SerialPort
- `gif-frames` and `gifwrap`
- `jimp` and `sharp`
- `electron-builder`

## Project Structure / Module Overview

- **Electron main process:** desktop startup and IPC handlers.
- **Renderer:** status dashboard and device controls.
- **Services:** serial communication and frame processing.
- **Design library:** bundled categorized GIF and image assets.
- **Build configuration:** Windows desktop packaging.

## Important Functionalities

- Detect a connected serial device and display connection status.
- Select predefined status media and send frames to the ESP32 display.
- Browse categorized designs, including GIF, PNG, JPEG, and WebP formats.
- Return a selected status to an available state on a timer.
- Adjust display brightness and issue a hardware reset from the desktop interface.

## Use Cases

- Communicating desk availability in a shared office or study area.
- Switching a physical display between focus and available states.
- Browsing and selecting bundled animated or static display designs.

## Screenshots

Screenshots will be added later. No screenshots are included yet.

- [ ] Main interface
- [ ] Important device and status features
- [ ] Dashboard or display-output screens
- [ ] Relevant USB connection and status workflows

## Development Status

The original repository contains the Electron application and documents a Windows build pipeline. No downloadable release or functioning hosted live demo was verified; the project requires the compatible display hardware for its device workflow.

## Source Code Availability

This showcase repository is documentation-only and does not contain or reproduce the application's source code. The original application repository is separate and is currently public on GitHub; this showcase does not grant an open-source license to the application.

## Author / Developer

Tanmaye P. Bisleri
