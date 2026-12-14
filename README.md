# CareerTrack

CareerTrack is a small, private job search tracker. Keep the roles you are exploring, track each application’s status, and see your progress at a glance. Your information stays in your browser—there is no account, server, or paid service.

> **Portfolio project:** Built with plain HTML, CSS, and JavaScript to demonstrate responsive interface design, CRUD interactions, search and filtering, and browser storage.

## Preview

Add a screenshot of the app here when you are ready:

```text
![CareerTrack dashboard](screenshots/dashboard.png)
```

## Features

- Dashboard cards for all applications, in-progress applications, interviews, and offers.
- Add, edit, and delete applications.
- Save company, role, application date, posting URL, notes, and status.
- Track five statuses: Saved, Applied, Interview, Rejected, and Offer.
- Search by company or role and filter by status.
- Responsive layout for desktop and mobile.
- Saves data in browser LocalStorage. The app starts empty; there is no demo data to remove.
- No framework, backend, account, or paid service required.

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Browser LocalStorage

## Run it locally

1. Download or clone this repository to your computer.
2. Open the `careertrack` folder.
3. Double-click `index.html` to open the app in a modern browser.
4. Select **Add application** to record your first role.

No installation or build step is needed. For a more realistic local web address, open the folder in Visual Studio Code and use the free **Live Server** extension, then select **Go Live**. The app works offline after its fonts have loaded once; the optional fonts come from Google Fonts, and system fonts are used if they are unavailable.

## Your data and privacy

Applications are stored in LocalStorage in the browser profile on the device where you use the app. They are not sent to a server. Clearing that browser’s site data, changing browser profiles, or using a different device will not carry the records over. Keep your own backup if the information matters to you.

## Project files

```text
careertrack/
├── index.html    # Page structure
├── styles.css    # Layout, colors, and responsive design
├── app.js        # Application features and LocalStorage
└── README.md     # Project guide
```
