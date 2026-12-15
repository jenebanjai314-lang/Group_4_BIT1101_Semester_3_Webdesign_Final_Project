![](https://img.shields.io/badge/Limkokwing%20University-DCOMP%20204-145C3C)

# Origin SL

**Origin SL** is a student web design prototype for digital birth registration and family records in Sierra Leone. It explores how parents and legal guardians could start a birth registration online, keep their children's records in one place, and follow each application's progress through a responsive website.

> **Note:** This is an academic prototype. It uses sample or test information, is not a live government service, and does not hold verified citizen records. Do not enter real personal data.

- **Course:** DCOMP 204 Web Design (Final Project, 35%, 100 marks)
- **Group:** Group 4, BIT1101, Semester 3
- **Institution:** Limkokwing University of Creative Technology, Sierra Leone
- **Department:** Information and Communication Technology
- **Examiner:** Amadu Kamara (amadu.kamara@limkokwing.edu.sl)
- **Submission:** Week 11, Semester 3

## Table of Contents

1. [Project Goals](#project-goals)
2. [Problem Statement](#problem-statement)
3. [Features](#features)
4. [Target Users and Persona](#target-users-and-persona)
5. [Requirements](#requirements)
6. [Information Architecture](#information-architecture)
7. [Project Structure](#project-structure)
8. [Design System](#design-system)
9. [Built With](#built-with)
10. [Live Demo and Video](#live-demo)
11. [Getting Started](#getting-started)
12. [Testing and Quality Assurance](#testing-and-quality-assurance)
13. [Project Status](#project-status)
14. [Limitations](#limitations)
15. [Future Improvements](#future-improvements)
16. [Team](#team)
17. [Documentation](#documentation)
18. [References](#references)
19. [Acknowledgments](#acknowledgments)
20. [Contributing](#contributing)
21. [License](#license)

## Project Goals

- Help families understand the birth registration process and what to prepare before visiting an office.
- Provide a guided three-step registration flow: person's details, parents' details, and review and submission.
- Present family records and application statuses (`Submitted`, `Under review`, `Ready`) in one portal.
- Give clear collection guidance for the Records Office in Freetown, including what to bring.
- Design pages that adapt to mobile and desktop screens (mobile-first).

## Problem Statement

In Sierra Leone, registering a child's birth and obtaining an official birth certificate often means stressful, time-consuming trips to government offices, long queues, and uncertainty about whether an application has been submitted, is under review, or is ready for collection. Three connected problems follow:

- **Access burden:** applicants must make physical visits, often with a young child, to begin and follow up a registration.
- **Lack of visibility:** applicants cannot easily see an application's status, so they may travel without knowing whether a certificate is ready or what to bring.
- **Fragmented records:** families with more than one child have no single place to see each child's registration details and progress together.

**Proposed response:** a responsive, citizen-centred web platform where parents and guardians can start a registration from home or a hospital, organise family records in one dashboard, track each application's status, and receive a notification when a certificate is ready (concept), together with clear collection instructions.

Origin SL does not claim to replace the civil registration authority. It is proposed as a convenient, well-designed digital starting point.

### Why this matters

Birth registration is a right. The Convention on the Rights of the Child states that a child shall be registered immediately after birth (United Nations General Assembly, 1989). UNICEF (2013) describes birth registration as a key to other rights, and a birth certificate may later be needed for education, health care, social assistance, employment and a passport.

## Features

**Public pages**
- **Home:** hero section, "Three simple steps" process, benefits, and a "Ready to register?" banner.
- **About Us:** mission ("Simplify Registration"), vision ("Every Child, Documented"), and key benefits.
- **Services:** six service cards (Online Birth Registration, Child and Family Records, Application Tracking, SMS Notifications, Parent Account Management, Certificate Collection Guidance).
- **Eligibility:** who can register (parents, legal guardians, older children), a "Before you start" checklist, and a prototype note.
- **FAQ:** expandable answers on registration, collection and support.
- **Contact & Help:** support details, a message form, and common contact questions.

**Authentication**
- **Log In:** sign in with NIN or phone number and password.
- **Create Account:** new parents and guardians sign up with personal details.

**Parent / guardian portal**
- **Dashboard:** summary counters (People added, Ready for collection, In progress), a "People you've added" list with status pills, My details, and the Collection point card.
- **People:** a dedicated view of all registered people and their records.
- **Add a Person:** three-step registration workflow with a "What you'll need" checklist.
- **Profile:** view and manage personal details such as NIN and phone number.

**Status and collection**
- Status labels: `Submitted`, `Under review`, `Ready`.
- Collection guidance: Records Office, Freetown, with the identification and reference number to bring.

> Prototype status: these are design elements. Real processing, SMS or email delivery, and official collection arrangements have **not** been verified.

## Target Users and Persona

| User group | Main need |
|---|---|
| **Primary:** parents and legal guardians registering newborns or undocumented children | Register without queues; see status; know where to collect |
| Families with multiple children | One dashboard for all records |
| Applicants preparing for collection | Clear collection guidance |
| Secondary: registration support officers | Accurate records ready for verification (officer interface not documented) |
| Academic demonstration users (Group 4 and assessors) | A stable, demonstrable prototype with sample data |

**Persona: Angella Yankuba**, a busy parent or guardian in Freetown who uses a smartphone or laptop. Her goals are to:
1. Register her child's birth online from home, instead of queueing with a child in a crowded place.
2. Log in simply with her NIN or phone number and password.
3. See all registered people in one dashboard, check each application's status, and receive an SMS when a certificate is ready.
4. Know exactly what to bring to the Records Office (ID and reference number).

The persona guided design decisions: when a choice was uncertain, the team asked whether it would help Angella finish her task on a phone, with limited time, and with confidence about what happens next.

### User journey

| Stage | User action | Page / touchpoint |
|---|---|---|
| 1. Explore and learn | Reads about the service and the three-step process | Home, About Us, Services, FAQ |
| 2. Log in or create account | Enters NIN or phone and password, or creates an account | Log In, Create Account |
| 3. Review dashboard | Reads counters, saved details, collection point, and people list | Dashboard |
| 4. Add a person | Reviews "What you'll need", then completes three steps | Add a Person |
| 5. Track and receive updates | Follows status changes; watches for SMS (concept) | Dashboard |
| 6. Collect certificate | Brings ID and reference number once status is Ready | Collection point card |

### Research basis

The research evidence is the team's analysis of the registration experience, not interviews or surveys. **No interviews, questionnaires or surveys with real parents are documented.** The four findings were:
1. Long queues and travel burden drive demand for an online start.
2. Mobile and laptop accessibility matters, with SMS updates preferred over repeated office visits.
3. Upfront checklists reduce form friction.
4. Visibility across several children builds confidence.

Usability testing with real parents and guardians is the recommended next step.

## Requirements

### Functional requirements

| ID | Requirement |
|---|---|
| FR1 | The system shall allow a new user to create an account. |
| FR2 | The system shall allow a returning user to log in using a NIN or phone number and a password. |
| FR3 | The system shall display summary counters: People added, Ready for collection and In progress. |
| FR4 | The system shall list each added person with initials badge, full name, date of birth and status. |
| FR5 | The system shall provide a three-step Add a Person workflow with Cancel and Next actions. |
| FR6 | The system shall show a "What you'll need" checklist alongside the form. |
| FR7 | The system shall validate form inputs, including the NIN or phone number format (nine or more characters, as documented for the prototype). |
| FR8 | The system shall present application statuses as Submitted, Under review or Ready. |
| FR9 | The system shall support an SMS or email notification when a certificate is ready (**concept**). |
| FR10 | The system shall display collection guidance: office and items to bring. |
| FR11 | The system shall provide a Profile page for saved personal details. |
| FR12 | The system shall provide public pages (Home, About Us, Services, Eligibility, FAQ, Contact and Help). |
| FR13 | The system shall allow a logged-in user to log out. |

### Non-functional requirements (design targets)

| Category | Target |
|---|---|
| Responsiveness | Layouts adapt to phone, tablet and desktop widths, mobile-first |
| Usability | Clear labels, guided steps, visible status, consistent navigation |
| Accessibility | Sufficient colour contrast, labelled fields, keyboard-operable controls (WCAG 2.1 target) |
| Consistency | Reusable colours, typography, buttons, cards and form components |
| Security and privacy | Children's and parents' details treated as sensitive; prototype uses sample data only |
| Compatibility | Works in current versions of common browsers |
| Availability | Deployed online and reachable by URL and QR code during Demo Week |
| Maintainability | Static, version-controlled source code in a Git repository |

## Information Architecture

### Sitemap

```
Origin SL (website root)
├── Public information
│   ├── Home ............................ index.html (repository root)
│   ├── About Us ........................ about.html
│   ├── Services ........................ services.html
│   ├── Eligibility ..................... (file name not yet stated)
│   ├── FAQ ............................. (file name not yet stated)
│   └── Contact & Help .................. (file name not yet stated)
├── Authentication
│   ├── Log In .......................... login.html
│   └── Create Account .................. register.html
└── Parent / guardian portal
    ├── Dashboard ....................... dashboard.html
    ├── People .......................... people.html
    ├── Add a Person .................... add-person.html
    └── Profile ......................... profile.html
```

Page files other than `index.html` are in the `pages/` folder. Confirm the exact file names when the team checks the links.

### Navigation patterns

| Pattern | Where | Contents |
|---|---|---|
| Public top header | Public pages | Logo; page links with active-page highlight; Login and Create Account buttons |
| Dashboard sidebar | Portal pages | Dark-green sidebar (`#0E3F2A`) with badge; Dashboard, People, Add a person, Profile; Logout at bottom |
| Wizard header and stepper | Add a Person | Top bar (Dashboard, Add a person, Logout) and three-stage stepper |
| Global footer | All pages | Services, Support, and Office & Info columns |

The sidebar and wizard header reduce choice once a user is inside the portal, so attention stays on the task.

### Registration workflow (Add a Person)

1. **Person's details:** full name, sex, date of birth (DD / MM / YYYY), place of birth, and NIN or phone number (nine or more characters).
2. **Parents' details:** both parents' full names.
3. **Review and submit:** the user checks everything before submission.

### Data organisation (conceptual)

- A **guardian account** (NIN or phone number and password) owns one or more **person records** (one-to-many).
- Each person record holds the Step 1 details and an application status, and links to parents' details from Step 2.
- A **collection point** (Records Office, Freetown, with a reference number) applies to records marked Ready.

The storage mechanism used by the prototype is not documented and is not claimed.

## Project Structure

```
Group_4_BIT1101_Semester_3_Webdesign_Final_Project/
├── index.html        Home page
├── README.md         This file
├── LICENSE           MIT licence
├── css/              Stylesheets
└── pages/            Other website pages (Log In, Dashboard, Add a Person, and so on)
```

## Design System

### Colour palette

| Colour | Hex | Role |
|---|---|---|
| Primary dark green | `#145C3C` | Wordmark, primary buttons, headings, active states |
| Dashboard sidebar green | `#0E3F2A` | Sidebar navigation in the portal |
| Gold accent | `#E5B84B` | Logo icon, check icons, highlights |
| White | `#FFFFFF` | Text on green; card and input surfaces |
| Warm off-white | `#F7F5ED` | Form panel background |

### Contrast checks (WCAG 2.1, calculated by the team)

| Pairing | Ratio | Assessment |
|---|---|---|
| White on `#145C3C` | 8.00:1 | AAA (normal text) |
| White on `#0E3F2A` | 11.91:1 | AAA (normal text) |
| `#145C3C` on `#F7F5ED` | 7.33:1 | AAA (normal text) |
| `#0E3F2A` on `#E5B84B` | 6.40:1 | AA (normal text) |
| `#E5B84B` on white or white on `#E5B84B` | 1.86:1 | **Fails** for text. Use gold only for icons, borders and accents, or for text on the dark sidebar green. |

These are calculations for the documented colours. They do not replace testing of the finished pages.

### Typography and components

- **Fonts:** Google Fonts (`Poppins`, `Plus Jakarta Sans`, `DM Sans`, as recorded in the project).
- **Icons:** Font Awesome 6.
- **Reusable components:** primary and cancel buttons, service cards, KPI cards, record rows, status pills, info cards, form fields with labels above and example text, stepper, and icons.

## Built With

- HTML5
- CSS3 (custom CSS, Grid and Flexbox, responsive design)
- Vanilla JavaScript (ES6+, `localStorage` and `sessionStorage`)
- Google Fonts
- Font Awesome 6
- Figma (interface design and wireframes)
- Git and GitHub (version control)
- GitHub Pages / Netlify (hosting, as documented)

> Tailwind CSS is listed in the project documentation, but the pages that use it are still to be confirmed against the source code.

## Live Demo

**Pending verification.** The team's live website link has not yet been confirmed as working. The QR code supplied for the project decodes to `https://origin-sl.netlify.app/`. Once it has been checked on a phone, this section should be updated with the confirmed link.

## Video Documentation

*Pending.* Add the Google Drive or YouTube walkthrough link here.

## Getting Started

### Prerequisites

- A modern web browser (Google Chrome, Firefox, Edge, or Safari)
- A code editor such as VS Code
- Optional: the VS Code **Live Server** extension

### Running locally

1. Clone the repository:

   ```bash
   git clone https://github.com/jenebanjai314-lang/Group_4_BIT1101_Semester_3_Webdesign_Final_Project.git
   cd Group_4_BIT1101_Semester_3_Webdesign_Final_Project
   ```

2. Open `index.html` in your browser, or right-click it in VS Code and choose **Open with Live Server**.

No build step or package installation is documented for this project.

### Demo data

Use the sample values from the Eligibility page and the form hints, such as a fake NIN, when testing. Never use real names, NINs or phone numbers.

## Testing and Quality Assurance

Testing is organised into five areas. **No test has been marked as passed.** Every case is currently "Pending verification" until the team carries it out and records the result.

| ID | Area | Test case | Status |
|---|---|---|---|
| T1 | Login / form | Valid NIN or phone and password submit the form | Pending verification |
| T2 | Navigation | Every link in header, sidebar, wizard and footer works | Pending verification |
| T3 | Mobile | All pages at 360–430 px, no horizontal scrolling | Pending verification |
| T4 | Images | Every image and icon displays correctly | Pending verification |
| T5 | Contact form | Empty, invalid and valid input handled correctly | Pending verification |
| F1–F8 | Forms | Login empty and short inputs; Add a Person required fields, date format, full flow, Cancel; Create Account | Pending verification |
| M1 | Real device | Login and Add a Person flow on a real phone | Pending verification |
| R1–R6 | Responsiveness | Layout at 320, 375, 414, 768, 1024 and 1440 px | Pending verification |

**Browser matrix:** pages load, navigation, forms, images, and JavaScript features, each to be checked in Chrome, Edge, Firefox and Safari. Mark any browser that is not available as "Not tested" with a reason.

### Known issues (from screenshot review)

These are recorded for correction and re-testing:

| Issue | Where | Corrective action |
|---|---|---|
| "BirthCert SL" appears instead of "Origin SL" | Dashboard sidebar; Home; About banner | Rename to Origin SL on all pages |
| Illustrative statistics (850+, 50+, 15+) are not supported by project data | Home | Remove, or label clearly as sample content |
| About page calls Origin SL "government-supported" | About | Reword to describe a student prototype |
| "Drop photo" placeholder boxes remain | Home, About, Services, FAQ | Insert real or licensed images with alt text |
| Full name placeholder truncated | Add a Person, Step 1 (desktop) | Shorten the placeholder or allow it to wrap |
| Navigation differs between pages; labels vary | Header | Use one consistent link set and labels |
| Sample greeting differs (desktop "Group 4 BIT1101" vs mobile "Mariama") | Dashboard | Use one sample user |
| Contact details are prototype values | Contact page; footer | Replace with verified details or mark as sample |

## Project Status

This is an academic prototype. The following are **pending verification** and should not be presented as complete until the team confirms them:

- Repository details, commit history and contributor evidence
- Live links and QR codes (the GitHub repository QR code has not yet been supplied)
- Browser, mobile and responsiveness test results
- JavaScript features and form validation, confirmed against the source code
- Figma wireframes (desktop) and the typography specimen and UI component sheet
- Screenshots of the Create Account, People, Profile and Eligibility (desktop) pages, and Steps 2 and 3 of the form


## SCREENSHOTS
<img width="1920" height="2632" alt="Contact-Page Origin SL" src="https://github.com/user-attachments/assets/352ab361-da42-4701-b76c-7307f94448d5" />
<img width="1920" height="4165" alt="Home-P<img width="1920" height="3858" alt="FAQ-Page " src="https://github.com/user-attachments/assets/24955236-8352-4eee-b573-b8dd54a3840c" />
age Origin SL" src="https://github.com/user-attachments/assets/b40e8a7b-80fc-453f-9e63-5864fce75b54" />


## Limitations

- The project is a front-end prototype using sample data.
- Research is the team's analysis. No interviews, questionnaires or surveys with real users are documented.
- SMS and email notifications are a concept. Their technical integration is not evidenced.
- No connection to a civil registration database and no officer verification interface are documented.
- Server-side authentication, encryption and data protection controls suitable for children's records would be needed for any real use.
- An online route must complement, not replace, accessible in-person options for families without devices or reliable connectivity.

## Future Improvements

- Usability testing with real parents and guardians, then design refinement.
- A secure back end with server-side authentication and an encrypted database.
- Real SMS and email delivery through a messaging provider.
- An officer dashboard for verification and collection point management.
- Local language support and low-bandwidth use, including offline-tolerant forms.
- An accessibility audit against WCAG 2.1, plus automated testing.
- Integration with national civil registration and identity systems, subject to agreement with the responsible authorities.

## Team

| Name | Student ID |
|---|---|
| Salamatu Angella Yankuba | 905006435 |
| Imran M Kandeh | 905006048 |
| Jeneba Gbril Njai | 905006110 |
| Bishop Patrick M Lahai | 905005752 |
| Ibrahim Kai Bangura | 905005999 |

## Documentation

The full project portfolio (A3 landscape, condensed edition) accompanies this repository as `ORIGIN_SL_GROUP_4_A3_PORTFOLIO_CONDENSED.pdf`. It contains the full project write-up: introduction, research, information architecture, wireframes, UI design, the final website, technical development, testing, the presentation plan, and references.

## References

- Chacon, S. and Straub, B. (2014) *Pro Git*. 2nd edn. New York: Apress. Available at: https://git-scm.com/book
- Garrett, J.J. (2011) *The Elements of User Experience: User-Centered Design for the Web and Beyond*. 2nd edn. Berkeley, CA: New Riders.
- GitHub (n.d.) *GitHub Pages documentation*. Available at: https://docs.github.com/en/pages
- ISO (2019) *ISO 9241-210:2019 Ergonomics of human-system interaction: Part 210: Human-centred design for interactive systems*. Geneva: International Organization for Standardization.
- Limkokwing University of Creative Technology, Sierra Leone (2026) *DCOMP 204 Web Design: Assignment/Project Briefing: Complete Web Design Project*. Unpublished assessment brief.
- Marcotte, E. (2010) 'Responsive Web Design', *A List Apart*, 25 May. Available at: https://alistapart.com/article/responsive-web-design/
- Mozilla (n.d.) *HTML: HyperText Markup Language*. MDN Web Docs. Available at: https://developer.mozilla.org/en-US/docs/Web/HTML
- Netlify (n.d.) *Netlify Docs*. Available at: https://docs.netlify.com/
- Nielsen, J. (1994) '10 Usability Heuristics for User Interface Design', *Nielsen Norman Group*. Available at: https://www.nngroup.com/articles/ten-usability-heuristics/
- Tailwind Labs (n.d.) *Tailwind CSS documentation*. Available at: https://tailwindcss.com/docs
- UNICEF (2013) *Every Child's Birth Right: Inequities and trends in birth registration*. New York: United Nations Children's Fund. Available at: https://data.unicef.org/resources/every-childs-birth-right-inequities-and-trends-in-birth-registration/
- United Nations General Assembly (1989) *Convention on the Rights of the Child*. Adopted 20 November 1989. Available at: https://www.ohchr.org/en/instruments-mechanisms/instruments/convention-rights-child
- W3C (2018) *Web Content Accessibility Guidelines (WCAG) 2.1*. W3C Recommendation, 5 June 2018. Available at: https://www.w3.org/TR/WCAG21/

## Acknowledgments

- Limkokwing University of Creative Technology, Sierra Leone, Department of Information and Communication Technology
- Examiner: Amadu Kamara

## Contributing

This is an academic group project. Issues and suggestions from the team and the examiner are welcome through the repository's issues page.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.
