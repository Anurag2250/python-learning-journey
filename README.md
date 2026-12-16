# Python Learning Journey

A beginner-to-intermediate Python practice repository documenting my learning progress.

## Topics covered

- Python fundamentals, conditionals and loops
- Number-based problems and pattern printing
- Strings, lists and dictionaries
- Functions, arguments, scope and return values
- Lambda functions, `map()`, `filter()` and `reduce()`
- Object-oriented programming (classes, objects and constructors)
- Magic/dunder methods
- Encapsulation, getters and setters
- Static/class-level concepts and collections of objects
- Class relationships, inheritance and polymorphism
- Small practice exercises such as calculator, ATM and bank-system examples

## Repository structure

```text
python-learning-journey/
├── notebooks/
│   └── python_learning_journey.ipynb
├── .gitignore
└── README.md
```

## Run the notebook

1. Install Python 3.
2. Install Jupyter:

   ```bash
   python -m pip install jupyter
   ```

3. Clone this repository and open its folder:

   ```bash
   git clone <your-repository-url>
   cd python-learning-journey
   python -m jupyter notebook
   ```

4. Open `notebooks/python_learning_journey.ipynb`.

You can also open the notebook in VS Code with the Python and Jupyter extensions installed.

## Notes before using this as a portfolio project

This repository is a **learning log**, not a finished software project. The notebook has been reorganized and its saved cell outputs cleared, but the original exercise code has been preserved rather than silently rewritten.

Some cells need another review/run. Examples identified during preparation include:

- A positive/negative/zero check that prints the wrong message for zero.
- A function-argument example that calls a function with an argument its definition does not accept.
- A lambda example that refers to a variable name not defined in the lambda.
- A `reduce` example that uses the wrong module alias.
- An inheritance example where the child constructor does not call the parent constructor.
- A method-overloading demonstration that intentionally shows why redefining a method name does not create traditional overloads in Python.

Fix these, add short Markdown explanations, and include a few standalone `.py` projects before presenting the repository as internship-ready.

## Learning approach

I am using this repository to track consistent practice. Future sections can include NumPy, Pandas, data analysis, machine learning, deep learning and AI projects as those topics are learned.

---

*Learning in public — improving one exercise at a time.*
