# JavaScript Practice Projects

A collection of three browser-based projects built to practice JavaScript, DOM manipulation, browser APIs, asynchronous requests, and client-side data storage.

## Description

These projects were developed primarily as JavaScript practice exercises. The main focus was implementing application behavior, working with browser APIs, manipulating page elements, handling user input, and communicating with an external API.

The HTML structure and most of the CSS styling were written with AI assistance. I used these projects mainly to practice and strengthen my JavaScript skills rather than to demonstrate advanced HTML or CSS development.

The repository includes three standalone projects:

- A Weather App that retrieves live weather information and a seven-day forecast from the Open-Meteo API.
- A Task Manager that stores tasks locally in the browser using IndexedDB.
- A Certificate Generator that validates form inputs, updates a certificate preview dynamically, and uses the browser's print functionality.

## Technologies and APIs

- HTML5
- CSS3 (AI-assisted markup and styling)
- Vanilla JavaScript
- DOM manipulation and event handling
- Fetch API and asynchronous JavaScript (`async` / `await`)
- Open-Meteo Geocoding API and Forecast API
- IndexedDB
- Browser File API and object URLs (`URL.createObjectURL` / `URL.revokeObjectURL`)
- Browser APIs: File API, temporary object URLs, and browser printing (`window.print`)

## Projects

### 1. Weather App

A browser-based weather application that allows users to search for a city and view its current weather conditions alongside a seven-day forecast.

**Features:**

- Search for a city by name.
- Convert the city name into geographic coordinates using the Open-Meteo Geocoding API.
- Retrieve current temperature, relative humidity, wind speed, and local time.
- Display a seven-day forecast with minimum and maximum temperatures and expected rainfall.
- Set Cairo as a quick-search option; the application also loads Cairo automatically when opened.
- Display loading feedback while requests are in progress.
- Handle empty searches, cities that cannot be found, and request timeouts.
- Use `AbortController` to cancel requests that exceed the configured timeout.

**JavaScript concepts practiced:** Fetch API, `async` / `await`, promises, URL construction and query parameters, JSON responses, DOM updates, event listeners, error handling, and `AbortController`.

**External services:**

