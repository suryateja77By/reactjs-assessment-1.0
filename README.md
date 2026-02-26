# React Level 1 Assessment – Product Listing Page

This document explains what you need to do in the assessment and what the evaluator will look for. Read everything once before you start coding.

---

## 1. Assessment Details

- **Duration:** 55 minutes (after setup)
- **Format:** Live coding with screen share and camera ON
- **Theme:** Product Listing Page
- **Tech:** React (functional components, hooks)

### Rules

- Camera **ON** and **full screen sharing** for the entire assessment.
- **No AI tools** (ChatGPT, Copilot, etc.).
- You may use **official React documentation**.
- Do **not** change or delete provided starter files unless the task explicitly says so.
- Ask for help only for **setup issues**, not for logic or implementation.

---

## 2. Setup Instructions

1. Extract the project folder on your machine.
2. Open a terminal in the project folder.
3. Run: `npm install`
4. Run: `npm start`
5. Open the app at `http://localhost:3000` (usually opens automatically).
6. Inform the evaluator when the app is running. The **55‑minute timer starts after setup**.

### Project Structure

```text
src/
  ├── data.js          # Mock product data (DO NOT MODIFY)
  ├── App.js           # Main component (start here)
  ├── App.css          # Styles
  ├── index.js         # Entry point
  └── components/      # Create your components here
```

> **Important:** Work mainly in `App.js` and the `components/` folder. Use `data.js` only to read product data, don't edit it.

---

## 3. Product Data (What You Receive)

You are given a list of products in `data.js`. Each product includes fields such as:

- `id`
- `name`
- `price`
- `category`
- `inStock`
- `rating`
- (and possibly a few other simple fields)

Use this data to build your UI. You are **not** expected to add, remove, or change the structure of this data.

---

## 4. Tasks Overview

You will build a small product listing experience step by step. The tasks are incremental and build on each other.

At a high level you will:

1. Render a **list of products** from the mock data.
2. Split the UI into **reusable components** and pass data via props.
3. Add **basic interactivity** using state and events (e.g., filter, sort, or select).
4. Show **derived information** (like counts or badges) based on the current state.

The exact details for each task are below.

---

## 5. Tasks and Expectations

### Task 1 – Render the Product List

**Goal:** Display all products on the page in a clear list or grid.

You should:

- Import the product list from `data.js`.
- Render **every product** using JSX.
- For each product, show at least:
  - `name`
  - `price`
  - `category`
  - Whether it is **in stock** or **out of stock** (clear visual text or badge).

**What the evaluator checks:**

- You are using **`map`** to render the list.
- Each rendered item has a **stable `key` prop**.
- You use JSX properly (no plain HTML file workarounds).

---

### Task 2 – Component Structure and Props

**Goal:** Refactor the UI into smaller, reusable components.

You should:

- Create at least one dedicated product component in `components/` (for example `ProductCard`).
- Move the markup for a single product out of `App.js` into this component.
- Pass product data into the component using **props**.
- Keep the main list rendering logic (looping over all products) in `App.js` or a parent component, not inside the product component.

**What the evaluator checks:**

- Components are **separate files** in `components/`.
- Data flows **top‑down via props** (no global variables).
- Props are named clearly and used correctly.

---

### Task 3 – Basic Interactivity with State

**Goal:** Add at least one meaningful interactive feature using React state and events.

Examples of acceptable interactions (you will have a specific one described in the brief you saw in the browser):

- A **filter** (e.g., show only "in stock" products, or filter by category).
- A **sorting** control (e.g., sort by price or rating).
- A **selection** mechanism (e.g., highlight a "selected" product).

You should:

- Use `useState` to store the current UI choice (filter, sort, or selected item).
- Attach event handlers to buttons, dropdowns, or other inputs to update state.
- Use the state to change what is shown (for example, which products appear, in what order, or how they look).

**What the evaluator checks:**

- Correct use of `useState` (no direct mutation).
- Event handlers update state and the UI reacts accordingly.
- No page refreshes or manual DOM manipulation.

---

### Task 4 – Derived UI and Conditional Rendering

**Goal:** Show extra information and handle edge cases in the UI.

You should:

- Show at least one **summary or indicator** based on the current list, such as:
  - Number of products currently visible.
  - Number of products in stock.
  - A simple label or badge based on product properties.
- Handle the "empty" case:
  - If no products match the current filter or state, show a clear message (for example, "No products found.").

**What the evaluator checks:**

- Use of **conditional rendering** (e.g., `&&`, ternaries, or early returns in JSX).
- Summary values are calculated from the **currently displayed** products, not hard‑coded.
- Empty states are handled gracefully (no blank screen).

---

## 6. Quality and Behaviour

### Code Quality

- Keep your components **small and focused**.
- Use clear, descriptive names for components, props, and state.
- Avoid duplicate logic – reuse components where it makes sense.

### UI Behaviour

- The page should not crash on user interaction.
- The interface should react immediately to clicks/control changes.
- It's okay if the styling is simple; focus on clarity and correctness.

---

## 7. During the Assessment

- Keep an eye on the **browser console**. Fix obvious errors or warnings where possible.
- Communicate what you are doing out loud if asked (e.g., "I'm lifting this state up so the list and summary can share it.").
- If you are stuck, move to another part of the task rather than freezing.

---

## 8. Setup Issues

If you face **installation or npm errors**:

- Inform the evaluator immediately.
- Setup time does **not** count toward the 55‑minute coding time.

---

**Good luck — focus on clear components, correct data flow, and simple, working interactions.**
