# Privacy Policy — Sweet Calendar

**Last updated:** December 22, 2026  
**Application:** Sweet Calendar  
**Package name:** `com.sweetcalendar`  
**Developer:** Aaron Izadi  
**Contact:** izadi.vishkaei@gmail.com

## 1. Introduction

Sweet Calendar is a personal calendar, task management, habit tracking, and reminder application designed to help users organize their daily activities.

Your privacy is important to us. Sweet Calendar is designed around a **local-first approach**: your personal tasks, habits, notes, profile information, and application preferences are stored locally on your device.

We do not operate user accounts or developer-managed backend servers that store your personal application data. The application does not include third-party advertising or analytics SDKs.

This Privacy Policy explains what information Sweet Calendar stores, what information may be transmitted when you use certain features, how third-party services are involved, and what choices you have regarding your information.

## 2. Information Stored on Your Device

Sweet Calendar stores information locally using Android's private application storage, including its Room/SQLite database and application preferences.

Depending on the features you use, this information may include:

### 2.1 Tasks, Habits, and Calendar Information

- Task and to-do titles and descriptions.
- Notes associated with tasks and activities.
- Due dates, scheduled dates, and completion dates.
- Categories, priorities, and recurrence settings.
- Habit and routine information.
- Task subtasks and completion states.
- Reminder schedules and related configuration.

### 2.2 Profile Information

If you choose to enter profile information, the application may store:

- Display name.
- Birthday.

Providing this information is optional.

### 2.3 Application Preferences

The application may store your preferences, including:

- Theme and appearance settings.
- Dark mode preferences.
- Calendar system preferences (Jalali or Gregorian).
- Other application configuration settings.

### 2.4 Cached Calendar Information

Holiday and special-occasion information retrieved from supported online services may be cached locally to improve performance and allow previously retrieved information to remain available offline.

**Important:** The information described in this section is stored locally. Sweet Calendar does not routinely upload your tasks, habits, notes, profile information, or personal calendar entries to developer-operated servers or the third-party calendar information providers described below.

## 3. Information Transmitted Over the Internet

Sweet Calendar uses an Internet connection to retrieve public holiday information and historical or special-occasion information when you access the relevant features.

The application currently integrates with the following external services:

