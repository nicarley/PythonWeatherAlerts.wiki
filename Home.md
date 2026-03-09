# PyWeatherAlertGui - Weather Alert Monitor

**Version:** 26.03.03
**Author:** Nicolas Farley
**Project Page:** [PythonWeatherAlerts on GitHub](https://github.com/nicarley/PythonWeatherAlerts)

## 1. Overview

PyWeatherAlertGui is a desktop application designed to help you stay informed about weather conditions and alerts from the National Weather Service (NWS). It allows you to monitor multiple locations (via US Zip Code or Airport ID), receive audible and visual notifications for new weather alerts, view current and upcoming forecasts, and browse weather-related websites within the application.

## 2. Key Features

*   **Multi-Location Management:** Add, manage, and quickly switch between multiple locations to monitor.
*   **NWS Alert Monitoring:** Fetches and displays active weather alerts (warnings, watches, advisories).
*   **Alert Filtering:** Filter the visible alerts by severity (Warnings, Watches, Advisories).
*   **Alert History:** View a history of recently received alerts, read their full details, and manage the history list.
*   **Text-to-Speech (TTS) Announcements:** Verbally announces new alerts and optional repeater information.
*   **Detailed Forecasts:**
    *   **8-Hour Hourly Forecast:** Shows detailed conditions for the next 8 hours.
    *   **5-Day Daily Forecast:** Provides a summary for the next 5 days.
*   **Integrated Web View:** Display and browse web pages (e.g., radar sites) directly within the app.
*   **Customizable Web Sources:** Add, manage, and switch between your favorite weather websites.
*   **System Tray Integration:** The application can minimize to the system tray and provide desktop notifications.
*   **User Interface:**
    *   Clear display of current alerts, forecasts, and logs.
    *   Top status bar showing key information and quick-access controls.
    *   Optional Dark Mode.
*   **Logging:** Keeps a running log of application activities.
*   **Settings Management:** Save and load all preferences, including backup and restore options.

## 3. Getting Started

### Managing Your Locations

The application can monitor multiple locations. You must configure at least one to fetch relevant alerts and forecasts.

1.  Go to **File > Preferences...**.
2.  In the "Preferences" dialog, select the **"Locations"** tab.
3.  Click the **"Manage Locations..."** button.
4.  In the "Manage Locations" dialog:
    *   Click **"Add..."** to open the "Add New Location" dialog.
    *   Enter a descriptive **Location Name** (e.g., "Home", "Work").
    *   Enter the **Zip/Airport ID**. This can be:
        *   A **5-digit US Zip Code** (e.g., `90210`).
        *   A **3 or 4-letter Airport/NWS Station ID** (e.g., `STL` or `KSTL`).
    *   Click **"OK"** to add the location.
5.  You can add more locations, or use the "Edit...", "Remove", "Move Up", and "Move Down" buttons to manage your list. The location at the top of the list will be the default one selected on startup.
6.  Click **"OK"** on all open dialogs to save.

The application will now be configured. You can switch between your saved locations at any time using the dropdown menu in the top status bar.

## 4. Understanding the Interface

The main window is divided into several key areas:

### A. Top Status Bar

This bar provides at-a-glance information and quick access to controls:
*   **Announcement:** Displays the custom announcement text (if set in Preferences).
*   **Location Dropdown:** Select which of your saved locations to view.
*   **Interval Dropdown:** Set the automatic check interval.
*   **Web Source Button:** A quick-access dropdown to select, add, or manage your web sources.
*   **Mute Button:** Toggles all application audio on or off.
*   **Next Check:** A countdown to the next automatic data refresh. It shows "(Paused)" if timed activities are disabled.
*   **Current Time:** Displays the current system time.

### B. Current Alerts Area

*   **Location:** Left side of the main content area.
*   **Function:** Displays active NWS alerts for the selected location. Includes filter buttons (**All, Warnings, Watches, Advisories**) to control which alerts are visible.
*   **Appearance:**
    *   Warnings are shown in **red**.
    *   Watches in **orange**.
    *   Advisories in **blue**.
*   **Visibility:** Can be toggled via **View > Show Current Alerts Area**.

### C. Weather Forecast Area

*   **Location:** Right side of the main content area.
*   **Function:** Shows detailed weather forecasts.
*   **Sections:**
    *   **8-Hour Forecast:** Displays hourly conditions, temperature, feels like, wind, and more.
    *   **5-Day Forecast:** Provides a summary for the next 5 days.
*   **Visibility:** Can be toggled via **View > Show Weather Forecast Area**.

### D. Web View Panel

*   **Location:** The large panel in the middle/upper section of the window.
*   **Function:** Displays web content from your selected web source.
*   **Note:** If `PySide6.QtWebEngineWidgets` is not installed, this panel will show a message indicating it's unavailable.

### E. Log Panel

*   **Location:** The panel at the bottom of the window.
*   **Function:** Displays a running log of application events, data fetches, errors, and other diagnostic information.
*   **Visibility:** Can be toggled via **View > Show Log Panel**.

## 5. Menu Bar Guide

### File Menu

*   **Preferences...**: Opens a tabbed dialog to configure core settings:
    *   **General Tab:** Set the "Announcement" text and the "Check Interval."
    *   **Locations Tab:** Access the "Manage Locations" dialog to add, edit, or reorder your monitored locations.
    *   **Behavior & Display Tab:** Configure UI and notification settings like dark mode, startup panel visibility, and audio/desktop notification toggles.
*   **Backup Settings...**: Save your current application settings to a `.json` file.
*   **Restore Settings...**: Load settings from a previously saved backup file.
*   **Exit (Ctrl+Q)**: Closes the application.

### View Menu

*   **Web Sources**: A submenu to manage and select web pages. It contains the same options as the "Web Source" button on the top status bar.
    *   **[List of Saved Sources]**: Click a source to load it in the web view.
    *   **Open Current in Browser**: Opens the currently viewed web page in your system's default browser.
    *   **Add Current View as Source...**: Save the currently displayed web page as a new favorite source.
    *   **Add New Source...**: Manually add a new web source by name and URL.
    *   **Manage Sources...**: Open a dialog to reorder, edit, or delete saved sources.
*   **Show Log Panel**: Toggles the visibility of the Log Panel.
*   **Show Current Alerts Area**: Toggles the visibility of the Current Alerts display.
*   **Show Weather Forecast Area**: Toggles the visibility of the Weather Forecast display.
*   **Enable Dark Mode**: Toggles a dark color scheme for the application.

### History Menu

*   **View Alert History**: Opens a dialog showing a table of all alerts received during this and previous sessions. You can view details, delete individual alerts, or clear the entire history.

### Actions Menu

*   **Enable Timed Announcements**: When checked, enables TTS announcements for new alerts or repeater info at the specified interval. This also activates the main check timer.
*   **Auto-Refresh Content**: When checked, the web view will automatically reload at each check interval. This also activates the main check timer.
*   **Mute All Audio**: Globally mutes or unmutes all application sounds, including TTS and beeps.
*   **Enable Alert Sounds**: Toggles the simple "beep" sound that plays for new alerts.
*   **Enable Desktop Notifications**: Toggles system tray pop-up notifications for new alerts.

### Help Menu

*   **View Help on GitHub**: Opens the project's wiki page in your default web browser.
*   **About...**: Displays a dialog with information about the application.

## 6. Core Functionality

### Weather Alerts

The application periodically checks the NWS ATOM feed for active alerts relevant to the currently selected location.
*   New alerts are displayed in the "Current Alerts Area."
*   If "Enable Timed Announcements" is active, new alerts will be announced via TTS.
*   The application maintains a persistent history to avoid re-announcing old alerts across sessions.

### Forecasts

Forecasts are fetched from the NWS API based on the coordinates derived from your location ID and are updated with each check cycle.

### Web Content Viewing

*   The Web View Panel can display any web page.
*   You can manage a list of favorite "Web Sources" for quick access.
*   PDF files will be opened in your system's default PDF viewer instead of in the app.

### Text-to-Speech (TTS) Announcements

*   Requires a working TTS engine on your system (`pyttsx3` library).
*   Announces new weather alerts or the custom repeater information.
*   Can be toggled on/off with the "Enable Timed Announcements" action and globally muted with the "Mute All Audio" action.

## 7. Troubleshooting/Notes

*   **WebEngineView Requirement:** The Web View panel relies on `PySide6.QtWebEngineWidgets`. If this component is missing, the web view will be disabled. You may need to install it separately (e.g., `pip install PySide6-WebEngine`).
*   **Zip Code Lookup:** Geocoding US zip codes requires the `pgeocode` and `pandas` libraries. If these are not installed, zip code lookup will fail.
*   **TTS Engine Issues:** If TTS does not work, ensure you have a compatible TTS engine installed on your operating system. The application will log errors if `pyttsx3` fails to initialize.
*   **NWS API:** The application relies on the public NWS API. If the API is down or changes, functionality may be affected.