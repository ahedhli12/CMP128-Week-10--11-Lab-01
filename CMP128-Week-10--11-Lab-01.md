# CMP 128 – Computer Science I (Java)

## Weeks 10–11, Lab 1: Date and Employee Classes

**Blackboard item:** Lab Assignment 7, Week 10 & 11 Activities.

Read **Assignment 9.docx** in Blackboard Ultra before starting. It contains the full prompts, rules, and any sample input or output. If this guide and the handout differ, follow the Blackboard handout.

### Learning Objective

Define Java classes, use constructors and accessors, and demonstrate them from a separate program.

### Java Starter Files

Keep the supplied Java source files in the repository root. The filenames below match the starter files; follow any class and file names explicitly required by the Blackboard assignment.

#### Problem 1: `Date.java` and `DateDemo.java`

Define a class named `Date` with integer month, day, and year fields. Reject days outside **1–31** and months outside **1–12**. Provide methods that display the date in each format shown in the handout: numeric month/day/year, month name followed by day and year, and day followed by month name and year. Demonstrate the class in a runnable program.

#### Problem 2: `Employee.java` and `EmployeeDemo.java`

Define an `Employee` class with `String name`, `int idNumber`, `String department`, and `String position`. Provide three constructors: one that initializes all four fields; one that initializes name and ID and sets department and position to empty strings; and a no-argument constructor that sets all strings to empty and ID to **0**. Add getters and setters for the fields. In a separate runnable program, construct three employees from the sample records in the Blackboard handout and display each employee’s information.

### Review Your Work

Check a valid date in all three formats, out-of-range day and month inputs, and the initial state of employees created with each constructor.

Complete [AI-Use-Report.md](AI-Use-Report.md) and follow the [AI Use Policy](AI-Use-Policy.md). Use Copilot for hints and debugging guidance, not to write the solution.

### Getting Started

1. Open this starter repository and select **Use this template → Create a new repository**.
2. Choose your personal GitHub account, name the repository `LastName-FirstName-CMP128-Week10-11-Lab01`, and set it to **Public**.
3. Clone your **own** repository, not the instructor’s starter repository. Open the folder in Visual Studio Code or the Java IDE specified in class.
4. Complete the assignment and test all Java programs.

### GitHub Submission

Verify that `origin` points to your own repository. Commit and push your completed `.java` files. Run these commands one at a time from your repository:

```bash
git status
git add .
git commit -m "Complete Weeks 10–11, Lab 1"
git push origin main
```

Open your repository on GitHub and confirm that your latest Java files appear. Keep the Word document, screenshots, and personal information in Blackboard, not in the public repository.

### Blackboard Ultra Submission

Submit one Word document named `LastName_FirstName_CMP128_Week10-11_Lab01.docx` containing:

- Student’s name
- Course and section number
- Week and lab number (Blackboard Lab Assignment 7)
- Special instructions or comments about running the programs
- Problems encountered, including what runs and where a program still has problems
- Complete Java source code
- Input screenshots, if applicable
- Output screenshots
- Completed GitHub Copilot Use Report
- Link to your public GitHub repository

Submit the Word document through Blackboard Ultra by the deadline. **A GitHub upload alone does not count as submitting the lab.**