| Service | Purpose | Information included in requests |
|---|---|---|
| [time.ir](https://time.ir) (`api.time.ir`) | Iranian and Jalali calendar events | Requested month and year; an API key header if configured in the application build. |
| [Nager.Date](https://date.nager.at) | Public holidays | Country code and requested year. |
| [Wikimedia REST API](https://www.mediawiki.org/wiki/Wikifeeds) | Historical and special-occasion summaries | Requested month and day, along with a User-Agent identifying the application. |
| [Muffinlabs On This Date](https://history.muffinlabs.com) | Historical events and information | Requested date in the API request path. |

These requests are made to retrieve public calendar information. They do not intentionally include your personal tasks, habits, notes, profile information, or private calendar entries.

### 3.1 Technical Information Visible to Third-Party Services

When your device connects to an external service, that service may receive certain technical information associated with the network request, such as:

- Your device's public IP address.
- Request timestamps.
- HTTP headers, including the application's User-Agent where applicable.
- Standard connection and diagnostic metadata processed by the service or its infrastructure.

This information is transmitted as part of normal Internet communication.

Sweet Calendar does not operate these third-party services and does not control how they independently collect, process, retain, or disclose information they receive.

Their handling of information is subject to their own policies and practices.

### 3.2 API Key Configuration

The time.ir integration may use a `TIME_IR_API_KEY` value configured by the developer during the application build process.

If this value is included in a release build, it is transmitted to the time.ir service as an HTTP request header.

An API key is a technical credential, not a personal user identifier. However, API keys embedded in distributed applications may be extracted by technically capable individuals.

The developer is responsible for managing the key, monitoring its usage, and rotating or replacing it when necessary.

## 4. Permissions and Their Purposes

Sweet Calendar requests certain Android permissions to provide its calendar, notification, and export functionality.

### 4.1 Internet Access

**Purpose:** Retrieve public holiday and historical-event information from supported external services.

Without Internet access, online calendar information cannot be refreshed. Previously cached information may remain available.

### 4.2 Notifications

**Purpose:** Display reminders and notifications for scheduled tasks and habits.

You can control notification permissions through Android settings. If notifications are disabled, the application may not be able to display reminders.

### 4.3 Exact Alarm Scheduling

**Purpose:** Schedule reminders to trigger at the times configured by you.

The application uses Android alarm scheduling capabilities where permitted. If exact alarm scheduling is unavailable or restricted, the application may use inexact scheduling as a fallback, which can result in delayed reminders.

### 4.4 Full-Screen Intent

**Purpose:** Display a full-screen alarm or reminder interface when supported and permitted by Android.

The availability of this functionality depends on Android's system rules and your device settings.

### 4.5 Boot Completed

**Purpose:** Restore or reschedule previously configured reminders after your device restarts.

### 4.6 Legacy Storage Permissions

On Android 9 and earlier, legacy storage access may be required to save exported files to the public Downloads directory.

On modern Android versions, the application uses supported storage mechanisms, including MediaStore, without requesting broad storage access for ordinary exports.

Permissions are used only to support the corresponding application functionality.

## 5. Data Sharing and Disclosure

Sweet Calendar does not sell, rent, or trade your personal information.

The application does not include third-party advertising or analytics SDKs in its current implementation.

We do not operate a backend service that receives and stores your personal tasks, habits, notes, or profile information.

### 5.1 Sharing Exported Information

Sweet Calendar may allow you to export information into formats such as:

- CSV
- Excel
- PDF

Exported files are generated on your device.

When you choose to share an exported file, Android's sharing interface allows you to select another application or destination, such as an email client or cloud storage provider.

Once you share a file, its handling is governed by the privacy practices of the application or service you choose.

Sweet Calendar does not control what happens to files after you intentionally share or upload them.

### 5.2 Third-Party Services

The external services described in Section 3 receive the information necessary to process their respective requests.

Their processing activities are independent of Sweet Calendar. We encourage you to review their respective privacy policies and terms where available.

## 6. Data Retention and Deletion

### 6.1 Locally Stored Application Data

Your tasks, habits, profile information, preferences, and cached calendar information remain in the application's private storage until they are deleted or the application data is cleared.

You can remove this information by:

- Using available deletion functionality within the application.
- Clearing Sweet Calendar's application data through Android settings.
- Uninstalling Sweet Calendar.

Uninstalling the application normally removes its private databases, preferences, and application-managed cache.

### 6.2 Exported Files

Files exported to public storage, including the Downloads directory, are separate from the application's private storage.

Uninstalling Sweet Calendar does not automatically delete exported files.

You are responsible for deleting exported files that you no longer need.

### 6.3 Third-Party Service Records

Sweet Calendar does not control the retention or deletion of technical information independently recorded by third-party API providers.

Requests to those providers concerning information they process must be directed to the relevant provider.

## 7. Data Security

Sweet Calendar is designed to minimize the transmission of personal information.

The application uses Android's private application storage for its locally stored data and HTTPS for supported external API requests.

The application does not maintain a developer-operated database containing users' personal tasks, habits, notes, or profile information.

Although reasonable technical measures are used to protect information within the application's architecture, no application or electronic storage method can guarantee absolute security.

You should also protect your device using appropriate screen-lock and device-security settings.

## 8. Backups and Device Transfers

Sweet Calendar has `android:allowBackup` disabled in its Android application configuration.

Consequently, standard Android Auto Backup is not enabled for the application's data by default.

This means your Sweet Calendar information may not automatically be restored if you uninstall the application, replace your device, or reinstall it.

This setting does not necessarily control every manufacturer-specific backup, device migration, or other system-level data handling mechanism.

We recommend keeping your own copies of important information through the application's available export functionality.

## 9. Children's Privacy

Sweet Calendar is not specifically designed or directed toward children under the age of 13.

The application does not intentionally collect personal information from children through user accounts or developer-operated backend services.

We do not knowingly solicit personal information from children.

If you believe that a child has provided personal information to an external service through the use of the application, please contact the relevant service provider.

Applicable minimum-age and children's privacy requirements may differ depending on the user's country or region.

## 10. Privacy Rights and Regional Considerations

Depending on your location and applicable privacy legislation, you may have certain rights concerning your personal information.

These rights may include:

- The right to request access to personal information.
- The right to request correction of inaccurate information.
- The right to request deletion of personal information.
- The right to object to certain processing activities.
- The right to request restriction of processing.
- The right to data portability, where applicable.
- The right to lodge a complaint with a competent data protection authority.

### 10.1 Locally Stored Information

Because Sweet Calendar stores personal application information locally and does not maintain a developer-operated backend containing that information, the developer generally does not have direct access to retrieve, modify, or delete your local application database remotely.

You can manage or delete locally stored information through the application or your Android device settings.

### 10.2 European Economic Area and GDPR

For users in the European Economic Area (EEA), the General Data Protection Regulation (GDPR) may apply depending on the circumstances of the processing.

Where applicable, requests concerning information processed by the developer can be submitted using the contact information in Section 13.

Information independently processed by third-party API providers is subject to their respective privacy practices and applicable legal obligations.

You may also have the right to lodge a complaint with your local data protection supervisory authority.

## 11. Third-Party Services and External Links

Sweet Calendar may communicate with or reference third-party services to provide calendar and historical information.

These services operate independently and have their own privacy policies, terms, and data-handling practices.

For additional information, you can visit:

- [time.ir](https://time.ir)
- [Nager.Date](https://date.nager.at)
- [Wikimedia Foundation Privacy Policy](https://foundation.wikimedia.org/wiki/Policy:Privacy_policy)
- [Muffinlabs On This Date](https://history.muffinlabs.com)

We are not responsible for the content, availability, or privacy practices of external services.

## 12. Changes to This Privacy Policy

This Privacy Policy may be updated when Sweet Calendar introduces new features, changes its integrations, or modifies its information-handling practices.

When an update is made, the **Last updated** date at the beginning of this document will be revised.

Significant changes may also be communicated through appropriate application or distribution channels.

We encourage users to review this policy periodically.

## 13. Contact Information

If you have questions, concerns, or requests regarding this Privacy Policy or Sweet Calendar's privacy practices, you can contact the developer at:

**Developer:** Aaron Izadi  
**Email:** [izadi.vishkaei@gmail.com](mailto:izadi.vishkaei@gmail.com)

Please include "Sweet Calendar Privacy" in the subject line to help identify your inquiry.

---

**Application:** Sweet Calendar  
**Package:** `com.sweetcalendar`  
**Developer:** Aaron Izadi  
**Last updated:** December 22, 2026
