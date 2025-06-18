# PyWeatherAlertGui - Weather Alert Monitor

**Version:** 25.06.18
**Author:** Nicolas Farley
**Project Page:** [PythonWeatherAlerts on GitHub](https://github.com/nicarley/PythonWeatherAlerts#pyweatheralertgui---weather-alert-monitor)

## 1. Overview

PyWeatherAlertGui is a desktop application designed to help you stay informed about weather conditions and alerts from the National Weather Service (NWS). It allows you to monitor a specific location (via US Zip Code or Airport ID), receive audible and visual notifications for new weather alerts, view current and upcoming forecasts, and browse weather-related websites within the application.

## 2. Key Features

*   **NWS Alert Monitoring:** Fetches and displays active weather alerts (warnings, watches, advisories) for your chosen location.
*   **Text-to-Speech (TTS) Announcements:** Verbally announces new alerts and optional repeater information.
*   **Detailed Forecasts:**
    *   **8-Hour Hourly Forecast:** Shows temperature and conditions for the next 8 hours.
    *   **5-Day Daily Forecast:** Provides a summary for the next 5 days, including highs/lows and conditions.
*   **Integrated Web View:** Allows you to display and browse web pages (e.g., radar sites, weather news) directly within the app.
*   **Customizable Web Sources:** Add, manage, and switch between your favorite weather websites.
*   **Configurable Check Interval:** Set how often the application checks for new alerts and updates forecasts.
*   **User Interface:**
    *   Clear display of current alerts, forecasts, and logs.
    *   Top status bar showing repeater info, location, check interval, next check countdown, and current time.
    *   Optional Dark Mode.
    *   Full-screen mode (F11).
*   **Logging:** Keeps a running log of application activities and fetched data.
*   **Settings Management:** Save and load preferences, including backup and restore options.

## 3. Getting Started

### Setting Your Location

The most crucial first step is to set your location. The application uses this to fetch relevant alerts and forecasts.

1.  Go to **File > Preferences...**.
2.  In the "Preferences" dialog, find the **"Location (US Zip/Airport ID)"** field.
3.  Enter either:
    *   A **5-digit US Zip Code** (e.g., `90210`).
    *   A **3-letter US Airport ID** (e.g., `SLO` for San Luis Obispo County Regional Airport). The application will attempt to prefix it with 'K' (e.g., `KSLO`) for NWS lookup.
    *   A **4-letter NWS Station ID** (e.g., `KSFO` for San Francisco International Airport).
4.  Click **"OK"**.

The application will then attempt to find coordinates for this location and start fetching data.

## 4. Understanding the Interface

The main window is divided into several key areas:

### A. Top Status Bar

Located at the very top of the application, this bar provides at-a-glance information:
*   **Repeater:** Displays the custom repeater announcement text (if set in Preferences).
*   **Location:** Shows the currently monitored Location ID.
*   **Interval:** Indicates the current weather check interval.
*   **Web View Check Box:** Displays the current and potential website views.
*   **Next Check:** A countdown timer showing when the next automatic check for alerts and forecasts will occur. It will show "(Paused)" if timed activities are disabled.
*   **Time:** Displays the current system time.

### B. Current Alerts Area

*   **Location:** Left side of the main content area, below the top status bar.
*   **Function:** Displays any active NWS alerts for your set location.
*   **Appearance:**
    *   Warnings are typically shown in **red**.
    *   Watches in **orange**.
    *   Advisories in **blue**.
    *   If no alerts are active, it will state "No active alerts for [your location]".
*   **Visibility:** Can be toggled via **View > Show Current Alerts Area**.

### C. Station Forecasts Area

*   **Location:** Right side of the main content area, below the top status bar.
*   **Function:** Shows detailed weather forecasts.
*   **Sections:**
    *   **8-Hour Forecast:** Displays hourly conditions, temperature, and a short forecast for the next 8 hours.
    *   **5-Day Forecast:** Provides a summary for the next 5 days, including period name (e.g., "Tonight", "Monday"), high/low temperature, and a short forecast.
*   **Visibility:** Can be toggled via **View > Show Station Forecasts Area**.

### D. Web View Panel

*   **Location:** The large panel in the middle/upper section of the window (if QWebEngineView is available).
*   **Function:** Displays web content. This is where your selected radar site or other web sources will load.
*   **Note:** If `PySide6.QtWebEngineWidgets` is not installed or fails to load, this panel will show a message indicating it's unavailable.

### E. Log Panel

*   **Location:** The panel at the bottom of the window.
*   **Function:** Displays a running log of application events, such as:
    *   Initialization messages.
    *   Settings being loaded or saved.
    *   Fetching alerts and forecasts.
    *   TTS announcements.
    *   Errors or warnings.
*   **Visibility:** Can be toggled via **View > Show Log Panel**.

## 5. Menu Bar Guide

### File Menu

*   **Preferences...**: Opens a dialog to configure:
    *   **Repeater Announcement:** Custom text to be spoken after alerts or when manually triggered.
    *   **Location (US Zip/Airport ID):** Set the location to monitor.
    *   **Check Interval:** How often the app checks for new data (e.g., 5 Minutes, 15 Minutes, 1 Hour).
*   **Backup Settings...**: Allows you to save your current application settings (including location, interval, web sources, UI states) to a backup file.
*   **Restore Settings...**: Allows you to load settings from a previously saved backup file.
*   **Exit (Ctrl+Q)**: Closes the application after confirmation.

### View Menu

*   **Web Sources**: A submenu to manage and select web pages displayed in the Web View Panel.
    *   **[List of Saved Sources]**: Click a saved source name to load its URL in the web view. The currently active source is checked.
    *   **Add New Source...**: Opens a dialog to manually enter a display name and URL for a new web source.
    *   **Add Current View as Source...**: If you've navigated to a new page within the web view, this option lets you save that current URL as a new named source.
    *   **Manage Sources...**: Opens a dialog to reorder, edit, or delete your saved web sources.
*   **Show Log Panel**: Toggles the visibility of the Log Panel.
*   **Show Current Alerts Area**: Toggles the visibility of the Current Alerts display.
*   **Show Station Forecasts Area**: Toggles the visibility of the Station Forecasts display.
*   **Toggle Full Screen (F11)**: Switches the application window between full-screen and normal mode.
*   **Enable Dark Mode**: Toggles a dark color scheme for the application interface.

### Actions Menu

*   **Announce Alerts & Start Timer**:
    *   **Checked:** Enables automatic weather checks at the specified interval and enables TTS announcements for new alerts and repeater info. The "Next Check" countdown will be active.
    *   **Unchecked:** Disables automatic checks and TTS announcements related to the timer. If "Auto-Refresh Content" is also off, the timer pauses.
*   **Auto-Refresh Content**:
    *   **Checked:** Enables automatic reloading of the web content in the Web View panel at each check interval. The "Next Check" countdown will be active.
    *   **Unchecked:** The web content will only load when a source is selected or if "Announce Alerts & Start Timer" is active and triggers a check cycle. If "Announce Alerts" is also off, the timer pauses.
*   **Speak Repeater Info & Reset Timer**:
    *   Immediately speaks the configured repeater information (if "Announce Alerts" is enabled).
    *   Resets the "Next Check" countdown timer and triggers an immediate check cycle if timed activities are enabled.

### Help Menu

*   **View Help on GitHub**: Opens the application's main help page on GitHub in your default web browser.
*   **About Weather Alert Monitor...**: Displays a dialog with information about the application, its version, and the author.

## 6. Core Functionality

### Weather Alerts

The application periodically checks the NWS ATOM feed for active alerts relevant to your configured location.
*   New alerts are displayed in the "Current Alerts Area."
*   If "Announce Alerts & Start Timer" is active, new alerts will be announced via TTS.
*   The system keeps track of `seen_alert_ids` to avoid re-announcing old alerts during the current session.

### Forecasts

Forecasts are fetched from the NWS API based on the coordinates derived from your location ID.
*   **8-Hour Forecast:** Updated with each check cycle.
*   **5-Day Forecast:** Updated with each check cycle.
*   Displayed in the "Station Forecasts Area."

### Web Content Viewing

*   The Web View Panel can display any web page.
*   You can manage a list of favorite "Web Sources" for quick access (e.g., local radar, weather news).
*   PDF files selected as sources will attempt to open in your system's default PDF viewer.

### Text-to-Speech (TTS) Announcements

*   Requires a working TTS engine on your system (`pyttsx3` library).
*   Announces new weather alerts and the repeater information.
*   Can be toggled on/off with the "Announce Alerts & Start Timer" action.

## 7. Settings and Configuration

Most settings are managed through **File > Preferences...** or the **View** and **Actions** menus. Settings are automatically saved when changed and upon exiting the application.

*   **Location ID:** Crucial for relevant data.
*   **Check Interval:** Balances how up-to-date your information is with how frequently the app makes network requests.
*   **Repeater Announcement:** Useful for amateur radio operators or for a custom audible station ID.
*   **Web Sources Management:** Keep your most-used weather sites handy.
*   **UI Toggles:** Customize the interface to show only what you need.
*   **Dark Mode:** For user preference in visual styling.

## 8. Troubleshooting/Notes

*   **WebEngineView Requirement:** The Web View panel relies on `PySide6.QtWebEngineWidgets`. If this component is missing from your PySide6 installation, the web view will be disabled. You might need to install a version of PySide6 that includes it (e.g., `pip install PySide6`).
*   **Zip Code Lookup:** Geocoding US zip codes to coordinates requires the `pgeocode` and `pandas` libraries. If these are not installed (`pip install pgeocode pandas`), zip code lookup will fail, and you'll need to use an Airport/NWS Station ID.
*   **TTS Engine Issues:** If TTS does not work, ensure you have a compatible TTS engine installed and configured on your operating system. The application will log errors if `pyttsx3` fails to initialize.
*   **NWS API:** The application relies on the NWS API. If the API is down or changes significantly, functionality may be affected.