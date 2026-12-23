<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img src="./assets/header-light.svg" alt="Sanyam Gandhi, Full Stack Developer" width="100%">
</picture>

I build web apps from the screen to the database. During my internship at Bettercode Technologies I worked on a live admissions CRM and a public website, covering new features, access control, page speed and testing.

**[LinkedIn](https://www.linkedin.com/in/sanyam-gandhi-b01179325)** &nbsp;·&nbsp; **[Email](mailto:sanyamgandhi0131@gmail.com)** &nbsp;·&nbsp; Open to full stack and frontend roles

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/results-dark.svg">
  <img src="./assets/results-light.svg" alt="90+ PageSpeed score, 70+ automated tests, 9 staff roles, 7 chart types" width="100%">
</picture>

## Work I can walk you through

| Project | What I built |
| :-- | :-- |
| **Role-based access** | Permissions for 9 staff roles, checked in the interface, the API and the database rules<br><sub>TypeScript, Express, Firestore</sub> |
| **Lead calling scheduler** | Calls leads in set hours, puts follow-ups first and stops after 3 unanswered tries<br><sub>Node.js, Express, Bolna</sub> |
| **Google Sheets import** | A timed sync that can run again without creating the same lead twice<br><sub>Node.js, Firestore</sub> |
| **Website CMS** | An admin panel for 6 types of website content, with default content if the API is empty<br><sub>React, Express, Firestore</sub> |
| **Analytics dashboard** | 7 chart types, including funnel, timeline and cohort views<br><sub>React, Recharts</sub> |

The CRM code is private because it belongs to a client. I'm happy to explain the design and decisions in an interview.

<details>
<summary><b>How the Google Sheets import avoids duplicates</b></summary>
<br>

```mermaid
flowchart LR
    A[Sheet row] --> B{Valid phone?}
    B -- No --> X[Reject]
    B -- Yes --> C{Sheet ID seen before?}
    C -- Yes --> S[Skip]
    C -- No --> D{Phone already in CRM?}
    D -- Yes --> S
    D -- No --> E[Create lead]
```

</details>

## Tools I use

| | |
| :-- | :-- |
| **Languages** | JavaScript, TypeScript, Java, Python, SQL, C, C++ |
| **Frontend** | React, Next.js, Tailwind CSS, Recharts, Vite |
| **Backend** | Node.js, Express, REST APIs, webhooks |
| **Data and cloud** | Firestore, Firebase, MySQL, AWS |
| **Workflow** | Git, GitHub Actions, Bash, n8n |

## Also built

- **Smart Parking System:** an Arduino prototype that uses sensors to find free parking spaces
- **YouTube UI Clone:** a responsive video website layout in HTML, CSS and JavaScript

B.Tech in Electronics and Communication Engineering, Walchand Institute of Technology, Solapur (2022–2026)
