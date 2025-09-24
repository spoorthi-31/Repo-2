Dynamic To-Do List:

## 🔧 1. Tools Used

These are the technologies/software you use to build and run the project:

* **HTML5** → for structuring the page (headings, input fields, buttons, list items).
* **CSS3** → for styling (colors, layout, fonts, completed task styling).
* **JavaScript (Vanilla JS)** → for interactivity (adding tasks, marking complete, removing tasks).
* **Browser (e.g., Chrome, Firefox, Edge)** → to run and test the app.
* *(Optional)* **Code editor (VS Code, Sublime, Notepad++)** → to write and manage the code.

---

## 💻 2. Code Explanation

Your code has **three main layers**:

1. **HTML (Structure)**

   * `input` → to type tasks
   * `button (Add)` → to add a new task
   * `ul (taskList)` → where tasks are displayed

2. **CSS (Style)**

   * `.completed` → strike-through and gray for finished tasks
   * `.completeBtn` → blue button to mark complete
   * `.removeBtn` → red button to delete tasks
   * Layout styles → neat card design with spacing and shadows

3. **JavaScript (Logic)**

   * **Add task** → Reads input, creates a `<li>`, and appends it to the list
   * **Complete task button** → Toggles `completed` class to visually mark/unmark
   * **Remove button** → Deletes the task
   * **Enter key support** → Adds task by pressing Enter

---

📊 3. Dataset

* This project **does not use an external dataset** like CSV or API.
* Instead, the **user input itself is the dataset**.

  * Example: if you type *“Buy Milk”* and *“Finish Homework”*, these become two records in your dataset (inside the task list).
* Every new task typed and added is a new data point.
* If you wanted to extend the project:

  * You could store tasks in LocalStorage** (so they remain after page reload).
  * Or even connect to a **database (like Firebase, MongoDB, MySQL)** for larger projects.

---

✅ So in short:

* Tools → Browser, HTML, CSS, JS
* Code → 3 layers (structure, style, logic)
* Dataset → User-entered tasks (dynamic, no external file)

---

Would you like me to also **write this in a formal "Project Report" style (Objective, Tools, Methodology, Result, Conclusion)** so you can directly use it in an assignment?
