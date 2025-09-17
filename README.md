
# Healthmate

Healthmate is a modern React-based health management platform designed to help patients and doctors manage appointments, analyze health data, upload medical documents, and stay informed with notifications. The app features a clean UI and interactive dashboards for both patients and healthcare providers.
##  Live Demo
 [https://healthmatea.netlify.app/](https://healthmatea.netlify.app/)
## Features

- **Patient Dashboard**: View personal health information, current vitals, upcoming appointments, and medications. Quick actions for scheduling appointments, viewing records, and updating profile.
- **Doctor Portal**: Doctors can view their patient list, today's schedule, and statistics. Actions include adding new patients, generating reports, viewing calendar, and interacting with patient records.
- **Appointment Scheduler**: Book, reschedule, or cancel appointments. See available doctors and appointment types. Interactive booking form and appointment management.
- **Analysis Results**: Visualize health analysis, trends, and receive personalized recommendations. Actions to download, share, or schedule follow-ups.
- **Health Charts**: Track metrics like blood pressure, heart rate, weight, glucose, and cholesterol. Export data, share reports, and set health goals.
- **Document Upload**: Upload, view, download, and share medical documents. Drag-and-drop support and category selection.
- **Notification Center**: Receive and manage notifications for appointments, medications, test results, health tips, and system updates. Mark as read, delete, or clear notifications. Notification settings available.

## Project Structure
```
healthmate/
├── public/                # Static files and index.html
├── src/
│   ├── components/        # Main React components
│   ├── styles/            # CSS files for each component
│   ├── App.js             # Main app entry
│   └── ...
├── package.json           # Project metadata and scripts
└── README.md              # Project documentation
```

## Main Components & Actions

| Component              | Key Actions Enabled                                 |
|-----------------------|-----------------------------------------------------|
| PatientDashboard      | Schedule Appointment, View Records, Update Profile   |
| DoctorPortal          | Add Patient, Generate Report, View Calendar, Interact with Patient Records |
| AppointmentScheduler  | Book, Reschedule, Cancel Appointment                |
| AnalysisResults       | Download Report, Share with Doctor, Schedule Follow-up |
| HealthCharts          | Export Data, Share Report, Set Goals                |
| DocumentUpload        | Upload, View, Download, Share, Remove Document      |
| NotificationCenter    | Mark as Read, Delete, Clear All, Settings           |

## Customization
- Edit styles in `src/styles/` for a personalized look.
- Add new actions or features in `src/components/`.

## Upcoming Add ons
- Going to add an LLM interaction for users in order to get custom health support and also analyzing the results and assisting each user individually based on it's health report
- for that we need to segregate all reports that's where llm helps and create a custom support for the users
