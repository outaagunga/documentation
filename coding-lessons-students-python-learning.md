
# **How to Prepare and Share Interactive Coding Lessons Using JupyterLite**

When preparing to teach coding, you can use **JupyterLite** directly in your web browser. It allows you to create interactive coding lessons where students can follow instructions, write code, and see the results as you teach.

### **1. Open JupyterLite**

Open your browser and navigate to JupyterLite. No installation is required.

### **2. Design Your Lesson Using Alternating Cells**

Structure your lesson by alternating between **Markdown cells** and **Code cells**.

- **Markdown Cell (Instructions):** Change the cell type dropdown from `Code` to `Markdown`. Use it to provide a clear heading (e.g., `## Task 1: Variables`), a brief explanation of the concept, instructions on what students should do, and the expected output.
- **Code Cell (Student Workspace):** Leave the cell type as `Code`. Add `# TODO` comments to indicate where students should write their code. Include `print()` statements or `assert` checks to help students verify whether their solutions are correct.

### **3. Example: How to Structure a Lesson**

You can use the following example as a template.

**Markdown Cell (Instructions)**

```markdown
## Task 1: Calculate Total Price

Create a variable `price` and assign it a value of `50`.
Create another variable `tax` and assign it a value of `0.16`.

Calculate the total price, including tax, and print the result.

**Expected Output:** `58.0`
```

**Code Cell (Student Workspace)**

```python
# TODO: Define price and tax below
price = 
tax = 

# TODO: Calculate the total
total = 

print(total)
```

This approach allows students to read the instructions, complete the coding exercise in the next cell, and immediately see their results.

### **4. Understand How Saving Works**

JupyterLite does not require students to create accounts or log in. However, it does not automatically save their work to an online account or cloud storage. Therefore, students should download their notebooks regularly to avoid losing their progress.

### **5. Save and Download Your Notebook**

Once you have prepared your lesson:

1. Click **File > Rename Notebook**.
2. Give your notebook a suitable name, for example, `lesson_student.ipynb`.
3. Click **File > Download** to save the notebook to your computer.

### **6. Share the Lesson with Your Students**

Share the downloaded `.ipynb` file with your students.

They can open the file in JupyterLite and interact with the code cells as you guide them through the lesson, starting with Task 1 and progressing to the subsequent tasks.

This makes the learning process interactive because students can write code, execute it, observe the output, and correct their mistakes in real time.

### **7. Update Your Master Copy**

Whenever you want to improve or add content to your lesson:

1. Open JupyterLite.
2. Upload your original notebook (master copy).
3. Make the necessary changes, add new exercises, or correct existing instructions.
4. Download the updated notebook.
5. Share the latest version with your students.

**Important:** Keep a separate master copy of your notebook on your computer. This ensures you always have an original version to update and prevents you from losing your prepared lessons.

**Teaching tip:** Organise your notebook into small, progressive tasks. Introduce one concept at a time, demonstrate it, allow students to attempt the exercise, and then move to the next task. This makes coding easier to understand, especially for beginners.