- [Open-Meteo Geocoding API](https://geocoding-api.open-meteo.com/v1/search)
- [Open-Meteo Forecast API](https://api.open-meteo.com/v1/forecast)

The supplied code does not include an API key. An internet connection is required to retrieve weather data.

#### Screenshots

| Main Weather Interface | Responsive Search Results | Error Handling |
|:---:|:---:|:---:|
| <img src="Screenshots/Weather%20App/WeatherAppMainUI.png" alt="Weather app main interface" width="100%"> | <img src="Screenshots/Weather%20App/ResponsiveSearch.png" alt="Weather results in a responsive layout" width="100%"> | <img src="Screenshots/Weather%20App/ErrorHandling.png" alt="Weather app city-not-found error" width="100%"> |

### 2. Task Manager (IndexedDB)

A single-page task management application that allows users to create and organize tasks, update their status, search and filter the list, and retain task data between page visits using IndexedDB.

**Features:**

- Add tasks with a required title and an optional description.
- Assign each new task a creation date and a pending status.
- Mark tasks as done or return them to pending.
- Delete individual tasks after confirmation.
- Clear all stored tasks after confirmation.
- Seed the application with sample tasks.
- Filter tasks by All, Pending, or Done.
- Search task titles and descriptions.
- Display total, pending, completed, and currently visible task counts.
- Persist task records in the browser using IndexedDB, so they remain available after a page refresh.
- Add a task using `Ctrl + Enter`.
- Use event delegation to handle actions on dynamically created task cards.

**JavaScript concepts practiced:** IndexedDB database creation and upgrades, object stores, asynchronous database requests, CRUD-style operations, DOM creation and manipulation, event delegation, array methods, filtering, and browser-local persistence.

**Data storage note:** Tasks are stored locally in the browser under the `tasksDb` IndexedDB database. They are not stored on a server, synchronized between devices, or shared between different browser profiles/origins. Clearing the browser's site data can remove the saved tasks.

#### Screenshots

| Task Manager Main Interface | Pending Tasks | Search and Filtering |
|:---:|:---:|:---:|
| <img src="Screenshots/Task%20Manager/TaskManagerMainUI.png" alt="Task manager main interface" width="100%"> | <img src="Screenshots/Task%20Manager/ShowingPendingTasks.png" alt="Task manager showing pending tasks" width="100%"> | <img src="Screenshots/Task%20Manager/ResponsiveSearching.png" alt="Task manager search results" width="100%"> |

### 3. Certificate Generator

A browser-based certificate generator that collects certificate details, validates the supplied information, and updates a certificate preview as the user enters data.

**Features:**

- Enter a student's name, course name, instructor name, issue date, and certificate serial.
- Preview certificate text changes immediately as form fields are edited.
- Upload a signature image and display it in the certificate preview.
- Validate the required fields before enabling printing.
- Require a student name of at least three characters.
- Require a course name of at least six characters and an instructor name of at least three characters.
- Validate the certificate serial as at least six characters, containing only letters, numbers, and hyphens.
- Format the issue date for display on the certificate.
- Reset the form and restore the default signature.
- Populate example text fields using the Fill Demo button.
- Open the browser print dialog and format the certificate for A4 landscape printing.

**JavaScript concepts practiced:** DOM selection and updates, input and change events, form validation, file input handling, the File API, temporary object URLs, memory cleanup with `URL.revokeObjectURL`, date formatting, and the browser print API.

**Included assets:** The project folder contains the certificate logo, seal, default signature, and demo signature images used by the page.

#### Screenshots

| Certificate Generator | Valid Data Entered | Print Preview |
|:---:|:---:|:---:|
| <img src="Screenshots/Certificate%20Generator/MainUI.png" alt="Certificate generator main interface" width="100%"> | <img src="Screenshots/Certificate%20Generator/ValidDataEntered.png" alt="Certificate preview with valid information entered" width="100%"> | <img src="Screenshots/Certificate%20Generator/ReadyToPrint.png" alt="Certificate in the browser print preview" width="100%"> |

## Repository Structure

Each project is a standalone HTML page. The Certificate Generator also includes its image assets. Screenshots are kept separately and organized into one folder per project.

```text
JavaScript-Practice-Projects/
│
├── README.md
│
├── Weather App/
│   └── Weather App.html
│
├── Task Manager/
│   └── Task Manager.html
│
├── Certificate Generator/
│   ├── Certificate Generator.html
│   ├── logo.png
│   ├── Certified.png
│   ├── DefaultSig.png
│   └── Sig2.png
│
└── Screenshots/
    ├── Weather App/
    ├── Task Manager/
    └── Certificate Generator/
```

## How to Clone the Repository

```bash
git clone https://github.com/HeshamSallem510/JavaScript-Practice-Projects.git
```

## How to Run

These projects do not require a build process, package installation, or a JavaScript framework.

1. Clone or download the repository.
2. Open the folder of the project you want to run.
3. Start a local development server from the repository root (for example, using the Live Server extension in Visual Studio Code).
4. Open the corresponding HTML file in your browser.

A local development server is recommended, especially for the Weather App's cross-origin API requests and the Task Manager's IndexedDB storage. The Weather App also requires an internet connection. No server-side application or database setup is included.

## Notes and Known Limitations

- These projects were created primarily to practice JavaScript. The HTML structure and most CSS styling were AI-assisted.
- The projects are small, standalone browser applications. There is no Node.js tooling, package manager, or build output in the supplied source, so a `.gitignore` file is not essential.
- The Weather App depends on the availability of the Open-Meteo services and an internet connection.
- The Task Manager stores data in the current browser's IndexedDB storage. It does not provide accounts, cloud backup, or cross-device synchronization.
- The Certificate Generator does not save certificates to a database or issue verifiable certificate records. Printing is handled by the browser.
- In the supplied Certificate Generator files, the HTML refers to `Logo.png` while the image is named `logo.png`, and the demo button refers to `sig2.png` while the supplied image is named `Sig2.png`. Windows file systems are commonly case-insensitive, but Linux-based hosting is case-sensitive. Make the reference and filename casing match before deploying the page to a case-sensitive host.
- The Certificate Generator's Fill Demo button populates the text fields and displays the demo signature image, but the print validation checks whether a signature file was selected through the file input. Therefore, using Fill Demo alone does not satisfy the signature-upload requirement.

## What These Projects Helped Me Practice

- Working with the DOM and updating page content dynamically.
- Handling user interactions through event listeners and event delegation.
- Making asynchronous HTTP requests using Fetch and `async` / `await`.
- Consuming real external APIs and handling their JSON responses.
- Building loading, validation, and error states for user interfaces.
- Creating, reading, updating, and deleting records in IndexedDB.
- Understanding browser-side persistence and origin-specific storage.
- Working with the File API and temporary object URLs for image previews.
- Validating user input and keeping a live preview synchronized with form values.
- Using browser functionality such as printing and local file access.

## Author

**Hesham Sallem**

GitHub: [HeshamSallem510](https://github.com/HeshamSallem510)
