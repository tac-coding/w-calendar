# Privacy Policy - W Calendar

Effective date: November 28, 2026
Publisher: TC Tools

W Calendar runs on your Windows PC without developer servers, analytics, or crash telemetry.

## 1. Data W Calendar accesses

- Google Calendar: When you connect a Google account, W Calendar connects from your PC to the Google Calendar API to list your calendars and read, create, edit, or delete events on calendars you choose.
- Outlook / Microsoft 365: When you connect a Microsoft account, W Calendar connects from your PC to Microsoft Graph to read, create, edit, or delete events on calendars you choose.
- HTTPS iCal feeds: When you add an `.ics` URL, W Calendar downloads that calendar feed from the HTTPS host you configure.
- Microsoft Store licensing: When installed from the Microsoft Store, W Calendar queries the Windows Store runtime to verify your Pro add-on license.

## 2. Local storage

- Settings, encrypted OAuth tokens, license state, and cached calendar events stay on your PC under `%LOCALAPPDATA%\WCalendar`.
- OAuth credentials, tokens, license records, and cached events are encrypted using Windows DPAPI scoped to your Windows user account.
- Folder access permissions under `%LOCALAPPDATA%\WCalendar` are restricted to your Windows user account.

## 3. Sharing and retention

W Calendar does not send, log, or sell personal information or calendar data to TC Tools or third parties. Removing an account or iCal feed in Settings deletes its local tokens and cached events from your device.

## 4. Google API Services User Data Policy

W Calendar's use of information received from Google APIs follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.
