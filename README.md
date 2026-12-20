# To Do List (React + Vite)

🌐 **Language:** English | [Українська](README-ua.md)

A learning pet project: a **To Do List** app built with **React** and **Vite**. The user adds tasks, marks finished ones, searches for the ones they need and deletes the ones they don't.

> **Status: work in progress.** The look and feel of the app and the markup of every element are ready. The logic (adding, deleting, searching, the counter) is not wired up yet: the list currently holds two static tasks, "Task 1" and "Task 2". See [Status and roadmap](#status-and-roadmap) for what is done and what comes next.

## Table of contents

- [Interface](#interface)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Styles](#styles)
- [Status and roadmap](#status-and-roadmap)

## Interface

<img width="300" height="200" alt="ready project 1" src="https://github.com/user-attachments/assets/3e085b49-ff87-4bf6-874b-ae06f4724741" />
<img width="300" height="200" alt="Screenshot-2" src="https://github.com/user-attachments/assets/06c2d0d9-afa6-4f07-9a4a-a6abac3b98d7" />


The app is a single card in the center of the page:

- the **To Do List** heading;
- a form for adding a new task (the "New task" field and the "Add" button);
- a task search field ("Search task");
- an info row with the "Total tasks" counter and the "Delete all" button;
- the task list. Each task has a checkbox, a label and a delete button;
- a block for the message that will appear when there are no tasks.

Design details:

- field labels "float" up when the field contains text (pure CSS, no JavaScript);
- a completed task turns gray and is crossed out;
- the search field shows a magnifier icon while it is empty;
- a CSS class `is-disappearing` is prepared for smooth task removal: the task fades out and the others slide up into its place.

## Tech stack

| Purpose | Technology |
|---|---|
| UI library | React 19 |
| Build tool and dev server | Vite 7 (`@vitejs/plugin-react`) |
| Linter | ESLint 9 (with the `react-hooks` and `react-refresh` plugins) |
| Styling | plain CSS, no preprocessors |

## Getting started

### Requirements

- Node.js 20.19+ or 22.12+ (required by Vite 7)
- npm

### Install and run

```bash
git clone https://github.com/Marina4e/react_to-do_petproj-2026.git
cd react_to-do_petproj-2026

npm install
npm run dev
```

After startup, Vite prints the dev server address, usually `http://localhost:5173`.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts the dev server with hot module replacement (HMR) |
| `npm run build` | Builds the app for production into the `dist` folder |
| `npm run preview` | Serves the production build locally for checking |
| `npm run lint` | Checks the code with ESLint |

## Project structure

```text
.
├── index.html                 # HTML entry point
├── vite.config.js             # Vite configuration
├── eslint.config.js           # ESLint configuration
├── package.json
└── src/
    ├── main.jsx               # starts React and loads the styles
    ├── App.jsx                # main component: all the app markup
    ├── components/
    │   └── Field.jsx          # field component stub (empty for now)
    ├── assets/
    │   └── icons/             # SVG icons: checkmark and magnifier
    └── styles/
        ├── index.js           # single entry point for all CSS files
        ├── normalize.css      # browser default styles reset
        ├── fonts.css          # fonts
        ├── variables.css      # CSS variables: colors, spacing, shadow, animation
        ├── utils.css          # utility classes
        ├── globals.css        # global styles
        └── components/        # styles for individual interface blocks
            ├── button.css
            ├── field.css
            ├── todo.css
            └── todo-item.css
```

## Styles

- **BEM naming.** Classes follow the block, element and modifier pattern, for example `todo-item__checkbox` and `todo__delete-all-button`. The styles of each block live in a separate file in `src/styles/components`.
- **Variables in one place.** Colors, borders, border radius, input height, shadow and animation duration are defined as CSS variables in `variables.css`. To change the theme, edit that file.
- **Modern CSS.** The project uses nested selectors, `:has()`, `:placeholder-shown`, and the `translate` and `scale` properties. A modern browser is required.
- **Floating field label.** Each `input` has `placeholder=" "`. While the field is empty, the label sits inside it. As soon as text appears, `:placeholder-shown` stops matching and the label moves up.

## Status and roadmap

**Done:**

- [x] Vite + React project set up
- [x] Style system and variables prepared
- [x] Main screen built: forms, list, info row
- [x] Styles for buttons, fields, tasks, completed tasks and the removal animation

**Planned** (markup and styles for these features already exist):

- [ ] Add a new task through the form
- [ ] Mark a task as completed
- [ ] Delete a single task (with animation)
- [ ] Delete all tasks with the "Delete all" button
- [ ] Search through the task list
- [ ] "Total tasks" counter
- [ ] A message for an empty list, or when a search finds nothing
- [ ] Extract repeated interface parts into separate components (for example, `Field`)


