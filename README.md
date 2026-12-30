# Artificial Intelligence Course

**Instructor:** Srinivasa Sai Chava · Boston University

Course materials for the Artificial Intelligence & Data Science programme — slides, teaching
notebooks and practice sets, published session by session.

**Prepared so far: Day 1 – Day 71** (Modules 1–3 complete · deep learning and NLP lessons continue)

*Day numbering is this repo's own running sequence; the bracketed topic references (2.1, 2.4, …) are the ones from the course syllabus.*

---

## How the sessions run

| | |
|---|---|
| **Format** | 90 minutes concepts and live coding, then 30 minutes hands-on practice |
| **Environment** | Google Colab — nothing to install |

Each session ships with four things:

1. **Slides** (`.pptx` and `.pdf`) — what we work through together in class
2. **Teaching notebook** — every example from the slides, runnable, with extra detail
3. **Practice questions** — the 30-minute hands-on set
4. **Practice solutions** — worked answers with explanations, **posted after the session**

---

## 📘 Module 3 revision — the complete ML cheat sheet

**[`ML_Cheat_Sheet.pdf`](ML_Cheat_Sheet.pdf)** — every machine learning concept in the
syllabus on one desk. 25 pages, print it double-sided.

Covers topics **3.1 – 3.25** (everything except AdaBoost, Gradient Boosting and XGBoost,
which were dropped): what ML is · encoding · scaling · feature engineering · linear and
multiple regression · cost functions and gradient descent · Ridge & Lasso · logistic
regression · k-NN · decision trees · random forests · SVM · naive Bayes · train/test
split, cross-validation and pipelines · evaluation metrics · hyperparameter tuning ·
imbalanced data · K-Means · hierarchical clustering · DBSCAN · PCA · saving and serving a
model · the end-to-end checklist.

Each topic gives the one-line definition, the formula with **every symbol explained**, the
single line of scikit-learn that does it, and the mistake people make. It ends with four
reference pages: a **model chooser**, a **formula sheet**, a **scikit-learn page**, **twenty
classic mistakes with what each one costs**, and a glossary.

> Every measured figure in it was produced by running the code — nothing is recalled or
> estimated. Where the usual advice turned out to be wrong, the sheet says so: class
> weighting and SMOTE both *lowered* F1 below doing nothing on the imbalanced example,
> while simply moving the decision threshold more than doubled it.

---

## Sessions

### Day 1 — Variables, Data Types & Operators

Variables and how Python binds names to objects · naming rules and PEP 8 conventions ·
`int`, `float`, `str`, `bool` and `None` · the floating-point trap · f-strings ·
truthiness · type checking and casting · the `input()` trap · arithmetic, comparison,
logical, assignment, membership and identity operators · operator precedence

📁 [`Day-01-Variables-DataTypes-Operators`](Day-01-Variables-DataTypes-Operators)

| File | |
|---|---|
| [Slides (PDF)](Day-01-Variables-DataTypes-Operators/Day1_Variables_DataTypes_Operators.pdf) · [PowerPoint](Day-01-Variables-DataTypes-Operators/Day1_Variables_DataTypes_Operators.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-01-Variables-DataTypes-Operators/Day1_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-01-Variables-DataTypes-Operators/Day1_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-01-Variables-DataTypes-Operators/Day1_Practice_Solutions.ipynb) |

---

### Day 2 — Loops & Conditionals

Indentation and blocks · `if` / `elif` / `else` and why the order matters · conditional
expressions · `for` loops and iterables · `range()` and the off-by-one trap · `enumerate`
and `zip` · looping over dictionaries · the accumulator pattern · nested loops ·
`while` loops and infinite loops · choosing `for` vs `while` · input validation ·
`break`, `continue`, `pass` and `for` / `else`

📁 [`Day-02-Loops-and-Conditionals`](Day-02-Loops-and-Conditionals)

| File | |
|---|---|
| [Slides (PDF)](Day-02-Loops-and-Conditionals/Day2_Loops_and_Conditionals.pdf) · [PowerPoint](Day-02-Loops-and-Conditionals/Day2_Loops_and_Conditionals.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-02-Loops-and-Conditionals/Day2_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-02-Loops-and-Conditionals/Day2_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-02-Loops-and-Conditionals/Day2_Practice_Solutions.ipynb) |

---

### Day 3 — Functions & Scope

Why functions · `def` anatomy and calling · `return` vs `print` · returning several values ·
early return · positional and keyword arguments · default arguments · the mutable default
trap · `*args` and `**kwargs` · local and global scope · the LEGB rule ·
`UnboundLocalError` · mutating vs rebinding · docstrings and type hints · `lambda`

📁 [`Day-03-Functions-and-Scope`](Day-03-Functions-and-Scope)

| File | |
|---|---|
| [Slides (PDF)](Day-03-Functions-and-Scope/Day3_Functions_and_Scope.pdf) · [PowerPoint](Day-03-Functions-and-Scope/Day3_Functions_and_Scope.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-03-Functions-and-Scope/Day3_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-03-Functions-and-Scope/Day3_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-03-Functions-and-Scope/Day3_Practice_Solutions.ipynb) |

---

### Day 4 — Lists, Tuples & Sets

Creating lists and indexing forwards and backwards · slicing with `[start:stop:step]` ·
list methods: `append`, `insert`, `extend`, `remove`, `pop`, `clear` · `sort()` vs `sorted()` ·
copying a list and why `b = a` is not a copy · tuples and immutability · the single-element
tuple · unpacking · sets, uniqueness and fast membership · set algebra: union, intersection,
difference, symmetric difference · choosing between the three, and converting between them

📁 [`Day-04-Lists-Tuples-Sets`](Day-04-Lists-Tuples-Sets)

| File | |
|---|---|
| [Slides (PDF)](Day-04-Lists-Tuples-Sets/Day4_Lists_Tuples_Sets.pdf) · [PowerPoint](Day-04-Lists-Tuples-Sets/Day4_Lists_Tuples_Sets.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-04-Lists-Tuples-Sets/Day4_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-04-Lists-Tuples-Sets/Day4_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-04-Lists-Tuples-Sets/Day4_Practice_Solutions.ipynb) |

---

### Day 5 — Dictionaries

Key-value pairs and why data that explains itself beats data indexed by position ·
creating dictionaries · `KeyError` and reading safely with `.get()` · adding, updating and
removing entries · `setdefault` · iterating with `keys()`, `values()` and `items()` ·
why `in` checks keys · insertion order · the counting pattern · the grouping pattern ·
merging dictionaries · nested dictionaries and safe deep access · what can be a key

📁 [`Day-05-Dictionaries`](Day-05-Dictionaries)

| File | |
|---|---|
| [Slides (PDF)](Day-05-Dictionaries/Day5_Dictionaries.pdf) · [PowerPoint](Day-05-Dictionaries/Day5_Dictionaries.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-05-Dictionaries/Day5_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-05-Dictionaries/Day5_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-05-Dictionaries/Day5_Practice_Solutions.ipynb) |

---

### Day 6 — Comprehensions

Turning a build-a-list loop into one line · the basic form `[expression for item in iterable]` ·
filtering with a trailing `if` · choosing with `if`/`else` at the front, and why the position
changes the meaning · dictionary comprehensions · set comprehensions · why there is no tuple
comprehension · nested loops and nested comprehensions · generator expressions and exhaustion ·
when a plain loop is the better choice

📁 [`Day-06-Comprehensions`](Day-06-Comprehensions)

| File | |
|---|---|
| [Slides (PDF)](Day-06-Comprehensions/Day6_Comprehensions.pdf) · [PowerPoint](Day-06-Comprehensions/Day6_Comprehensions.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-06-Comprehensions/Day6_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-06-Comprehensions/Day6_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-06-Comprehensions/Day6_Practice_Solutions.ipynb) |

---

### Day 7 — Classes & Objects

Why a class beats a dictionary once behaviour is involved · a class as a blueprint and an
object as one thing built from it · `__init__` and what `self` actually is · why
`obj.method()` is `Class.method(obj)` · instance attributes · methods that read state versus
methods that change it · class attributes and why one must never be a list · `__str__` and
the other dunder methods · when a dict or a plain function is the better choice

📁 [`Day-07-Classes-and-Objects`](Day-07-Classes-and-Objects)

| File | |
|---|---|
| [Slides (PDF)](Day-07-Classes-and-Objects/Day7_Classes_and_Objects.pdf) · [PowerPoint](Day-07-Classes-and-Objects/Day7_Classes_and_Objects.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-07-Classes-and-Objects/Day7_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-07-Classes-and-Objects/Day7_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-07-Classes-and-Objects/Day7_Practice_Solutions.ipynb) |

---

### Day 8 — Inheritance & Polymorphism

Reusing a class with `class Child(Parent)` · what a child inherits · `isinstance` and
`issubclass` · method overriding and how Python searches the chain · `super()` for extending
rather than replacing · why a child `__init__` must call `super().__init__()` first ·
polymorphism and writing one loop for many classes · duck typing · multiple inheritance and
the MRO · choosing composition over inheritance with the "IS A / HAS A" test

📁 [`Day-08-Inheritance-and-Polymorphism`](Day-08-Inheritance-and-Polymorphism)

| File | |
|---|---|
| [Slides (PDF)](Day-08-Inheritance-and-Polymorphism/Day8_Inheritance_and_Polymorphism.pdf) · [PowerPoint](Day-08-Inheritance-and-Polymorphism/Day8_Inheritance_and_Polymorphism.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-08-Inheritance-and-Polymorphism/Day8_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-08-Inheritance-and-Polymorphism/Day8_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-08-Inheritance-and-Polymorphism/Day8_Practice_Solutions.ipynb) |

---

### Day 9 — File I/O

`open()` and why you always use `with` · the `encoding` argument · four ways to read a file
and which to default to · why every line keeps its newline · file modes `r` / `w` / `a` / `x`
and the one that erases your data · writing, and why `write()` adds no newline · why
`split(",")` is not safe on a CSV · `csv.reader` and `csv.DictReader` · writing CSV ·
`FileNotFoundError` and handling a missing file

📁 [`Day-09-File-IO`](Day-09-File-IO)

| File | |
|---|---|
| [Slides (PDF)](Day-09-File-IO/Day9_File_IO.pdf) · [PowerPoint](Day-09-File-IO/Day9_File_IO.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-09-File-IO/Day9_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-09-File-IO/Day9_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-09-File-IO/Day9_Practice_Solutions.ipynb) |
| Sample data | [`sample-files/`](Day-09-File-IO/sample-files) — [names.txt](Day-09-File-IO/sample-files/names.txt) · [marks.csv](Day-09-File-IO/sample-files/marks.csv) · [cities.csv](Day-09-File-IO/sample-files/cities.csv) · [essay.txt](Day-09-File-IO/sample-files/essay.txt) · [full file list](Day-09-File-IO/sample-files/README.md) |

**About the sample files.** Both notebooks create these for you in their first cell, so they
run anywhere with nothing to download. The copies here are for reading and for anyone who
wants to work outside Colab. `marks.csv` deliberately contains a value with a comma inside
it, and `names.txt` deliberately has no newline on its last line — both are there so the
lessons about `split(",")` and `.strip()` can be seen on real data.

---

### Day 10 — Module 1 Assessment

A 45-minute, 50-question assessment covering Days 1–9, delivered as a self-grading Google
Form. Not published here.

---

### Day 11 — Exceptions & Modules

Reading a traceback from the bottom up · the exception hierarchy and why catching a parent
catches its children · `try` / `except` / `else` / `finally` · catching the specific
exception and ordering blocks correctly · why a bare `except:` and a silent `pass` are
dangerous · `raise` and custom exception classes · re-raising · the four import forms and
why `import *` is never right · the standard library · writing your own modules and packages

📁 [`Day-11-Exceptions-and-Modules`](Day-11-Exceptions-and-Modules)

| File | |
|---|---|
| [Slides (PDF)](Day-11-Exceptions-and-Modules/Day11_Exceptions_and_Modules.pdf) · [PowerPoint](Day-11-Exceptions-and-Modules/Day11_Exceptions_and_Modules.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-11-Exceptions-and-Modules/Day11_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-11-Exceptions-and-Modules/Day11_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-11-Exceptions-and-Modules/Day11_Practice_Solutions.ipynb) |

---

### Day 12 — NumPy: Arrays & Indexing

Why an array beats a list, and what it gives up · the ndarray: one dtype, one block of
memory · creating arrays with `array`, `arange`, `linspace`, `zeros`, `ones`, `random` ·
`shape`, `ndim`, `size`, `dtype` · 1-D and 2-D indexing, and `m[:, 0]` versus `m[0]` ·
**why a NumPy slice is a view, not a copy** · boolean masking with `&` `|` `~` ·
reshaping, the `-1` trick, `flatten` vs `ravel`, transpose

📁 [`Day-12-NumPy-Arrays`](Day-12-NumPy-Arrays)

| File | |
|---|---|
| [Slides (PDF)](Day-12-NumPy-Arrays/Day12_NumPy_Arrays.pdf) · [PowerPoint](Day-12-NumPy-Arrays/Day12_NumPy_Arrays.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-12-NumPy-Arrays/Day12_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-12-NumPy-Arrays/Day12_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-12-NumPy-Arrays/Day12_Practice_Solutions.ipynb) |

---

### Day 13 — Broadcasting & Vectorised Operations

Element-wise arithmetic and why the loop disappears · `a * b` versus `a @ b` · universal
functions · **broadcasting: align the shapes from the right, dimensions fit when equal or
when one is 1** · why nothing is copied · reading a broadcast error, and `reshape(-1, 1)` to
make a column · aggregation and the axis rule · `argmax` returns a position · `std` and
`ddof` · vectorised logic with `np.where`, `np.clip`, `any` and `all`

📁 [`Day-13-Broadcasting`](Day-13-Broadcasting)

| File | |
|---|---|
| [Slides (PDF)](Day-13-Broadcasting/Day13_Broadcasting.pdf) · [PowerPoint](Day-13-Broadcasting/Day13_Broadcasting.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-13-Broadcasting/Day13_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-13-Broadcasting/Day13_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-13-Broadcasting/Day13_Practice_Solutions.ipynb) |

---

### Day 14 — NumPy Statistical Functions

Mean versus median, and why one outlier decides which to trust · weighted averages · why
there is no `np.mode`, and building one from `np.unique` · variance, standard deviation and
NumPy's own `ddof` inconsistency · percentiles, quartiles and the IQR · the 1.5 × IQR
outlier rule · **missing data: what `nan` is, why `nan != nan`, and how one value poisons a
whole summary** · the nan-aware functions, and why `np.nansum` of an all-missing column
returns `0.0` · correlation, and the two things `r` does not tell you

📁 [`Day-14-NumPy-Statistics`](Day-14-NumPy-Statistics)

| File | |
|---|---|
| [Slides (PDF)](Day-14-NumPy-Statistics/Day14_NumPy_Statistics.pdf) · [PowerPoint](Day-14-NumPy-Statistics/Day14_NumPy_Statistics.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-14-NumPy-Statistics/Day14_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-14-NumPy-Statistics/Day14_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-14-NumPy-Statistics/Day14_Practice_Solutions.ipynb) |

---

### Day 15 — pandas: Series & DataFrames

A DataFrame as NumPy columns with names attached · the Series as a labelled array that
behaves like both a dict and an array · **pandas skips `nan` by default where NumPy does
not, and uses `ddof=1` where NumPy uses `ddof=0`** · building DataFrames from dicts, lists
of dicts and `read_csv` · per-column dtypes · `df["col"]` versus `df[["a", "b"]]` · why
`df.count` is not your column · derived columns with no loops · the five inspection
commands · `to_csv(index=False)`

📁 [`Day-15-pandas-Series-DataFrames`](Day-15-pandas-Series-DataFrames)

| File | |
|---|---|
| [Slides (PDF)](Day-15-pandas-Series-DataFrames/Day15_pandas_Series_DataFrames.pdf) · [PowerPoint](Day-15-pandas-Series-DataFrames/Day15_pandas_Series_DataFrames.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-15-pandas-Series-DataFrames/Day15_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-15-pandas-Series-DataFrames/Day15_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-15-pandas-Series-DataFrames/Day15_Practice_Solutions.ipynb) |

---

### Day 16 — Filtering, Selection & Indexing

**`loc` speaks labels, `iloc` speaks positions** — and they agree on a fresh DataFrame,
which is the trap · `loc` slicing includes the stop, `iloc` excludes it · boolean masks on a
DataFrame with `&` `|` `~` · **why `df[mask]["col"] = v` silently does nothing** · `isin`,
`between` (inclusive at both ends), `query`, `sort_values`, `nlargest` · `set_index` ·
**why filtering makes `loc[2]` fail on a row you can see**, and `reset_index(drop=True)`

📁 [`Day-16-Filtering-and-Indexing`](Day-16-Filtering-and-Indexing)

| File | |
|---|---|
| [Slides (PDF)](Day-16-Filtering-and-Indexing/Day16_Filtering_and_Indexing.pdf) · [PowerPoint](Day-16-Filtering-and-Indexing/Day16_Filtering_and_Indexing.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-16-Filtering-and-Indexing/Day16_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-16-Filtering-and-Indexing/Day16_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-16-Filtering-and-Indexing/Day16_Practice_Solutions.ipynb) |

---

### Day 17 — GroupBy & Aggregation

Split, apply, combine — and hearing the word **"per"** in a question · the group key becomes
the index, and results are sorted by key rather than by value · `size()` counts rows while
`count()` counts non-missing values · `agg` with a list, with a dict, and **named
aggregation** · grouping by two columns, `unstack` and `pivot_table` · **`agg` shrinks the
table, `transform` keeps its shape** · ⚠️ rows with a missing group key are dropped
silently — `dropna=False` and an `assert` on the counts

📁 [`Day-17-GroupBy-Aggregation`](Day-17-GroupBy-Aggregation)

| File | |
|---|---|
| [Slides (PDF)](Day-17-GroupBy-Aggregation/Day17_GroupBy_Aggregation.pdf) · [PowerPoint](Day-17-GroupBy-Aggregation/Day17_GroupBy_Aggregation.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-17-GroupBy-Aggregation/Day17_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-17-GroupBy-Aggregation/Day17_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-17-GroupBy-Aggregation/Day17_Practice_Solutions.ipynb) |

---

### Day 18 — Merge, Join & Concat

The real question in every merge: what happens to rows that **don't** match · the four joins
— `inner` (the silent default), `left`, `right`, `outer` — and how the same two tables give
3, 5, 4 and 6 rows · `indicator=True` to diagnose before you choose · why an unmatched row
turns an int column into float · keys with different names, and `suffixes` · **duplicate
keys multiply rows — three merged with three can give five, and inflate every total** ·
`validate=` and `assert len(after) == len(before)` · `concat` for stacking, `ignore_index`,
and why `axis=1` aligns on the index rather than a key

📁 [`Day-18-Merge-Join-Concat`](Day-18-Merge-Join-Concat)

| File | |
|---|---|
| [Slides (PDF)](Day-18-Merge-Join-Concat/Day18_Merge_Join_Concat.pdf) · [PowerPoint](Day-18-Merge-Join-Concat/Day18_Merge_Join_Concat.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-18-Merge-Join-Concat/Day18_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-18-Merge-Join-Concat/Day18_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-18-Merge-Join-Concat/Day18_Practice_Solutions.ipynb) |

---

### Day 19 — Missing Values & Duplicates

**There is no neutral choice** — dropping loses information, filling invents it · finding
gaps with `isna().sum()` and `.mean()` · **the gaps `isna()` cannot see**: `-999`, `"N/A"`,
`"unknown"`, and fixing them with `na_values=` at read time · asking *why* values are missing
before deciding · `dropna` with `subset`, `thresh` and `how` · `fillna`, `ffill` and
`interpolate` — and **measuring the cost: mean-filling holds the mean but shrinks the
spread** · `drop_duplicates` with `subset=` and `keep=` · near-duplicates, and **why
normalising text must come before deduplicating**

📁 [`Day-19-Missing-Values-Duplicates`](Day-19-Missing-Values-Duplicates)

| File | |
|---|---|
| [Slides (PDF)](Day-19-Missing-Values-Duplicates/Day19_Missing_Values_Duplicates.pdf) · [PowerPoint](Day-19-Missing-Values-Duplicates/Day19_Missing_Values_Duplicates.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-19-Missing-Values-Duplicates/Day19_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-19-Missing-Values-Duplicates/Day19_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-19-Missing-Values-Duplicates/Day19_Practice_Solutions.ipynb) |

---

### Day 20 — Outliers, Matplotlib & Seaborn

*Three topics in one session: you find an outlier with arithmetic, but you can only decide
about it by looking.*

**Outliers** — typo, sentinel, or the finding itself · the 1.5 × IQR rule · **why a z-score
can miss the very outlier distorting its own mean** · keep, remove, cap with `clip()`, or
transform — and what each costs
**Matplotlib** — Anscombe's quartet: identical statistics, four different shapes · always
`fig, ax = plt.subplots()` · line · bar · scatter · hist · labels, `tight_layout`, `savefig`
**Seaborn** — `data=` and column names · `hue=` · histplot, boxplot, scatterplot, heatmap,
countplot · **`barplot` shows the mean, not the sum** · a boxplot *is* the IQR rule, drawn

📁 [`Day-20-Outliers-Matplotlib-Seaborn`](Day-20-Outliers-Matplotlib-Seaborn)

| File | |
|---|---|
| [Slides (PDF)](Day-20-Outliers-Matplotlib-Seaborn/Day20_Outliers_Matplotlib_Seaborn.pdf) · [PowerPoint](Day-20-Outliers-Matplotlib-Seaborn/Day20_Outliers_Matplotlib_Seaborn.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-20-Outliers-Matplotlib-Seaborn/Day20_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-20-Outliers-Matplotlib-Seaborn/Day20_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-20-Outliers-Matplotlib-Seaborn/Day20_Practice_Solutions.ipynb) |

---

### Day 21 — EDA Mini Project

A full exploratory data analysis, end to end — everything from Days 15 to 20 in one piece of
work. **Two projects**: one walked through on screen, one for you to do.

**The six-step workflow:** load & look → audit → clean → combine → explore → write up.

| | Project | Data | |
|---|---|---|---|
| **A** | Retail orders *(walkthrough)* | `orders.csv` 423 rows · `customers.csv` 81 rows | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-21-EDA-Mini-Project/Day21_ProjectA_Walkthrough.ipynb) |
| **B** | Flight delays *(yours)* | `flights.csv` 502 rows · `airlines.csv` 6 rows | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-21-EDA-Mini-Project/Day21_ProjectB_Questions.ipynb) |

📁 [`Day-21-EDA-Mini-Project`](Day-21-EDA-Mini-Project) · 📊 [`data/`](Day-21-EDA-Mini-Project/data)

| File | |
|---|---|
| [Slides (PDF)](Day-21-EDA-Mini-Project/Day21_EDA_Mini_Project.pdf) · [PowerPoint](Day-21-EDA-Mini-Project/Day21_EDA_Mini_Project.pptx) | |
| Project A — walkthrough (worked) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-21-EDA-Mini-Project/Day21_ProjectA_Walkthrough.ipynb) |
| Project B — your project | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-21-EDA-Mini-Project/Day21_ProjectB_Questions.ipynb) |
| Project B — solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-21-EDA-Mini-Project/Day21_ProjectB_Solutions.ipynb) |

**Both datasets are deliberately dirty.** Every problem in them is one covered in Days 15–20:
sentinel values `isna()` will not flag, inconsistent text, duplicate rows, a key matching
nothing, and outliers that are **not** errors.

**Submission:** one notebook with the six steps as sections, an audit cell, at least four
labelled charts, and five written findings — each with *what*, *so what* and the *caveat*.
Marking: audit 25 · cleaning 25 · analysis 20 · charts 15 · findings 15. **Half the marks are
for the data work, not the answers.**

---

### Day 22 — Module 1 Assessment

A one-hour proctored online exam covering all of Module 1: Python, pandas, cleaning,
visualisation and EDA. Randomised per student, auto-marked, score released on submit.

*Exam materials are not published in this repository.*

---

## Module 2 — Statistics & Probability

### Day 23 — Descriptive Statistics

*Topics 2.1–2.3. Where Module 1's `.mean()` and `.std()` finally get explained.*

**Centre** — mean, median, mode · why the mean uses every value while the median only cares
about order · **in the salary example, 94% of people earn below the average** · `mode()`
returns a Series, because ties exist

**Spread** — range, IQR, variance, SD · why the average deviation is always zero, so we
square · **why divide by n − 1: proved by simulation, not algebra** — dividing by `n`
undershoots the truth by exactly `(n−1)/n`, confirmed at five sample sizes · `ddof=0` for a
population, `ddof=1` for a sample, and why NumPy and pandas chose different defaults

**Shape** — skewness and kurtosis · two humps can share a mean and SD with one hump ·
a decision table for choosing the honest summary

📁 [`Day-23-Descriptive-Statistics`](Day-23-Descriptive-Statistics)

| File | |
|---|---|
| [Slides (PDF)](Day-23-Descriptive-Statistics/Day23_Descriptive_Statistics.pdf) · [PowerPoint](Day-23-Descriptive-Statistics/Day23_Descriptive_Statistics.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-23-Descriptive-Statistics/Day23_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-23-Descriptive-Statistics/Day23_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-23-Descriptive-Statistics/Day23_Practice_Solutions.ipynb) |

---

### Day 24 — The Normal Distribution

*Topic 2.4. Where the standard deviation stops describing and becomes a ruler.*

**The curve** — two numbers define it entirely: μ for where, σ for how wide · why it recurs
(sums of many small independent effects — demonstrated with twelve dice) · and the real
reason it matters: the **averages** of samples are normal even when the data is not

**68 – 95 – 99.7** — the empirical rule, and its more useful form: beyond 2σ is **1 in 22**,
beyond 3σ is **1 in 370**

**Z-scores** — `z = (value − μ) / σ` · standardising turns any normal curve into the same one
· **a lower raw mark can be the better performance, and only z shows it** · `cdf` and `ppf` ·
**where 1.96 actually comes from**

⚠️ **When it does not apply** — on real salary data the 2σ check passes at 95.0% against a
predicted 95.4% **by pure coincidence**, while every other check fails badly. One passing
check is not evidence.

📁 [`Day-24-Normal-Distribution`](Day-24-Normal-Distribution)

| File | |
|---|---|
| [Slides (PDF)](Day-24-Normal-Distribution/Day24_Normal_Distribution.pdf) · [PowerPoint](Day-24-Normal-Distribution/Day24_Normal_Distribution.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-24-Normal-Distribution/Day24_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-24-Normal-Distribution/Day24_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-24-Normal-Distribution/Day24_Practice_Solutions.ipynb) |

---

### Day 25 — Binomial & Poisson

*Topics 2.5–2.6. Days 23 and 24 measured quantities. Today we count events — and counts need
their own distributions.*

**What makes a situation binomial** — four conditions: fixed n · two outcomes · the same p
every time · independent trials. Three examples that qualify and three that fail, each
breaking a **different** condition

**The formula, built rather than memorised** — all 8 outcomes of three coin flips written
out, giving 1 · 3 · 3 · 1 → that is `C(n,k)` → one path is `p³(1−p)²` and every path with the
same count gives the same product → `C(n,k) × pᵏ × (1−p)ⁿ⁻ᵏ`, worked through by hand for
7 heads in 10 flips

**Using it** — `pmf` for *exactly*, `cdf` for *at most*, and ⚠️ **`1 − cdf(k−1)` for
*at least***. The off-by-one that gives 0.0755 instead of 0.2642 — a factor of 3.5, with no
error message. Mean `np`, sd `√(np(1−p))`

**Poisson** — for a rate with no countable n: calls per hour, typos per page. One number, λ
— and **λ must match your interval**. A call centre averaging 3 an hour is overwhelmed
**one hour in five**, which no average could ever tell you

⭐ **mean = variance = λ** — a free diagnostic. If `var/mean` is well above 1 the events are
clustering and Poisson is the wrong model

**Choosing** — *"out of"* → binomial, *"per"* → Poisson. Then: binomial **becomes** Poisson
as n grows and p shrinks, and both become Day 24's bell curve

Nine rendered figures, 33 slides, one idea per slide.

📁 [`Day-25-Binomial-Poisson`](Day-25-Binomial-Poisson)

| File | |
|---|---|
| [Slides (PDF)](Day-25-Binomial-Poisson/Day25_Binomial_Poisson.pdf) · [PowerPoint](Day-25-Binomial-Poisson/Day25_Binomial_Poisson.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-25-Binomial-Poisson/Day25_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-25-Binomial-Poisson/Day25_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-25-Binomial-Poisson/Day25_Practice_Solutions.ipynb) |

---

### Day 26 — The Uniform Distribution

*Topic 2.6 (continued). The simplest distribution there is, and the one every other one is built from.*

**Discrete uniform** — n outcomes, each 1/n. Mean (a+b)/2, variance (n²−1)/12 · and the
three-library bounds trap: `scipy` and `numpy` exclude the top value, Python's own `random`
includes it, and none of them errors when you get it wrong

⭐ **Probability becomes AREA** — the idea that separates continuous from discrete. A range has
an area and therefore a probability; a single point has zero width, so **P(X = any exact
value) = 0** — which is not the same as impossible, because no instrument ever measured
anything to infinite precision

⚠️ **A density is not a probability** — U(0, 0.1) has a height of **10**. Density is
probability *per unit of x*, like a price per kilo, and `pdf()` never returns a probability

⚠️ **The scipy trap** — `uniform` takes loc and **width**, not two endpoints. `U(a,b)` is
`uniform(a, b−a)`. Get it wrong and you get a silently wrong upper bound

**Is it really uniform?** — same range and same mean do **not** make it uniform; only the shape
does · `chisquare` for discrete, `kstest` for continuous · and a die that lands on 6 twice as
often as it should is caught by 60 rolls only **40%** of the time

**Benford's law** — leading digits of real data are nowhere near uniform; 1 appears **2.7×**
as often as "random" would give. It is how auditors spot invented numbers

**The foundation** — every random number your computer makes is U(0,1), reshaped. Inverse
transform sampling builds a normal, an exponential and a loaded die from one flat line

**One uniform is flat. Twelve added together are a bell curve** — the third unexplained
appearance of the normal in three sessions

Thirteen rendered figures, 33 slides, one idea per slide.

📁 [`Day-26-Uniform-Distribution`](Day-26-Uniform-Distribution)

| File | |
|---|---|
| [Slides (PDF)](Day-26-Uniform-Distribution/Day26_Uniform_Distribution.pdf) · [PowerPoint](Day-26-Uniform-Distribution/Day26_Uniform_Distribution.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-26-Uniform-Distribution/Day26_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-26-Uniform-Distribution/Day26_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-26-Uniform-Distribution/Day26_Practice_Solutions.ipynb) |

---

### Day 27 — The Central Limit Theorem

*Topic 2.10. Three sessions have ended with an unexplained bell curve. This is the explanation,
and the result the rest of the module rests on.*

⭐ **The one distinction** — your **data** and your **sample mean** are two different
distributions, and almost every mistake in this topic comes from confusing them. The theorem is
about the mean. ⚠️ It says nothing about your data, which stays exactly as skewed as it always
was — a million salaries are no more normal than a hundred

**The theorem** — sample means are normal, centred on μ, with sd **σ/√n**, from *any*
population with a finite σ. Demonstrated on an exponential, a bimodal, a uniform and a lumpy
three-valued population — including an honest look at the one where n = 30 is visibly not
enough

**σ vs the standard error** — σ describes people and never shrinks; SE describes the average and
shrinks as √n. **4× the data buys 2× the precision**, which is a budget, not a detail

⚠️ **"n = 30 is enough" is simply not true** — measured coverage of a "95%" interval at n = 30:
normal 94%, uniform 94%, exponential 91%, **lognormal 87%**. And lognormal is what income,
spend, file size and session length all look like. Even n = 500 only reaches 94%

**The rule that actually works** — skew of the mean = population skew / √n, *exactly*. So
**n ≈ (skew / 0.3)²** — with the honest caveat that a skew estimate from a small sample is both
noisy and biased low

⚠️ **Two ways it fails** — **infinite variance** (a Cauchy mean has the same spread at n = 1 and
n = 10,000; collecting more data buys nothing) and **dependence** (100 correlated readings were
worth 11 independent ones, making every interval 4× too narrow)

**What it buys you** — a worked confidence interval on average customer spend, where a normality
test on the data fails at p = 4e-18 and the interval is correct anyway · what "95% confident"
does and does not mean · and an honest measurement that n = 200 gives 92% coverage, not 95%

The practice notebook ends by building a bootstrap and finding it barely helps — which is the
intended lesson.

Twelve rendered figures, 30 slides, one idea per slide.

📁 [`Day-27-Central-Limit-Theorem`](Day-27-Central-Limit-Theorem)

| File | |
|---|---|
| [Slides (PDF)](Day-27-Central-Limit-Theorem/Day27_Central_Limit_Theorem.pdf) · [PowerPoint](Day-27-Central-Limit-Theorem/Day27_Central_Limit_Theorem.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-27-Central-Limit-Theorem/Day27_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-27-Central-Limit-Theorem/Day27_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-27-Central-Limit-Theorem/Day27_Practice_Solutions.ipynb) |

---

### Day 28 — Hypothesis Testing

*Topics 2.11–2.13. The maths is small — it is yesterday's standard error with a decision rule bolted
on. The misuse is enormous, and that is what the session is actually about.*

**The logic** — assume nothing is happening, then measure how surprising the data is.
`t = (what we saw − what we expected) / SE`. A full worked paired t-test, reported the way it
should be: effect, interval, effect size, exact p

**What a p-value is** — under the null it is **uniform**, which is why 5% of nothing looks like
something. ⚠️ And the four misreadings: it is *not* the chance the null is true, *not* the
chance you are right, *not* evidence of no effect, and *not* a measure of importance

⚠️ **p = 0.049 vs p = 0.051** — a difference of **0.017** in the test statistic separates a
discovery from a file drawer

⚠️ **scipy's default two-sample test is the wrong one** — `equal_var=True` fires **44%** of the
time on data with no effect when the smaller group has the larger variance. The fix is one
argument

⚠️ **Paired data** — the same example goes from **0%** detection to **98%** by using
`ttest_rel`. The largest single gain from a design choice in the whole module

**Power** — 80% needs n = 25, 63 or 393 per group depending on the effect size. ⚠️ And "not
significant" ≠ "no effect": a wide interval around zero means you learned nothing, a narrow one
means you learned something real

⚠️ **How it goes wrong** — 20 tests → **64%** chance of a false positive · peeking as data
arrives → **16%** · adding four subgroups → **20%** · and the base rate: if 5% of your
hypotheses are true, **fewer than half** your "significant" findings are

**What to report instead** — the effect size, a confidence interval, the test and n, the exact
p, and **how many tests you ran**. The last one is the only one that takes courage.

The practice notebook asks you to p-hack a null dataset on purpose, then write the honest
version of the same report.

Twelve rendered figures, 31 slides, one idea per slide.

📁 [`Day-28-Hypothesis-Testing`](Day-28-Hypothesis-Testing)

| File | |
|---|---|
| [Slides (PDF)](Day-28-Hypothesis-Testing/Day28_Hypothesis_Testing.pdf) · [PowerPoint](Day-28-Hypothesis-Testing/Day28_Hypothesis_Testing.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-28-Hypothesis-Testing/Day28_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-28-Hypothesis-Testing/Day28_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-28-Hypothesis-Testing/Day28_Practice_Solutions.ipynb) |

---

### Day 29 — Correlation

*Topic 2.17. Everybody already knows the slogan. Almost nobody can name the four reasons two
things move together, and that gap is what the session is for.*

**What r measures** — how tightly a cloud hugs a **straight** line, and nothing else.
⚠️ **r is not a slope:** four datasets with fitted slopes from **0.09 to 90** all returned
**r = 0.697**. And `r²` is the number that keeps you honest — r = 0.3 is **9%** of the
variation

⭐ **Anscombe's quartet** — four datasets with the same mean, the same sd, the same regression
line and **r = 0.816**, and four completely different pictures. The habit that follows is
non-negotiable: **plot it**

⚠️ **r only sees straight lines** — a perfect U, a wave, an X and a ring, every one of them a
near-deterministic relationship, all returning **r under 0.07**. Dose–response curves live
here. **Spearman** fixes monotonic curves and outliers; it does *not* fix a U-shape

⚠️ **One point** — a single typo turned **r = −0.14 into r = +0.64** with p = 4.7e-13, and a
genuine **r = 0.96 into −0.20**. Spearman barely moved in either case, which makes the gap
between the two coefficients the cheapest outlier detector there is

**How well do you know r?** — r = 0.50 from **n = 10** has a 95% interval of **−0.19 to
+0.86**: it contains zero *and* almost perfect. ⚠️ At the other end, n = 100,000 makes
**r = 0.006** significant, explaining **0.004%** of the variance

⚠️ **The five explanations** — chance · **confounding** (ice cream and drownings, r = 0.82,
falling to 0.05 once temperature is held still) · **reverse causation** · **selection**, where
two genuinely independent variables correlated at **−0.73** among the people who were chosen ·
and only then, cause

⚠️ **Simpson's paradox** — women admitted at a higher rate in **every** department and a lower
rate **overall** (34.3% vs 55.0%), from one table with no arithmetic error in it

⚠️ **`df.corr()` on 20 columns is 190 hypothesis tests.** On pure noise, seven came back
p < 0.05 and the strongest reached r = 0.45, p = 0.003. The Bonferroni threshold is 0.00026
and nothing survived it, correctly

The session ends with a six-question checklist, three questions of which cannot be answered
from the data at all. The practice notebook asks you to manufacture a finding out of nothing,
then diagnose which of the five explanations a real-looking correlation actually is.

Thirteen rendered figures, 31 slides, one idea per slide.

📁 [`Day-29-Correlation`](Day-29-Correlation)

| File | |
|---|---|
| [Slides (PDF)](Day-29-Correlation/Day29_Correlation.pdf) · [PowerPoint](Day-29-Correlation/Day29_Correlation.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-29-Correlation/Day29_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-29-Correlation/Day29_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-29-Correlation/Day29_Practice_Solutions.ipynb) |

---

### Day 30 — A/B Test Design & Analysis

*Topic 2.19. The last statistics session, and the only one in the whole module where you are
allowed to say "caused". Everything from Day 23 onwards gets used here at once.*

⭐ **Randomisation is the entire trick** — the same users give a **+21** effect
observationally and **+2.4** when a coin decides the arm (true effect: +2.0). A coin flip
switches off **confounding, reverse causation and selection** simultaneously, and leaves only
chance — which is what the rest of the module taught you to handle

**Three decisions before launch** — the **unit** (the user, never the pageview), **one**
primary metric, and the size

**Sizing** — `n_per_arm(p0, mde)` in one line, cross-checked against statsmodels.
Baseline 10%, catching **+1pp** → **14,751 per arm**, 7.4 days. ⚠️ Halve the effect you want
to catch and the cost **roughly quadruples**: +0.5pp needs 57,763 per arm and a month

⚠️ **The winner's curse** — with a true lift of +1.00pp, an 11%-power test reports **+3.32pp**
among the tests that "win", with a significant p-value attached. A properly powered test
overstates by only 1.12×. **Power is not just about finding effects, it is about measuring
them**

⚠️ **Peeking** — checking the dashboard 20 times before the planned end turns a 5%
false-positive rate into **25%**, on data with no effect in it

⚠️ **Sample ratio mismatch** — a 51.5/48.5 split on 40,000 users is **p = 2e-09**. That is a
bug, not bad luck, and it invalidates the whole test. One line of chi-square, and it is the
highest-value check in the process

⚠️ **Novelty and weekends** — day 1 reads **+1.79pp**; by day 14 the daily lift is **+0.02pp**
and the cumulative figure still reads +0.45pp. The baseline itself swings **2.1pp** between
weekdays and weekends. Run whole weeks, and plot the daily lift, not just the cumulative one

⚠️ **Revenue metrics** — the common claim that heavy tails break the t-test is wrong: the
false-positive rate measured **3–4%**, slightly conservative. The real damage is to power. A
**real +10% lift** has **9%** power at n = 1,000 (the same lift on a well-behaved metric: 96%).
Capping the top 1% in advance takes power at n = 20,000 from 56% to **94%**

⚠️ **Segments** — slicing a flat test eight ways gives a **34%** chance of a fake winner

**Deciding** — three non-significant tests, and only one of them tells you anything. The
decision comes from where the **interval** sits relative to a **ship threshold**, never from
the p-value. "Not significant" ≠ "no effect"

A full worked example end to end — plan, SRM check, analysis, secondary metric, decision, and
the eighty-word report that contains everything a reader needs.

The practice notebook has you audit a real-looking write-up with four separate things wrong
with it, and design a test from a business brief.

Ten rendered figures, 30 slides, 209 verified assertions.

📁 [`Day-30-AB-Testing`](Day-30-AB-Testing)

| File | |
|---|---|
| [Slides (PDF)](Day-30-AB-Testing/Day30_AB_Testing.pdf) · [PowerPoint](Day-30-AB-Testing/Day30_AB_Testing.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-30-AB-Testing/Day30_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-30-AB-Testing/Day30_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-30-AB-Testing/Day30_Practice_Solutions.ipynb) |

---

## Module 3 — Machine Learning

### Day 31 — What Machine Learning Is

*Topics 3.1 + 3.2. The first machine learning session, rebuilt from zero. Nothing is
assumed — no earlier maths, no earlier Python. One idea per slide, a picture on every one,
and every claim measured rather than stated.*

**You already use this, several times a day** — the deck opens with six things students
already rely on (spam filtering, YouTube suggestions, face unlock, Maps, fraud alerts,
keyboard predictions) and the point that nobody wrote the rules for any of them

⭐ **Try to write a spam filter by hand, and watch it fail** — one rule tested on six real
emails, with a tick or a cross on each row. **4 right out of 6** — and both failures are
honest messages sent to the spam folder, which is the worst mistake you can make

⭐ **The flip, in one diagram** — ordinary programming takes rules + data and produces
answers; machine learning takes data + answers and produces the rules. Same three things,
arrows reversed. That is the entire definition

**The vocabulary on a real table** — sample, feature, label, model, annotated directly on
four laptops with their prices

⭐ **What "learning" actually is** — five phones, their RAM and their price. Three attempts
at a model with the error bars drawn each time: **254 → 14 → 1.2**. No mystery, just two
numbers being nudged until the error shrinks

⚠️ **The most important rule, measured** — a decision tree scored a **perfect 1.000** on
the rows it studied and **0.644** on rows it had never seen. A straight line scored 0.925
and 0.840. One memorised, one learned, and only hiding rows revealed the difference

**The three families** — supervised, unsupervised and reinforcement, told apart by one
question: *do we already have the answers?* Then regression vs classification, a decision
chart for naming any problem, and six real problems worked through

⚠️ **Why a model cannot read "Dell"** — a live `ValueError`, and the reason: every model
multiplies its inputs, and there is no answer to "Dell × 0.4"

⚠️ **Numbering categories invents an order that is not there** — Apple=0 … Lenovo=4 tells
the model that Lenovo is four times Apple and that HP sits halfway between Dell and
Lenovo. Measured on **600 laptops**: the average error **tripled, from ₹3,340 to ₹10,240**,
and the score fell from 0.960 to 0.642. Same data, same model — only the encoding changed

**One-hot encoding, built step by step** — one yes/no column per category, exactly one 1
per row, and no category bigger than any other

**When numbering IS correct** — Small/Medium/Large has a real order, and on 500 coffee
orders numbering ties one-hot exactly (₹5.25 either way) using **one column instead of
three**. The test is one sentence: *is one of these genuinely MORE than another?*

⚠️ **When one-hot goes wrong** — 900 delivery rows with 426 different pincodes becomes
**426 new columns**. The model stops learning and starts memorising: **+0.561** on studied
rows, **−0.494** on new ones, which is worse than guessing

The practice set ends by handing you a dataset with **four separate things wrong with it**
— and asks you to write a reusable checker that catches them.

Fifteen drawn figures, 35 slides, 83 verified assertions.

📁 [`Day-31-Intro-to-ML`](Day-31-Intro-to-ML)

| File | |
|---|---|
| [Slides (PDF)](Day-31-Intro-to-ML/Day31_What_Machine_Learning_Is.pdf) · [PowerPoint](Day-31-Intro-to-ML/Day31_What_Machine_Learning_Is.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-31-Intro-to-ML/Day31_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-31-Intro-to-ML/Day31_Practice_Questions.ipynb) |
| Practice answers | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-31-Intro-to-ML/Day31_Practice_Solutions.ipynb) |

---

### Day 32 — Getting Data Into Shape

*Topics 3.3 + 3.4, rebuilt in the Day 31 style. Before a model can learn anything, the
columns have to be in a shape it can read. One idea per slide, a picture on every one, and
every number on this page was measured, not estimated.*

⭐ **Watch a model pick the wrong phone** — you are holding an 8 GB phone at ₹30,000.
Phone A has the **same RAM** and costs ₹2,000 more. Phone B has **double the RAM** and
costs ₹500 more. The computer measures the distances as **2,000 and 500** and confidently
picks B. After scaling they become **0.23 and 1.83**, and it picks A. Nothing about the
phones changed — only the units

**The price column is not more important, it is just bigger** — a bar showing the price
column shouting **5,000 times louder** than the RAM column, which is the whole problem in
one picture

⚠️ **So who actually needs scaling?** Measured on 500 phones, three models side by side:

| Model | no scaling | with scaling |
|---|---|---|
| k-nearest neighbours | **0.056** | **0.872** |
| linear regression | 0.886 | 0.886 |
| decision tree | 0.825 | 0.825 |

Only the model that **measures distance** moved. The tree changed by exactly zero, because
"is the price above ₹20,000?" is the same question however you write the number

**The three scalers, worked by hand** — the formula and the arithmetic for `StandardScaler`,
`MinMaxScaler` and `RobustScaler`, each one on the same six numbers

⚠️ **What one outlier does to each** — five salaries of ₹30k–50k and one CEO on ₹400k, run
through all three and laid out as a table you read across. Min-max squeezes the five real
salaries into a spread of **0.05**; robust leaves them at **1.60** and simply reports the
CEO as sitting **28.6 IQRs out**. One value did that, and it did not even have to be wrong

⭐ **The column a model can never invent** — predicting the tip on a food order. A model
can **add** its columns and **multiply** them by weights, but it can never **divide** one
by another. So `bill ÷ items` is permanently out of reach. Handing it over moved the score
from **0.390 to 0.883** — no new data, nothing collected, two existing columns rearranged

⭐ **A date is never a feature** — the same timestamp used three ways on 900 deliveries:
the raw number scores **−0.007**, the hour scores **+0.232**, and "is it between 7pm and
10pm?" scores **+0.637**. Same column, three different amounts of thinking

**Four recipes you will use again and again** — divide one column by another · pull a date
apart · add things up · make a yes/no flag

⚠️ **More columns is not better** — 250 rows, 3 real columns, then junk piled on top. The
two lines go in opposite directions: the studied-rows score climbs **0.885 → 0.981** while
the new-rows score falls **0.854 → −0.454**, which is worse than guessing the average.
Every added column was pure random noise. Then `SelectKBest` finds the three real columns
again and the score comes back to **+0.854**

⚠️ **The most expensive mistake of the day** — 100 rows, 3,000 columns of random numbers
and a random target. Nothing can predict it, so the honest answer is zero. Pick the ten
best columns **before** splitting and you get **+0.421** — a discovery made of nothing. Put
the same picker **inside** the pipeline and it reports **−0.280**, the truth

**The two leaks, side by side** — a leaked **scaler** cost **0.0007**. A leaked **column
picker** cost **0.70**. It is the same keystroke; the difference is how many lottery
tickets the leaking step got to buy with your test rows

**The order that keeps you honest** — split, engineer, scale, select, train. With the one
piece of jargon worth knowing: `.fit()` *learns* the recipe, `.transform()` *applies* it,
and the hidden rows only ever get `.transform()`

The practice set ends by handing you a model that scores **0.998** with a correct split, a
correct scaler and no bug anywhere — and asks you to prove it is worth nothing.

Fourteen drawn figures, 30 slides, 19 practice questions, 134 verified assertions.

📁 [`Day-32-Scaling-and-Features`](Day-32-Scaling-and-Features)

| File | |
|---|---|
| [Slides (PDF)](Day-32-Scaling-and-Features/Day32_Getting_Data_Into_Shape.pdf) · [PowerPoint](Day-32-Scaling-and-Features/Day32_Getting_Data_Into_Shape.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-32-Scaling-and-Features/Day32_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-32-Scaling-and-Features/Day32_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-32-Scaling-and-Features/Day32_Practice_Solutions.ipynb) |

---

### Day 33 — Drawing the Best Line

*Topic 3.5, rebuilt in the Day 31 style. Your first machine learning model. The whole
thing is done on FIVE students first, with numbers small enough to check in your head,
and only then on the computer. Every number on this page was measured, not estimated.*

⭐ **Five students, one question** — hours of study per week against exam mark. A new
student does 6 hours. What will she score? She is not in the table, so you need a **rule**

**A line is a rule you can carry around** — `mark = 8 × hours + 26` answers for students
who were never in your data. And notice what it does *not* contain: it does not store the
five students, it stores **two numbers**

⭐ **Measuring how wrong a line is** — the error on one student drawn large. Then the
first idea, and why it fails: a good line and the **exactly upside-down** line both have
errors that add to **zero**, because the pluses and minuses cancel. The score tells you
nothing

⭐ **So square them first** — the full table, row by row: errors 0, +2, −3, 0, +1, adding
to 0 but squaring to **14**. Now "best" has a definition you can compute, and the name
**least squares** stops being jargon

⭐ **The squares drawn as actual squares** — each error becomes a real square on the chart,
so you watch the total shaded area shrink from **104 down to 14** as the line improves.
That picture is where the name comes from

**Why squaring, and not just dropping the minus sign** — five misses of 2 and one miss of
10 are both "10 marks wrong" in total, but squaring says the single blunder is **five
times worse**. That is the judgement we want

⭐ **The bowl** — try every slope and plot the error: 174, 104, 54, 24, **14**, 24, 54,
104, 174. Perfectly symmetric, exactly one bottom, no other dips to get stuck in

⭐ **Route 1 · the formula, worked by hand** — the full table of `hours − 3`, `mark − 50`,
their product and `(hours − 3)²`, totalling **80** and **10**. So the slope is 80 ÷ 10 =
**8**, and the intercept follows because the best line always passes through the average
point (3 hours, 50 marks)

⭐ **Route 2 · gradient descent, one step by hand** — before any code. The two nudges work
out to **−332** and **−100**, so one step at a learning rate of 0.03 takes the slope from
0 to **9.96** and drops the error from **13,154 to 1,518**

⚠️ **And watch it run** — the slope *overshoots* to 13.79 before coming back to 8. The
honest lesson: watch the **error**, not the parameters. The error only ever goes down —
1518 → 530 → 415 → 309 → 72 → **14.0**

**Two routes, the same two numbers** — the formula in one calculation, gradient descent in
about 800 steps, both landing on slope 8 and intercept 26. Learn the second one properly:
the formula is a shortcut that only exists for straight lines, while walking downhill is
how essentially every modern model is trained

**Say the slope out loud** — *"one extra hour a week is worth about 8 more marks."* If you
cannot finish that sentence, you have not understood your own model

⚠️ **The intercept trap** — 26 is the line's answer at zero hours, but nobody in the data
studied fewer than 1. It is an extrapolation, and you should not quote it

⭐ **R², honestly** — **1 − (14 ÷ 654) = 0.979**, drawn as a picture: the flat line at the
average 50 against the fitted line, with the errors marked on both. R² compares your line
with guessing the average, and that is **all** it does

⚠️ **An R² of 0.75, and the line is still wrong** — a second dataset where studying helps
a lot at first and then levels off. The score looks respectable, but the errors swing
**−4.7, +5.0, +2.2, −3.5** across the range. A pattern in the errors beats any score

**Sixty students instead of five** — the slope drops from 8 to **5.44**, R² 0.896, average
miss 4.5 marks. Five students was never enough to pin the slope down, and that is the real
lesson

**Split first** — 0.900 on the rows it studied, 0.883 on rows it never saw. A gap of
**0.017**, against the Day 31 decision tree that scored a perfect 1.000 and then collapsed
to 0.644. A straight line has two numbers to adjust; it cannot memorise

⚠️ **Never extrapolate** — nobody studied more than 11.9 hours. Ask the line about 25 and
it answers **164 marks on a paper out of 100**, without blinking

**Five mistakes everybody makes once** — including the one that gets people into print:
*hours cause marks*. A line measures that two things move together, and is completely
silent about why.

The practice set ends by handing you a board memo with an **R² of 0.93** and asking you to
find the **two separate reasons** its conclusion does not follow.

Seventeen drawn figures, 38 slides, 19 practice questions, 221 verified assertions.

📁 [`Day-33-Simple-Linear-Regression`](Day-33-Simple-Linear-Regression)

| File | |
|---|---|
| [Slides (PDF)](Day-33-Simple-Linear-Regression/Day33_Drawing_the_Best_Line.pdf) · [PowerPoint](Day-33-Simple-Linear-Regression/Day33_Drawing_the_Best_Line.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-33-Simple-Linear-Regression/Day33_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-33-Simple-Linear-Regression/Day33_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-33-Simple-Linear-Regression/Day33_Practice_Solutions.ipynb) |


### Day 34 — More Than One Column

*Topic 3.6. Multiple linear regression. The maths is a small step — one number per column
instead of one number in total. The hard part is reading the answer, and that is where
most of the day goes. Every number on this page was measured, not estimated.*

⭐ **Six flats, two facts each** — flats 3 and 6 are both 900 sqft, but one has two
bedrooms and rents for ₹21,000 while the other has three and rents for ₹23,000. A model
that only knows the area **must predict the same number for both**, so it is guaranteed to
be wrong on one of them

**One number per column, and nothing else changes** — `rent = 2 × area + 1 × bedrooms + 2`.
Errors still add to zero, squares still add to 4, R² is still 0.981. The whole six-flat
table is worked by hand so every prediction can be checked with a calculator

⭐ **A line becomes a flat sheet** — one input column draws a line, two draw a plane, drawn
in 3D. And an honest warning: with three columns it becomes a shape in four dimensions
that nobody can draw. **That is the last slide where you can see the model**

**Each column alone, and the two together** — area alone 0.9736, bedrooms alone 0.6923,
both 0.9808. Area was doing most of the work — but bedrooms still cut the squared error
from 5.5 to 4.0, a 27% reduction

⭐ **What a coefficient actually promises** — not "bigger flats cost ₹23 more per foot",
but: take two flats **identical** in bedrooms, age and distance, and the extra foot is
worth ₹23. Shown by predicting a 1,000 sqft flat and a 1,001 sqft flat and watching the
gap come out at exactly the coefficient

⚠️ **The sign that flips** — on 500 flats, bedrooms alone says **+₹4,683** per bedroom.
Bedrooms alongside square footage says **−₹1,474**. Nothing was changed in the data, there
is no bug, and **both numbers are correct**

⭐ **Why, with no regression involved** — across all 500 flats, average rent climbs with
bedrooms: ₹13,717 → ₹18,026 → ₹22,827 → ₹28,332. Among flats of **850–1,150 sqft** it goes
the other way: ₹20,529 → ₹19,994 → ₹19,591. Two true tables pointing in opposite
directions, and the rule that follows: **a coefficient is not a property of its column —
it is a property of the column and every other column in the model**

⚠️ **Two columns saying the same thing** — somebody adds `sqm`, the area again in square
metres. Across four splits the coefficients swing from **+1,435 to −883** on `sqft` and
from **−22,257 to +9,754** on `sqm`. But their combined effect is **+₹23 per sqft every
single time**, and the hidden R² never moves. *The model is fine. The explanation is
ruined* — that is multicollinearity in one sentence

**And when NOT to drop a column** — `sqft` and `bedrooms` correlate at 0.79, well above the
0.8 rule you will read online. Dropping bedrooms would have thrown away the most
interesting finding of the day. The question is not "do they move together" but "do they
**mean** the same thing"

⚠️ **R² can never go down when you add a column** — thirty columns of pure random numbers
raised it every single time, 0.8349 → 0.8496. Adjusted R² barely flinched (0.8330 →
0.8334). The hidden score fell steadily, 0.8114 → 0.7731. **Adjusted R² is a weak guard,
not a safe one**

**So add columns one at a time** — and watch how uneven it is: bedrooms bought +0.022,
age bought +0.101. Add them together and you would never know which was which

**A word column, back to one-hot** — three furnishing categories become **two** columns,
not three. The dropped category does not vanish; it becomes the **zero point** that every
other coefficient is measured against

⭐ **Which column matters most? Not the biggest coefficient** — raw, `sqft` looks like the
smallest effect in the model at **+23**, next to **−4,555** for unfurnished. Scaled, it is
**three times bigger than anything else**. A coefficient's size depends entirely on the
units of its column

⚠️ **Four columns, four ways to walk off the edge** — and a flat can be inside every single
range and still be impossible: **400 sqft with 5 bedrooms**. Zero such rows exist, so the
model has never seen the combination

The practice set ends with a hospital model reporting that **each extra nurse on a shift is
associated with 0.66 more deaths**, and asks you to find the one column that was left out.

Sixteen drawn figures, 36 slides, 19 practice questions, 291 verified assertions.

📁 [`Day-34-Multiple-Linear-Regression`](Day-34-Multiple-Linear-Regression)

| File | |
|---|---|
| [Slides (PDF)](Day-34-Multiple-Linear-Regression/Day34_More_Than_One_Column.pdf) · [PowerPoint](Day-34-Multiple-Linear-Regression/Day34_More_Than_One_Column.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-34-Multiple-Linear-Regression/Day34_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-34-Multiple-Linear-Regression/Day34_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-34-Multiple-Linear-Regression/Day34_Practice_Solutions.ipynb) |


### Day 35 — Yes or No

*Topic 3.7. Logistic regression. The first model that answers a question instead of
predicting a number — and the first one where **the answer you report is a choice you
made**, not something the maths hands you. Picks up directly from the cost function and
gradient descent session. Every number on this page was measured, not estimated.*

⭐ **Why a straight line will not do** — fit a line to ten students' pass/fail results and
it predicts **−9%** for a student who studied one hour. Not "unlikely". Negative nine
percent. A probability has to live between 0 and 1, and a line does not know that

**The S-curve, built in two steps** — first the familiar `w × x + b`, which can be any
number at all; then the sigmoid, which squashes any number into (0, 1). `sigmoid(0)` is
exactly 0.5, and you can work it out without a calculator

**Fitted on the ten students** — w = **0.906**, b = **−4.983**. p at 1 hour is 0.017, at 5
hours 0.389, at 6 hours 0.611, at 10 hours 0.983. The curve crosses 0.5 at **5.50 hours**

⚠️ **Squared error has a ceiling, and that is the problem** — the worst a squared error
can ever be is 1.0. Log loss has no ceiling: being 99.99% confident in something that does
not happen costs **9.21**. Worked out side by side at p = 0.9, 0.1, 0.001 and 0.0001

⭐ **One disaster among 99 good predictions** — the average squared error is **0.0199**,
which hides it completely. The average log loss is **0.1734**, and **40% of that total is
the single bad row**. The cost function's whole job is to make a confident mistake
impossible to ignore

**Gradient descent, unchanged** — the update is still `error = prediction − truth`, exactly
as yesterday. The *only* difference is that the prediction now comes out of a sigmoid.
Shown converging on the ten students

⭐ **What a coefficient means, and the mistake almost everyone makes** — w = 0.906 does
**not** add 0.906 to the probability. Between 4 and 8 hours the probability steps are
**+0.184, +0.223, +0.184, +0.110** — all different. The **odds** go 0.257 → 0.636 → 1.573
→ 3.891 → 9.626, multiplying by **2.4742 every single step**, which is e⁰·⁹⁰⁶

**The boundary, and the threshold nobody chose** — `.predict()` silently applies 0.5.
On 800 students, raising the cut-off from 0.3 to 0.8 takes precision from 0.690 to
**0.903** and accuracy from 0.692 down to 0.592. **Neither number is "right" until you say
what each mistake costs**

⚠️ **Accuracy without a baseline is not a result** — the campus placement model scores
**0.7458** on hidden rows. Guessing "placed" for everybody scores **0.65**

**The confusion matrix** — 240 hidden students: 135 correctly placed, 44 correctly not,
**40 false alarms and 21 missed**. Four numbers that one accuracy figure had hidden

**One real student, scored end to end** — CGPA 8.4, two internships, no backlogs, mock
score 7.5, CSE. Every term written out: z = **+3.797**, p = **0.978**

**Which column matters most** — the raw coefficients say CGPA (+1.044). Scaled, CGPA
(0.907) still leads, but internships (0.550) overtakes the branch dummies. Same trap as
Day 34, same fix

⚠️ **`stratify=y` is not optional** — on a flag that occurs in **9 of 800 rows**, eight
random splits put between 0.83% and 1.67% of it in the hidden half. With `stratify=y`,
every split is 1.25%

The practice set builds logistic regression **from scratch** — the gradient descent loop
with a sigmoid in it — and confirms it lands on the same answer as scikit-learn to four
decimal places. It ends with a deployed hiring screener that is **86% accurate**,
auto-rejects applicants below 0.5 without human review, and quietly throws away **44 of
the 66 people who would have been hired**.

Sixteen drawn figures, 37 slides, 19 practice questions, 354 verified assertions.

📁 [`Day-35-Logistic-Regression`](Day-35-Logistic-Regression)

| File | |
|---|---|
| [Slides (PDF)](Day-35-Logistic-Regression/Day35_Yes_or_No.pdf) · [PowerPoint](Day-35-Logistic-Regression/Day35_Yes_or_No.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-35-Logistic-Regression/Day35_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-35-Logistic-Regression/Day35_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-35-Logistic-Regression/Day35_Practice_Solutions.ipynb) |

---

### Day 36 — Honest Scores

*Topic 3.8. Train/test split, cross-validation, pipelines. **No new model today.** Everything
here applies as much to the straight line from Day 33 as to the trees coming next week.
This is the day the course stops asking "can I build a model" and starts asking **"is the
number I just reported true?"** Every figure on this page was measured, not estimated.*

⭐ **A perfect score that means nothing** — a decision tree scores **1.0000** on the 84
students it studied and **0.6389** on the 36 it never saw. Guessing "passed" for everybody
scores **0.7500**. Read the first column and the tree is the best model in the room; read
the second and it is beaten by having no model at all

**Memorising, drawn** — the k=1 decision boundary carves a little island around every
single student. k=15 gets some of them wrong on purpose, and does better on strangers

**The same thing in regression** — polynomial degree 1 → 14. The studied R² rises **every
single time** (0.7590 → 0.9197) and the held-back R² falls **every single time**
(0.8319 → 0.5865). Rising train accuracy is not evidence of anything

⚠️ **One split is a lottery** — twenty `random_state` values on the same 120 students, the
same model, not one character of code changed: accuracy ran from **0.7222 to 0.8889**.
A spread of **16.7 points**. On 2,000 rows the same experiment spread 4.7

**Why it swings** — with 36 held-back rows, one student is worth 1/36 = 0.0278. **Six
students' difference is the entire spread**

⭐ **Cross-validation, drawn out in full** — five rounds, every row held back exactly once
and studied four times. Ten cross-validations of the same 120 rows spread **4.2 points**
against the single split's 16.7 — **four times tighter from identical data**

**How many folds** — 3-fold 0.8250 ± 0.0433, 5-fold 0.8250 ± 0.0543, 10-fold 0.8083 ±
0.0966. The means barely move; the spread doubles, because each fold scores fewer rows

⚠️ **Leave-one-out's ± is arithmetic, not uncertainty** — every fold tests one row, so
every fold scores 0 or 1. With 99 of 120 right the sd **has to be 0.3816**, and would be
for any model with that mean, however stable. Quote the mean and say nothing about spread

⭐ **The sorted file** — the export arrives ordered by outcome. Plain `KFold(5)` puts **no
passes at all in fold 1**, which then scores **0.1250**. Reported accuracy falls from
0.8417 to **0.7333**. Nothing was wrong with the model; the folds were built wrong

⚠️ **81.5% accuracy on coin flips** — 200 patients, 5,000 columns of pure random numbers,
labels generated by a coin. Pick the best 20 columns using every row, then cross-validate:
**0.8150**. Put the same selection inside a Pipeline: **0.5400**. A difference of 27.5
points, entirely invented, and the first number is the one that gets published

**But not every step leaks, and saying so would be false** — scaling before the split
leaked **+0.0000**, median-filling **−0.0067**, selection **+0.2750**. The rule that
separates them: **does the step look at `y`?** Scaling never does; `SelectKBest` does

⭐ **And the leak is exactly as big as the choice is unstable** — fold-to-fold agreement on
the chosen columns of 25% → leak +0.2750; 41% → +0.0600; 58% → **+0.0000**. *The danger
lives precisely where the evidence is weakest*

**One object, no leaks** — a `ColumnTransformer` filling 76 missing incomes with a median,
scaling three numbers and one-hot encoding two word columns, all refitted inside every
fold by a single `cross_val_score` call. **0.8044 against a 0.6144 baseline**, with a
studied-to-held-back gap of 0.0033

**And an honest closing admission** — on that data, doing it by hand gave **the identical
0.8044**. The case for pipelines is not a better score. It is that correctness stops
depending on you remembering

**Do you still need a test set?** — if you only *fit*, cross-validation alone is honest. If
you also *choose* (best of five models, best of ten depths), that is a choice made using
`y`, and best-of-N is not an average of N

The practice set ends with a deployed HR model reporting **90.6% accuracy** that turns out
to match its own do-nothing baseline exactly, and to have flagged **2 of the 187 people who
actually left**. Three separate faults, and the textbook one — the leak — moves the number
by 0.0005.

Nineteen drawn figures, 45 slides, 19 practice questions, 277 verified assertions.

📁 [`Day-36-Cross-Validation-and-Pipelines`](Day-36-Cross-Validation-and-Pipelines)

| File | |
|---|---|
| [Slides (PDF)](Day-36-Cross-Validation-and-Pipelines/Day36_Honest_Scores.pdf) · [PowerPoint](Day-36-Cross-Validation-and-Pipelines/Day36_Honest_Scores.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-36-Cross-Validation-and-Pipelines/Day36_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-36-Cross-Validation-and-Pipelines/Day36_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-36-Cross-Validation-and-Pipelines/Day36_Practice_Solutions.ipynb) |

---


### Day 37 — What Right Means

*Topic 3.9. Evaluation metrics for classification. **Still no new model.** Day 36 asked
whether your number is honest; today asks whether it is the right number. Every figure
here was measured on 6,000 card payments, 4.83% of them fraudulent.*

⭐ **95.83% accurate, and almost worthless** — against a baseline of **0.9517** for
"never block anything". A gain of **two thirds of a percentage point**, and 223 of the
290 frauds went straight through

**The four boxes** — every prediction is a true/false positive/negative, and accuracy is
the only metric that uses all four. That is exactly why it can hide the two that matter

⭐ **Precision and recall: same numerator, different denominator** — 67/94 = **0.7128**
and 67/290 = **0.2310**. Precision asks about the model's claims; recall asks about the
world's cases

**Four cut-offs, four different banks** — 0.05 blocks 1,216 cards and catches 85% of
fraud; 0.90 blocks 10 and catches 2.4%. Nothing about the model changes

⚠️ **Accuracy is highest at the cut-off that misses 223 frauds.** On imbalanced data,
maximising accuracy is a way of asking the model to do nothing

⚠️ **At a 0.90 cut-off precision FALLS**, to 0.700 from 0.814. Only 10 cards are flagged,
so one mistake moves it ten points — **precision is noisy when the flagged set is tiny**

⭐ **Why F1 is a harmonic mean** — precision 0.95 with recall 0.02 is a system that blocks
four cards a year. A plain average calls that **0.485**. F1 calls it **0.039**

**Three defensible rules, three different banks** — maximise F1 → block 341; maximise
balanced accuracy → block 1,216; maximise plain accuracy → block 110. All three survive
a meeting

⭐ **What AUC actually means, verified by brute force** — pick a random fraud and a random
honest payment; AUC is the chance the fraud scores higher. Sampled over **400,000 pairs**
it came out **0.9142** against `roc_auc_score`'s **0.9141**

⚠️ **Where ROC flatters you** — the identical model scored on progressively rarer fraud:
ROC AUC held at **0.9141 → 0.9098 → 0.9322 → 0.8949** while average precision collapsed
**0.4528 → 0.0740**. ROC's false positive rate divides by an enormous denominator; at a
0.05 cut-off 970 false alarms look like an FPR of 0.17 and are four blocks in five

⭐ **Stop arguing about metrics. Count the money.** The cheapest cut-off moved from
**0.05 to 0.58** as the price of a wrongly blocked card went from ₹5 to ₹400. The model
never changed

**More than two classes** — 1,800 support tickets. Accuracy 0.7583, and the 'high
priority' class has recall **0.4080** on a support of 125. Weighted F1 says 0.7479;
macro F1 says **0.6377**, because 'high' is 7% of tickets and weighted averaging lets the
easy class answer for the whole model

The practice set ends with two teams arguing over an insurance model — one wins on three
metrics, one catches 81% of the fraud instead of 32% — and asks you to referee it with
money. Beta wins by **₹10.64 million**, but only while an investigation costs under about
₹11,000.

Seventeen drawn figures, 39 slides, 19 practice questions, 417 verified assertions.

📁 [`Day-37-Evaluation-Metrics`](Day-37-Evaluation-Metrics)

| File | |
|---|---|
| [Slides (PDF)](Day-37-Evaluation-Metrics/Day37_What_Right_Means.pdf) · [PowerPoint](Day-37-Evaluation-Metrics/Day37_What_Right_Means.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-37-Evaluation-Metrics/Day37_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-37-Evaluation-Metrics/Day37_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-37-Evaluation-Metrics/Day37_Practice_Solutions.ipynb) |

---


### Day 38 — Ask the Neighbours

*Topic 3.10. k-Nearest Neighbours — the first model that fits no equation at all. It
memorises the data and answers by looking things up. A short day: 21 slides, three
sections, one idea that matters more than all the rest.*

**It does not learn** — `.fit()` just stores the data. Linear and logistic regression keep
a handful of coefficients; KNN keeps the entire dataset and pays for it on every single
prediction

⭐ **One applicant, one line of code, two different answers** — income ₹44,000, 18 years
employed. On the raw numbers her five nearest neighbours have service of **3.6, 2.6, 11.6,
0.8, 12.1 years** and the vote is **0 of 5 → REJECT**. After scaling they have **18.3,
18.1, 18.0, 17.8, 18.1** and the vote is **5 of 5 → APPROVE**

⚠️ **Why that happens** — income has a spread of 26,041 and years of service 5.79, a ratio
of **4,496 : 1**. Two applicants ₹200 apart in income and 18 years apart in service sit a
distance of 200.8 from each other. The eighteen years moved it by **0.8**

⭐ **Unscaled, KNN scored below the baseline at every k we tried** — 0.5450, 0.5650,
0.5800, 0.5783 against a "reject everybody" score of **0.5967**. Scaled, the same model
reaches **0.8200**. One line of code is worth **24 points**

**Choosing k, cross-validated** — k = 1 scores **1.0000** on its own rows and **0.7317** on
new ones, the clearest picture of overfitting in the course. k = 101 scores 0.8083, below
the best. **k = 15 won at 0.8200** — beating logistic regression's 0.8083

**Two weaknesses, measured** — predicting 1,000 rows takes 21 ms at 1,000 stored rows and
**475 ms** at 100,000, while logistic regression stays at 0.3 ms. And as the columns go
from 2 to 1,000 the farthest point goes from **40.64× to 1.13×** the distance of the
nearest, so accuracy collapses from 0.9660 to **0.5680** — the curse of dimensionality

**It does regression too** — swap the vote for an average. The staircase in the k = 1 fit
is the model copying single stored points, because there is no equation to make a curve

The practice set uses 800 machines that fail when they run **either too cold or too hot** —
a boundary logistic regression cannot draw. Unscaled KNN scores **0.5150** (chance); scaled
it scores **0.8125** and beats logistic regression by **19 points**. Part B proves the
culprit: delete the single least useful column and the *unscaled* model jumps to 0.8025,
because its units were drowning the other two.

Nine drawn figures, 21 slides, 14 practice questions, 188 verified assertions.

📁 [`Day-38-K-Nearest-Neighbours`](Day-38-K-Nearest-Neighbours)

| File | |
|---|---|
| [Slides (PDF)](Day-38-K-Nearest-Neighbours/Day38_Ask_the_Neighbours.pdf) · [PowerPoint](Day-38-K-Nearest-Neighbours/Day38_Ask_the_Neighbours.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-38-K-Nearest-Neighbours/Day38_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-38-K-Nearest-Neighbours/Day38_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-38-K-Nearest-Neighbours/Day38_Practice_Solutions.ipynb) |

---

### Day 39 — Twenty Questions

*Topic 3.11. Decision trees — the first model you can read out loud. Yesterday's KNN
could not explain itself; this one answers in sentences a committee could check. 23
slides, three sections.*

**The data** — 900 past scholarship decisions from a committee that never wrote its rule
down. 299 awarded, so guessing "not awarded" every time already scores **0.6678**. That
is the bar

**A tree is a flowchart it writes for you** — each box asks one yes/no question about one
column; a leaf is a box of past students and the answer is whichever label is in the
majority there. One applicant, three questions, and `predict_proba` returns **158/171 =
0.924** — literally the fraction of that leaf who were awarded, no arithmetic involved

⭐ **Scaling makes exactly no difference** — **0.8967** raw, **0.8967** standard-scaled,
**0.8967** with income in lakhs, **0.8967** with marks multiplied by a thousand. Not
approximately: identical. The same four versions move KNN from **0.6711** to **0.8622**.
A tree compares, KNN measures distance — opposite requirements from the same table

**How it picks a question, worked by hand** — Gini impurity is **0.4437** at the root.
Split on `marks ≤ 74.5` and the two sides come out 0.2763 and 0.4534, weighted
**0.3369**, a drop of **0.1068** — twelve times better than the income question. Then it
does that for all **960** candidate thresholds (63 on marks, 50 on attendance, 846 on
income, 1 on sport), keeps the winner, and repeats inside each half

⚠️ **Left alone it memorises** — unlimited depth gives training accuracy **1.0000**,
cross-validated **0.8478**, and **137 leaves for 900 students**. A gap of **+0.1522** is
the signature. `max_depth=5` fixes it at **0.9078**; `min_samples_leaf=10` closes the gap
to **+0.0094**

**Why it wins here, and when it would lose** — the committee's real rule contains "marks
at least 75 AND attendance at least 80", which is a corner, and a tree draws corners for
free. It beats logistic regression **0.9078 to 0.8100**. Part D of the practice set hands
students a dataset with a *smooth* truth, where the same tree comes **last** — the point
being that there is no best algorithm, only the one whose shape matches the truth

The practice set also shows what feature importances are worth: duplicate the `marks`
column and its importance collapses from **0.5306 to 0.0906**, with the missing 0.4399
sitting on the copy. No information was added.

Ten drawn figures, 23 slides, 15 practice questions, 184 verified assertions.

📁 [`Day-39-Decision-Trees`](Day-39-Decision-Trees)

| File | |
|---|---|
| [Slides (PDF)](Day-39-Decision-Trees/Day39_Twenty_Questions.pdf) · [PowerPoint](Day-39-Decision-Trees/Day39_Twenty_Questions.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-39-Decision-Trees/Day39_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-39-Decision-Trees/Day39_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-39-Decision-Trees/Day39_Practice_Solutions.ipynb) |

---

### Day 40 — A Hundred Opinions

*Topic 3.12. Random forests — the first ensemble. Yesterday's tree was readable but
twitchy; today we fix the twitchiness and pay for it in readability. 23 slides, three
sections.*

**Harder data** — the same scholarship committee, but **1200 decisions and ten columns**,
of which **three are pure noise** by construction. Baseline **0.5708**. A single tree
manages 0.7492 unlimited, **0.8200** after a 28-combination grid search

⭐ **The real win is not accuracy, it is stability** — refit on a random 90% of the rows
five times and ask about the same 200 applicants. The tuned tree gives **41 of them two
different answers** (one in five). The forest gives **8**. A committee can defend being
82% accurate; it cannot defend changing its mind about one applicant in five

**Bootstrap sampling** — each tree draws 1200 rows *with replacement*, so it sees about
**63.2%** of them (that is 1 − 1/e, not a coincidence) and never sees the rest. Those
left-out rows become the **out-of-bag score**: 0.8475 here, free, no extra fitting

**Two dice** — different rows per tree, and only `max_features` random columns offered at
each split. Tested honestly over 50 fits, only `max_features=1` is clearly worse; the
spread from 3 to 10 is **0.0089** against a fold-to-fold sd of **0.0194**, so **nothing
in that range is established**

⚠️ **The forest scores 1.0000 on its training rows too** — a gap of +0.1617. That is
guaranteed by construction, not a warning, and pruning to close it makes things worse:
`max_depth=3` drops CV to 0.7918. A single 5-fold split said depth 8 *beat* unlimited at
0.8433; over 50 folds it is **0.0018 worse and wins only 17 of 50**

⚠️ **feature_importances_ cannot be trusted** — `club_hours` is random data and the forest
ranks it **6th of 10**, above two columns that are genuinely in the rule. The three noise
columns collect **0.1730** between them. Permutation importance, measured on held-out
data, puts all three at **−0.0117** — two of them negative

**What it cost** — no `export_text` (17,863 leaves across 100 trees), roughly 40× slower
to fit, and on Day 39's *smooth* exam data the forest finishes **last**, below the single
tree, because ensembling reduces variance and cannot reduce bias

The headline: forest **0.8383** against the tuned tree's 0.8200. Is 1.8 points real? Over
50 paired folds the forest wins by **0.0308** and comes out ahead in **42 of 50** — and
the same test shows the single split had flattered the tree by 1.6 points.

Twelve drawn figures, 23 slides, 15 practice questions, 156 verified assertions.

📁 [`Day-40-Random-Forests`](Day-40-Random-Forests)

| File | |
|---|---|
| [Slides (PDF)](Day-40-Random-Forests/Day40_A_Hundred_Opinions.pdf) · [PowerPoint](Day-40-Random-Forests/Day40_A_Hundred_Opinions.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-40-Random-Forests/Day40_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-40-Random-Forests/Day40_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-40-Random-Forests/Day40_Practice_Solutions.ipynb) |

---

### Day 41 — The Widest Street

*Topic 3.13. Support vector machines. One idea, carried the whole way: of all the lines
that separate the groups, keep the one with the widest empty street either side.
26 slides, three sections, built around **six animations** rather than static figures.*

**The street** — every model so far asked "where is the boundary?" An SVM asks "where is
the **widest gap**?" and puts the boundary down its middle. Width is a claim about data
you have not seen yet: it is how far a new point can land from its group before the line
gets it wrong

⭐ **Only the points on the kerb matter.** On the 32-point toy, **3 points** are support
vectors — 9% of the data. Delete the other 29, refit, and the boundary is **identical**.
No other model you have met is defined by so little of its data, and that is both the
elegance and the fragility: one mislabelled row near the boundary drags the whole thing

**The formula, built in four steps** — "widest street" is first turned into a number
(width = 2 / ||w||, so widest = smallest ||w||), then slack **ξ** is introduced as how far
one point fell short of its kerb (0 if it behaved, above 1 if it is on the wrong side),
then the two are glued together into the objective every SVM minimises:
**½||w||² + C × (ξ1 + ξ2 + … + ξn)**. Each term gets its own labelled note; no symbol is
left unexplained

⭐ **`C` shown deciding, in real numbers.** Two actual lines on the overlapping data, both
scored under the formula. Line A is wide (width 4.84, total slack 10.95); line B is narrow
(width 1.08, slack 2.07). At `C = 0.01` the totals are **0.195 vs 1.735** — A wins. At
`C = 100` they are **1095.4 vs 209.0** — B wins. Same data, same two lines, winner
reversed. `C` does not adjust the line; it changes which line counts as best

**When no line works** — one group in the middle, the other in a ring around it. Baseline
0.5000, linear SVM **0.6000**, and logistic regression **0.4167**, which is *worse than
guessing*. Add one column — distance from the centre — and the ring lifts off the page so
a flat sheet slides between them. `kernel="rbf"` gets that for free: **1.0000**

**`gamma` — how local the curve is.** Every caption in this section is a measured
cross-validated score, not an adjective: **0.633** at gamma 0.004 (too smooth), **1.000**
at 0.393, **0.783** at 50 (islands around each point). `C` and `gamma` fail in the same
direction, so they are searched together

⚠️ **Always scale first.** Same data, same model: **0.7500** unscaled, **0.9200** inside
a `StandardScaler` pipeline — seventeen points from one line of code. A random forest on
the identical raw columns gets 0.8800 and does not care, because a tree *compares* values
while an SVM *measures distance* between them

**The honest limit** — training time grows roughly like n². Multiply the rows by 48 and
the SVM's fit time multiplies by about 700, the forest's by under 20. SVMs are for
**small, wide, clean, numeric** data; forests are for almost everything else

Six animations, 26 slides, 12 practice questions in four parts, 118 verified assertions.

> **Note on the slide files.** The PowerPoint carries the six animations as looping GIFs —
> open it in slideshow mode to see them move. The PDF cannot animate, so each animation
> appears there as a three-panel strip showing start, middle and end.

📁 [`Day-41-Support-Vector-Machines`](Day-41-Support-Vector-Machines)

| File | |
|---|---|
| [Slides (PDF)](Day-41-Support-Vector-Machines/Day41_The_Widest_Street.pdf) · [PowerPoint — animated](Day-41-Support-Vector-Machines/Day41_The_Widest_Street.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-41-Support-Vector-Machines/Day41_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-41-Support-Vector-Machines/Day41_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-41-Support-Vector-Machines/Day41_Practice_Solutions.ipynb) |

---

### Day 42 — Counting the Clues

*Topic 3.16. Naive Bayes — the model that does arithmetic instead of geometry. Every
model so far drew something: a line, a staircase, a street. This one draws nothing. It
tallies how often each clue appears in each class and compares two totals.
21 slides, three sections, four animations.*

**Bayes' rule, built from tally marks.** Conditional probability was never taught in
Module 2 (topics 2.7 and 2.8 were skipped), so this day builds it from zero. Twenty
short messages, eight of them spam. Seven contain the word "free", and **six of those
seven are spam** — so `P(spam | free) = 6/7 = 0.857`, obtained by covering rows with your
hand. Then Bayes' rule gives `0.750 × 0.400 ÷ 0.350 = 0.857`: the identical number. The
rule is not a new fact about the world, it is how you reach that same count when the
table is too big to cover

⚠️ **P(A|B) is not P(B|A).** On the same twenty messages, `P(spam | free) = 0.857` but
`P(free | spam) = 0.750`. Same two words, different question. This is the prosecutor's
fallacy, and the slide gives the medical-testing and DNA-evidence versions of it

**Why "naive".** With two clues you need 4 combinations, with ten you need 1,024, with a
1,000-word vocabulary you need a 302-digit number of them — and we have 20 messages. So
the model refuses the question and multiplies single-word probabilities instead

⭐ **The assumption is false, and the deck proves it.** Independence predicts **half a
message** in the corner where there really is **one** — *"are you free for a meeting"*,
because those words travel together. Wrong by a factor of 2, measured, on 20 rows. And
naive Bayes remains one of the best spam filters ever built: classifying needs only the
**ranking** of two totals, and the distortion preserves the order even when it wrecks the
numbers. Which is why you trust `predict()` and not `predict_proba()`

**The zero that ruins everything.** "Meeting" never appears in the 8 spam messages, so
`P(meeting | spam) = 0` and the whole product collapses to zero — the model is *certain*,
on the strength of one word it has never seen. Laplace smoothing adds α to every count;
at α = 1 the answer becomes **39.5% spam**, still ham but for a reason that survives a
missing word

**And the one that ruins it quietly.** 200 clues at p = 0.01 multiply to **exactly 0.0** —
below the smallest float64 — while the logs sum to a perfectly ordinary −921.03. Logs
never change which total is bigger, so nothing is lost

**The honest trade.** On 1,797 handwritten digits, MultinomialNB scores **0.9009** against
the SVM's **0.9805** — last place, eight points behind — and runs in **0.010s** against the
forest's **1.985s**. You reach for it not because it wins but because it answers in ten
milliseconds and shows you the floor. It also needs **no scaling** (it never measures a
distance) and has essentially one knob

Four animations, 21 slides, 12 practice questions in four parts, 135 verified assertions.

> **Note on the slide files.** The PowerPoint carries the four animations as looping GIFs —
> open it in slideshow mode to see them move. The PDF cannot animate, so each one appears
> there as a three-panel strip showing start, middle and end.

📁 [`Day-42-Naive-Bayes`](Day-42-Naive-Bayes)

| File | |
|---|---|
| [Slides (PDF)](Day-42-Naive-Bayes/Day42_Counting_the_Clues.pdf) · [PowerPoint — animated](Day-42-Naive-Bayes/Day42_Counting_the_Clues.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-42-Naive-Bayes/Day42_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-42-Naive-Bayes/Day42_Practice_Questions.ipynb) |
| Practice solutions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-42-Naive-Bayes/Day42_Practice_Solutions.ipynb) |

---

### Day 43 — Finding Groups Nobody Labelled

*Topic 3.17. K-Means clustering — the first model that is never told the answers. For
twelve days every model has been handed a column of correct answers to copy. Today that
column is gone. 19 slides, three sections, five animations.*

**240 customers, two columns, no labels.** How many times they ordered last month, and
their average order value. Nothing else — no segments, no tags, and no way to score an
answer, because there is nothing to score it against

**The algorithm is four lines:** pick k, drop k centres at random, assign every point to
its nearest centre, move each centre to the middle of what it caught, repeat. On our data
it converged in **four passes** — inertia 220.7 → 93.5 → 42.5 → 41.5,
with 48 then 6 then 0 customers changing their mind. The twenty lines students write
themselves match scikit-learn exactly

⭐ **Why it always stops, and why that is not reassuring.** Assigning to the *nearest*
centre cannot lengthen a distance, and the *mean* is the best place to stand — so both
steps can only lower inertia, and a number that only falls must run out of room. But the
loop halts the moment nothing moves, and nothing-moves can happen at a bad arrangement:
**10 of 30 random starts got stuck**, returning 179.7 or 203.4 instead of 41.5

⚠️ **You cannot choose k by minimising inertia.** It falls every single time —
480.0 at k=1 down to 11.8 at k=10 — and reaches **exactly 0** when every row is its own
cluster. The elbow is visible in the drops (150.7 for the third cluster, **10.8** for the
fourth), and the silhouette has a real peak: **0.742 at k=3**, the right answer, found
without ever being told

⚠️ **Scaling decides everything.** Value varies 39× more than orders, so the raw
model cut on price alone — two horizontal lines, all 160 small-basket customers lumped
together. Agreement with the real groups: **0.467 raw against 0.975 scaled**

**Three assumptions you make whether you mean to or not:** clusters are round, similarly
sized, and k is known. Two crescents score **0.234**; one big group and two small ones gets
split **65 / 106 / 109** where the truth was 30 / 30 / 220

⭐ **The trap in the scoring.** On the crescents the silhouette reads **0.488** — a
middling number you would shrug at and accept, attached to a near-worthless result.
Silhouette measures *separation*, not *correctness*, and nothing can measure correctness
because nobody labelled the data. Plot your clusters

**The payoff.** The three groups turn out to be students (17.9 orders of ₹234),
families (5.3 orders of ₹790) and occasional users. Students and families are worth
**almost exactly the same per month — ₹4,196 against ₹4,178** — by completely
opposite routes. A "top customers" list sorted by spend would mix them and treat them
identically, but free delivery is worth a lot to one and nothing to the other

Five animations, 19 slides, 12 practice questions in four parts, 130 verified assertions.

> **Note on the slide files.** The PowerPoint carries the five animations as looping GIFs —
> open it in slideshow mode to see them move. The PDF cannot animate, so each one appears
> there as a three-panel strip.

📁 [`Day-43-K-Means-Clustering`](Day-43-K-Means-Clustering)

| File | |
|---|---|
| [Slides (PDF)](Day-43-K-Means-Clustering/Day43_Finding_Groups.pdf) · [PowerPoint — animated](Day-43-K-Means-Clustering/Day43_Finding_Groups.pptx) | |
| Teaching notebook | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-43-K-Means-Clustering/Day43_Teaching_Notebook.ipynb) |
| Practice questions | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-43-K-Means-Clustering/Day43_Practice_Questions.ipynb) |
| Practice solutions | *posted after the session* |

---



### Day 44 — Trees and Density

Hierarchical clustering and DBSCAN: groups inferred from merge structure or dense regions, with noise handled explicitly.

📁 [`Day-44-Trees-and-Density`](Day-44-Trees-and-Density)

| File | |
|---|---|
| [Slides (PDF)](Day-44-Trees-and-Density/Day44_Trees_and_Density.pdf) · [PowerPoint](Day-44-Trees-and-Density/Day44_Trees_and_Density.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-44-Trees-and-Density/Day44_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-44-Trees-and-Density/Day44_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-44-Trees-and-Density/Day44_Practice_Solutions.ipynb) |

---

### Day 45 — Too Many Columns

Principal Component Analysis: finding directions of greatest variance, scaling before PCA, choosing components and understanding lost information.

📁 [`Day-45-Too-Many-Columns`](Day-45-Too-Many-Columns)

| File | |
|---|---|
| [Slides (PDF)](Day-45-Too-Many-Columns/Day45_Too_Many_Columns.pdf) · [PowerPoint](Day-45-Too-Many-Columns/Day45_Too_Many_Columns.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-45-Too-Many-Columns/Day45_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-45-Too-Many-Columns/Day45_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-45-Too-Many-Columns/Day45_Practice_Solutions.ipynb) |

---

## Module 4 — Deep Learning and Natural Language Processing

### Day 46 — Deep Learning Begins: One Neuron and the Perceptron

An introduction for first-year students: where neural networks fit, the structure of an artificial neuron, inputs and weights, the bias, weighted sum, step activation, and a hand-worked binary prediction. The 22-slide deck includes a generated cover illustration, editable diagrams, a three-step calculation reveal, and fade transitions. The PDF contains static versions of all slides. A decision-boundary diagram and XOR show the limit of a single perceptron. Activation and loss functions follow in Day 47.

📁 [`Day-46-Deep-Learning-Perceptron`](Day-46-Deep-Learning-Perceptron)

| File | |
|---|---|
| [Slides (PDF)](Day-46-Deep-Learning-Perceptron/Day46_Deep_Learning_Perceptron.pdf) · [PowerPoint with transitions](Day-46-Deep-Learning-Perceptron/Day46_Deep_Learning_Perceptron.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-46-Deep-Learning-Perceptron/Day46_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-46-Deep-Learning-Perceptron/Day46_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-46-Deep-Learning-Perceptron/Day46_Practice_Solutions.ipynb) — share after class |

---

### Day 47 — Activation and Loss Functions

What happens after a neuron's weighted score: step, sigmoid, tanh, ReLU, Leaky ReLU, and softmax. Then how training measures mistakes with MSE, MAE, binary cross entropy, and multiclass cross entropy. The 27-slide deck uses editable plots, a worked prediction, staged reveals, and fade transitions. The teaching notebook provides live NumPy examples; separate practice and solution notebooks contain 12 questions.

📁 [`Day-47-Activation-and-Loss-Functions`](Day-47-Activation-and-Loss-Functions)

| File | |
|---|---|
| [Slides (PDF)](Day-47-Activation-and-Loss-Functions/Day47_Activation_and_Loss_Functions.pdf) · [PowerPoint with transitions](Day-47-Activation-and-Loss-Functions/Day47_Activation_and_Loss_Functions.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-47-Activation-and-Loss-Functions/Day47_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-47-Activation-and-Loss-Functions/Day47_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-47-Activation-and-Loss-Functions/Day47_Practice_Solutions.ipynb) — share after class |

---

### Day 48 — Forward Propagation, Backpropagation and Gradient Descent

One complete training step in a two-input, two-hidden-unit binary classifier. The 54-slide lesson pairs formulas with staged network diagrams: highlighted paths carry input values through hidden neurons to the prediction and loss, then carry gradients back along the connections. It derives output and hidden gradients with the chain rule, updates every parameter, and verifies that the example's loss falls. It also covers minibatches, vectorized shapes, learning rate, vanishing and exploding gradients, autodiff, and numerical gradient checking. The NumPy teaching notebook runs the calculation and trains a tiny classifier; separate practice and solution notebooks contain 12 questions.

📁 [`Day-48-Forward-Propagation-Backpropagation-Gradient-Descent`](Day-48-Forward-Propagation-Backpropagation-Gradient-Descent)

| File | |
|---|---|
| [Slides (PDF)](Day-48-Forward-Propagation-Backpropagation-Gradient-Descent/Day48_Forward_Propagation_Backpropagation_Gradient_Descent.pdf) · [PowerPoint with transitions](Day-48-Forward-Propagation-Backpropagation-Gradient-Descent/Day48_Forward_Propagation_Backpropagation_Gradient_Descent.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-48-Forward-Propagation-Backpropagation-Gradient-Descent/Day48_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-48-Forward-Propagation-Backpropagation-Gradient-Descent/Day48_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-48-Forward-Propagation-Backpropagation-Gradient-Descent/Day48_Practice_Solutions.ipynb) — share after class |

---

### Day 49 — Building a Neural Network with PyTorch

Turn Day 48's forward, loss, backward, and update equations into a real classifier. The 42-slide deck uses a two-moons dataset, a 2 → 16 → 16 → 1 architecture diagram, shape maps, staged signal paths, code panels, and a short Keras/TensorFlow translation. The teaching notebook generates its own data, trains with PyTorch, checks held-out predictions, plots the learned boundary, and shows in-memory save/load. Separate practice and solution notebooks contain 12 tasks.

📁 [`Day-49-Building-a-Neural-Network-with-PyTorch`](Day-49-Building-a-Neural-Network-with-PyTorch)

| File | |
|---|---|
| [Slides (PDF)](Day-49-Building-a-Neural-Network-with-PyTorch/Day49_Building_a_Neural_Network_with_PyTorch.pdf) · [PowerPoint with transitions](Day-49-Building-a-Neural-Network-with-PyTorch/Day49_Building_a_Neural_Network_with_PyTorch.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-49-Building-a-Neural-Network-with-PyTorch/Day49_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-49-Building-a-Neural-Network-with-PyTorch/Day49_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-49-Building-a-Neural-Network-with-PyTorch/Day49_Practice_Solutions.ipynb) — share after class |

---

### Day 50 — Optimizers and Learning Rate Scheduling

Follow each parameter update from the gradient to the new weights. The 41-slide deck pairs formulas with contour paths, update diagrams, schedule curves, and the correct PyTorch training-loop order. It covers SGD, momentum, Adam, AdamW, constant/step/cosine/plateau/one-cycle schedules, numerical examples, diagnostics, and checkpoint state. The teaching notebook compares optimizers and schedules on the Day 49 two-moons classifier; separate practice and solution notebooks contain 12 tasks.

📁 [`Day-50-Optimizers-and-Learning-Rate-Scheduling`](Day-50-Optimizers-and-Learning-Rate-Scheduling)

| File | |
|---|---|
| [Slides (PDF)](Day-50-Optimizers-and-Learning-Rate-Scheduling/Day50_Optimizers_and_Learning_Rate_Scheduling.pdf) · [PowerPoint with transitions](Day-50-Optimizers-and-Learning-Rate-Scheduling/Day50_Optimizers_and_Learning_Rate_Scheduling.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-50-Optimizers-and-Learning-Rate-Scheduling/Day50_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-50-Optimizers-and-Learning-Rate-Scheduling/Day50_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-50-Optimizers-and-Learning-Rate-Scheduling/Day50_Practice_Solutions.ipynb) — share after class |

---

### Day 51 — Dropout and Batch Normalization

The 35-slide visual lesson follows a dropout mask and a complete batch normalization calculation from input to output, with formulas, diagrams, train/eval behavior, running statistics, practical PyTorch blocks, and a fair comparison workflow. The teaching notebook uses the two-moons classifier from Days 49–50 to compare baseline, dropout, batch normalization, and both. Separate practice and solution notebooks cover 12 tasks. Planned for the next class on Monday, November 30.

📁 [`Day-51-Dropout-and-Batch-Normalization`](Day-51-Dropout-and-Batch-Normalization)

| File | |
|---|---|
| [Slides (PDF)](Day-51-Dropout-and-Batch-Normalization/Day51_Dropout_and_Batch_Normalization.pdf) · [PowerPoint with transitions](Day-51-Dropout-and-Batch-Normalization/Day51_Dropout_and_Batch_Normalization.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-51-Dropout-and-Batch-Normalization/Day51_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-51-Dropout-and-Batch-Normalization/Day51_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-51-Dropout-and-Batch-Normalization/Day51_Practice_Solutions.ipynb) — share after class |

---

### Day 52 — Early Stopping and Callbacks

The 30-slide lesson traces validation loss, a six-epoch patience calculation, best-weight restoration, and the different jobs of EarlyStopping, ModelCheckpoint, and ReduceLROnPlateau. It includes Keras and PyTorch workflows and explains why two callbacks may select different epochs when their improvement thresholds differ. The teaching notebook extends the two-moons classifier with a train/validation/test split and a monitored PyTorch loop. Separate notebooks provide 12 practice tasks and worked solutions.

📁 [`Day-52-Early-Stopping-and-Callbacks`](Day-52-Early-Stopping-and-Callbacks)

| File | |
|---|---|
| [Slides (PDF)](Day-52-Early-Stopping-and-Callbacks/Day52_Early_Stopping_and_Callbacks.pdf) · [PowerPoint with transitions](Day-52-Early-Stopping-and-Callbacks/Day52_Early_Stopping_and_Callbacks.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-52-Early-Stopping-and-Callbacks/Day52_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-52-Early-Stopping-and-Callbacks/Day52_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-52-Early-Stopping-and-Callbacks/Day52_Practice_Solutions.ipynb) — share after class |

---

### Day 53 — Convolution and Pooling Operations

The 52-slide visual lesson begins with individual pixel squares, 0–255 grayscale values, RGB channels, and image tensor layouts. It explains stride, padding, feature maps, filter parameters, max and average pooling, and a complete CNN shape trace. An end-of-lesson slide-by-slide animation follows the same kernel through all nine input windows, showing each calculation and filling the matching output cell. Editable diagrams and image feature maps accompany the formulas. The teaching notebook reproduces the calculations with NumPy and PyTorch; separate notebooks provide 15 practice tasks and worked solutions.

📁 [`Day-53-Convolution-and-Pooling-Operations`](Day-53-Convolution-and-Pooling-Operations)

| File | |
|---|---|
| [Slides (PDF)](Day-53-Convolution-and-Pooling-Operations/Day53_Convolution_and_Pooling_Operations.pdf) · [PowerPoint with transitions](Day-53-Convolution-and-Pooling-Operations/Day53_Convolution_and_Pooling_Operations.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-53-Convolution-and-Pooling-Operations/Day53_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-53-Convolution-and-Pooling-Operations/Day53_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-53-Convolution-and-Pooling-Operations/Day53_Practice_Solutions.ipynb) — share after class |

---

### Day 54 — CNN Architectures: LeNet, VGG, ResNet

The 40-slide visual lesson follows complete tensor shapes through LeNet-5, VGG-16, and ResNet-34. Pixel grids, actual responses from fixed illustrative filters, image feature maps, and stacked channel diagrams accompany worked calculations. Students multiply a 5 × 5 LeNet patch by its filter weights, calculate average pooling and layer sizes, then see how two 3 × 3 VGG filters cover a 5 × 5 region and calculate block sizes and parameters. A ResNet example derives residual values from two teaching convolutions before a three-slide replay adds feature maps and applies ReLU. It also calculates a 1 × 1 projection, stem sizes, global averages and a final score. The teaching notebook reproduces the calculations, runs a simplified LeNet and residual block, and inspects full VGG-16 and ResNet-34 shapes. Practice and worked solution notebooks cover 23 tasks. Original LeNet subsampling, partial C3 connections, and Gaussian output remain distinct from the classroom PyTorch version.

📁 [`Day-54-CNN-Architectures-LeNet-VGG-ResNet`](Day-54-CNN-Architectures-LeNet-VGG-ResNet)

| File | |
|---|---|
| [Slides (PDF)](Day-54-CNN-Architectures-LeNet-VGG-ResNet/Day54_CNN_Architectures_LeNet_VGG_ResNet.pdf) · [PowerPoint with transitions](Day-54-CNN-Architectures-LeNet-VGG-ResNet/Day54_CNN_Architectures_LeNet_VGG_ResNet.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-54-CNN-Architectures-LeNet-VGG-ResNet/Day54_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-54-CNN-Architectures-LeNet-VGG-ResNet/Day54_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-54-CNN-Architectures-LeNet-VGG-ResNet/Day54_Practice_Solutions.ipynb) — share after class |

---


### Day 55 — Building a CNN for Image Classification

The 40-slide lesson uses actual photos from the filtered Cats and Dogs dataset to show labels, pixel values, resizing, batching and training-only augmentation. Worked diagrams trace a filter over a grid, follow the image through three CNN blocks, calculate convolution parameters, global averages, logits and binary loss, then explain validation, early stopping and held-out evaluation. Illustrative calculations are labeled; the deck does not claim a training result. The PyTorch teaching notebook downloads the dataset, shows the photos before and after preprocessing, makes a stratified 1,600/400 training/validation split, trains a CNN from scratch, plots measured curves, evaluates the separate 1,000-photo test set, displays predictions and errors, and visualizes learned feature maps. Practice questions and worked solutions cover 15 tasks, including three PyTorch coding exercises.

📁 [`Day-55-Building-a-CNN-for-Image-Classification`](Day-55-Building-a-CNN-for-Image-Classification)

| File | |
|---|---|
| [Slides (PDF)](Day-55-Building-a-CNN-for-Image-Classification/Day55_Building_a_CNN_for_Image_Classification.pdf) · [PowerPoint with transitions](Day-55-Building-a-CNN-for-Image-Classification/Day55_Building_a_CNN_for_Image_Classification.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-55-Building-a-CNN-for-Image-Classification/Day55_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-55-Building-a-CNN-for-Image-Classification/Day55_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-55-Building-a-CNN-for-Image-Classification/Day55_Practice_Solutions.ipynb) — share after class |

---

### Day 56 — RNN Basics and the Vanishing Gradient Problem

The 40-slide visual lesson unfolds one recurrent cell into a sequence, advances the hidden state one word at a time, and works through a three-step tanh calculation with actual values. A second sequence of slides traces gradients backward through time. Chain-rule products, a measured 0.5-per-link decay, tanh saturation, exploding gradients and clipping explain why distant inputs can be hard to learn. The teaching notebook reproduces the state diagram, checks a manual RNN against PyTorch, trains a short synthetic sequence classifier, and uses autograd to verify gradient decay. Practice and worked solutions contain 14 questions.

📁 [`Day-56-RNN-Basics-and-Vanishing-Gradients`](Day-56-RNN-Basics-and-Vanishing-Gradients)

| File | |
|---|---|
| [Slides (PDF)](Day-56-RNN-Basics-and-Vanishing-Gradients/Day56_RNN_Basics_and_Vanishing_Gradients.pdf) · [PowerPoint with step-by-step transitions](Day-56-RNN-Basics-and-Vanishing-Gradients/Day56_RNN_Basics_and_Vanishing_Gradients.pptx) | |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-56-RNN-Basics-and-Vanishing-Gradients/Day56_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-56-RNN-Basics-and-Vanishing-Gradients/Day56_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-56-RNN-Basics-and-Vanishing-Gradients/Day56_Practice_Solutions.ipynb) — share after class |

---

### Day 57 — LSTM and GRU Architectures

The 40-slide lesson builds each gate from the previous RNN lesson. Original diagrams trace the LSTM cell state and hidden state, then show forget, input, candidate and output operations one step at a time. A scalar example calculates 0.8 of prior cell memory through to a new cell value of 0.5 and hidden output of about 0.2773. The GRU section separately traces reset, candidate and update paths to a new hidden state of 0.5, using PyTorch's update-gate convention. Equations are rendered clearly beside the diagrams, with parameter counts, tensor shapes and implementation examples. The teaching notebook uses a small generated sequence dataset to show the direct PyTorch workflow: inspect data, build an LSTM, train, test, and swap in a GRU. The practice notebook and solutions repeat that simple workflow without gate arithmetic.

📁 [`Day-57-LSTM-and-GRU-Architectures`](Day-57-LSTM-and-GRU-Architectures)

| File | Link |
|---|---|
| PowerPoint with step-by-step reveals | [Download PPTX](Day-57-LSTM-and-GRU-Architectures/Day57_LSTM_and_GRU_Architectures.pptx) |
| Compressed slides | [Download PDF](Day-57-LSTM-and-GRU-Architectures/Day57_LSTM_and_GRU_Architectures.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-57-LSTM-and-GRU-Architectures/Day57_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-57-LSTM-and-GRU-Architectures/Day57_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-57-LSTM-and-GRU-Architectures/Day57_Practice_Solutions.ipynb) — share after class |

---

### Day 58 — Tokenization, Stemming and Lemmatization

The 34-slide lesson starts with characters and token boundaries, then reveals each step of tokenizing a sentence. Editable diagrams compare word, character and illustrative subword tokens; trace suffix changes such as `studies → studi`; and show why grammatical role changes the lemma of `saw`. A complete sentence maps each original token to its lemma. The teaching and practice notebooks use NLTK directly on a small text dataset, with short worked solutions.

📁 [`Day-58-Tokenization-Stemming-and-Lemmatization`](Day-58-Tokenization-Stemming-and-Lemmatization)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-58-Tokenization-Stemming-and-Lemmatization/Day58_Tokenization_Stemming_and_Lemmatization.pptx) |
| Compressed slides | [Download PDF](Day-58-Tokenization-Stemming-and-Lemmatization/Day58_Tokenization_Stemming_and_Lemmatization.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-58-Tokenization-Stemming-and-Lemmatization/Day58_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-58-Tokenization-Stemming-and-Lemmatization/Day58_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-58-Tokenization-Stemming-and-Lemmatization/Day58_Practice_Solutions.ipynb) — share after class |

---

### Day 59 — Stopword Removal and Text Cleaning

The 31-slide lesson follows a messy review through HTML extraction, whitespace and case normalization, tokenization, and optional stopword filtering. Editable diagrams show exactly what each step changes. Examples explain why negation, prices, question words and punctuation can matter, and why a reviewed stopword list is safer than blind removal. The teaching notebook uses only Python's standard library on a small review dataset. Practice and solutions repeat the cleaning workflow with printed intermediate outputs.

📁 [`Day-59-Stopword-Removal-and-Text-Cleaning`](Day-59-Stopword-Removal-and-Text-Cleaning)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-59-Stopword-Removal-and-Text-Cleaning/Day59_Stopword_Removal_and_Text_Cleaning.pptx) |
| Compressed slides | [Download PDF](Day-59-Stopword-Removal-and-Text-Cleaning/Day59_Stopword_Removal_and_Text_Cleaning.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-59-Stopword-Removal-and-Text-Cleaning/Day59_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-59-Stopword-Removal-and-Text-Cleaning/Day59_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-59-Stopword-Removal-and-Text-Cleaning/Day59_Practice_Solutions.ipynb) — share after class |

---

### Day 60 — Bag of Words and TF-IDF

The 34-slide lesson uses three short documents and a fixed six-word vocabulary. Editable matrices reveal every Bag of Words count and document frequency. The TF-IDF section follows scikit-learn's smoothed IDF formula and L2 normalization, calculating the D1 row from individual weights through its row length. A query example uses the fitted vocabulary, while comparison slides explain sparse entries, lost word order and train/test leakage. The teaching and practice notebooks use `CountVectorizer` and `TfidfVectorizer` directly on the same corpus, with runnable worked solutions.

📁 [`Day-60-Bag-of-Words-and-TF-IDF`](Day-60-Bag-of-Words-and-TF-IDF)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-60-Bag-of-Words-and-TF-IDF/Day60_Bag_of_Words_and_TF_IDF.pptx) |
| Compressed slides | [Download PDF](Day-60-Bag-of-Words-and-TF-IDF/Day60_Bag_of_Words_and_TF_IDF.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-60-Bag-of-Words-and-TF-IDF/Day60_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-60-Bag-of-Words-and-TF-IDF/Day60_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-60-Bag-of-Words-and-TF-IDF/Day60_Practice_Solutions.ipynb) — share after class |

---

### Day 61 — Word2Vec and GloVe Embeddings

The 36-slide lesson uses one three-sentence corpus to reveal Word2Vec's sliding context window, directed skip-gram pairs, vector lookup, dot products, softmax, negative sampling and CBOW. The GloVe section builds the exact co-occurrence matrix sentence by sentence, then connects a count to its log target and weighted objective. Editable diagrams and speaker notes support first-time learners. The notebooks train a small Word2Vec model with Gensim and optionally load pretrained GloVe vectors; practice and solutions use the same corpus.

📁 [Day-61-Word2Vec-and-GloVe-Embeddings](Day-61-Word2Vec-and-GloVe-Embeddings)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-61-Word2Vec-and-GloVe-Embeddings/Day61_Word2Vec_and_GloVe_Embeddings.pptx) |
| Compressed slides | [Download PDF](Day-61-Word2Vec-and-GloVe-Embeddings/Day61_Word2Vec_and_GloVe_Embeddings.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-61-Word2Vec-and-GloVe-Embeddings/Day61_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-61-Word2Vec-and-GloVe-Embeddings/Day61_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-61-Word2Vec-and-GloVe-Embeddings/Day61_Practice_Solutions.ipynb) — share after class |

---

### Day 62 — ML-Based Sentiment Classification

A 39-slide visual project lesson follows real movie reviews from labels and a stratified train/validation/test split through tokenization, negation-aware stopword removal, lemmatization, Bag of Words, TF-IDF and mean Word2Vec or pretrained GloVe features. Editable diagrams show the words, matrices and worked TF-IDF weights. The teaching notebook downloads Cornell's 2,000-review polarity corpus through NLTK, fits a logistic-regression classifier for each representation, selects on validation F1, then reports the held-out test result once. GloVe is optional if its first-use download is unavailable. Practice and worked solutions reuse the same project.

📁 [Day-62-ML-Based-Sentiment-Classification](Day-62-ML-Based-Sentiment-Classification)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-62-ML-Based-Sentiment-Classification/Day62_ML_Based_Sentiment_Classification.pptx) |
| Compressed slides | [Download PDF](Day-62-ML-Based-Sentiment-Classification/Day62_ML_Based_Sentiment_Classification.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-62-ML-Based-Sentiment-Classification/Day62_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-62-ML-Based-Sentiment-Classification/Day62_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-62-ML-Based-Sentiment-Classification/Day62_Practice_Solutions.ipynb) — share after class |

---

### Day 63 — RNN and LSTM for Text Classification

The 39-slide lesson continues the same 2,000 real movie reviews and 1,200/400/400 split from Day 62. Editable diagrams trace token order, a train-only vocabulary, IDs, padding, frozen 50-dimensional GloVe vectors, the RNN recurrence step by step, LSTM cell-state arithmetic, masked pooling, logits, training, validation and one final test report. The teaching notebook trains comparable PyTorch RNN and LSTM classifiers, selects each best checkpoint by validation macro-F1, and prints a confusion matrix, real mistakes and fresh predictions. The first run downloads the movie reviews and GloVe vectors. Practice and worked solutions use the same dataset.

📁 [Day-63-RNN-LSTM-Text-Classification](Day-63-RNN-LSTM-Text-Classification)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-63-RNN-LSTM-Text-Classification/Day63_RNN_LSTM_Text_Classification.pptx) |
| Compressed slides | [Download PDF](Day-63-RNN-LSTM-Text-Classification/Day63_RNN_LSTM_Text_Classification.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-63-RNN-LSTM-Text-Classification/Day63_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-63-RNN-LSTM-Text-Classification/Day63_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-63-RNN-LSTM-Text-Classification/Day63_Practice_Solutions.ipynb) — share after class |

---

### Day 64 — Attention Mechanism

The 39-slide lesson builds attention from a query comparing with three keys. A slide-by-slide numeric example shows dot products, scaling, softmax, weighted values and the final context vector. Editable matrices then calculate every row of self attention before introducing causal masks, padding masks and multiple heads. The CPU-only teaching notebook reproduces the arithmetic in PyTorch, plots the weights, and inspects a two-head layer. Practice and solutions cover the same calculation. The example vectors are illustrative rather than trained sentiment features.

📁 [Day-64-Attention-Mechanism](Day-64-Attention-Mechanism)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-64-Attention-Mechanism/Day64_Attention_Mechanism.pptx) |
| Compressed slides | [Download PDF](Day-64-Attention-Mechanism/Day64_Attention_Mechanism.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-64-Attention-Mechanism/Day64_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-64-Attention-Mechanism/Day64_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-64-Attention-Mechanism/Day64_Practice_Solutions.ipynb) — share after class |

---

### Day 65 — Transformer Architecture Overview

The 40-slide lesson redraws the full encoder–decoder Transformer with editable diagrams, then follows source tokens through embeddings, positions, multihead self attention, residual normalization and Feed Forward layers. The decoder walkthrough shows shifted targets, the causal mask, cross attention to encoder memory, output scores and four successive generation steps. The CPU-only PyTorch teaching notebook trains a small one-layer encoder–decoder model on a synthetic digit-copy task, prints tensor shapes and masks, compares teacher-forced token accuracy with complete greedy generation, and explains that this toy result is not a translation benchmark. Practice questions and worked solutions use the same example.

📁 [Day-65-Transformer-Architecture-Overview](Day-65-Transformer-Architecture-Overview)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-65-Transformer-Architecture-Overview/Day65_Transformer_Architecture_Overview.pptx) |
| Compressed slides | [Download PDF](Day-65-Transformer-Architecture-Overview/Day65_Transformer_Architecture_Overview.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-65-Transformer-Architecture-Overview/Day65_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-65-Transformer-Architecture-Overview/Day65_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-65-Transformer-Architecture-Overview/Day65_Practice_Solutions.ipynb) — share after class |

---

### Day 66 — BERT Basics via Hugging Face

The 39-slide lesson shows BERT as a bidirectional Transformer encoder with a large editable architecture diagram. Visual walkthroughs cover WordPiece, `[CLS]` and `[SEP]`, token/position/segment embeddings, attention and padding masks, the 12-layer base encoder, classification head, pretraining and fine-tuning. The teaching notebook uses Hugging Face to fine-tune `bert-base-cased` on a small subset of the real Stanford IMDb movie-review dataset. It keeps the official test partition separate, selects the best checkpoint by validation F1, evaluates held-out reviews, inspects errors, predicts new reviews and saves model plus tokenizer. A read token can be supplied securely through Colab Secrets; the public dataset and checkpoint also work without a token. Use a GPU in Colab; first run downloads the dataset and model. Practice and solutions follow the same workflow.

📁 [Day-66-BERT-Basics-via-Hugging-Face](Day-66-BERT-Basics-via-Hugging-Face)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-66-BERT-Basics-via-Hugging-Face/Day66_BERT_Basics_via_Hugging_Face.pptx) |
| Compressed slides | [Download PDF](Day-66-BERT-Basics-via-Hugging-Face/Day66_BERT_Basics_via_Hugging_Face.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-66-BERT-Basics-via-Hugging-Face/Day66_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-66-BERT-Basics-via-Hugging-Face/Day66_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-66-BERT-Basics-via-Hugging-Face/Day66_Practice_Solutions.ipynb) — share after class |

---

### Day 67 — Named Entity Recognition and POS Tagging

The 38-slide lesson uses editable diagrams to label the same sentence by grammatical role and named entity. Students move from tokens and coarse/fine POS tags to entity boundaries, BIO tagging, adjacent entities, character offsets and exact-span evaluation. The teaching notebook uses spaCy's trained English pipeline for POS and NER, visualizes spans, and compares with a public Hugging Face BERT NER pipeline. It evaluates three tiny hand-labelled examples to demonstrate the calculation, not to claim benchmark performance. The notebooks download pretrained models on first run; no Hugging Face token or training is required. Practice and solutions include five short annotation and inspection tasks.

📁 [Day-67-Named-Entity-Recognition-and-POS-Tagging](Day-67-Named-Entity-Recognition-and-POS-Tagging)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-67-Named-Entity-Recognition-and-POS-Tagging/Day67_Named_Entity_Recognition_and_POS_Tagging.pptx) |
| Compressed slides | [Download PDF](Day-67-Named-Entity-Recognition-and-POS-Tagging/Day67_Named_Entity_Recognition_and_POS_Tagging.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-67-Named-Entity-Recognition-and-POS-Tagging/Day67_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-67-Named-Entity-Recognition-and-POS-Tagging/Day67_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-67-Named-Entity-Recognition-and-POS-Tagging/Day67_Practice_Solutions.ipynb) — share after class |

---

### Day 68 — What is GenAI and LLMs? Encoder-decoder and self-attention recap

The 38-slide visual lesson starts with tokens and next-token probabilities, animates generation by adding one token per slide, then compares encoder-only, encoder-decoder and decoder-only Transformer layouts. A four-step translation walkthrough shows source memory, causal target masking and cross-attention. Query, key and value diagrams lead into the scaled dot-product formula and a two-key numerical example. The teaching notebook inspects actual token scores and generation with public DistilGPT2, computes toy attention and masks with NumPy, and runs public FLAN-T5-small for an encoder-decoder text-to-text demonstration. These small pretrained models may produce imperfect outputs; the notebook does not claim to train or benchmark them. First run downloads both checkpoints. Five practice tasks and solutions reinforce the workflow.

📁 [Day-68-GenAI-LLMs-Encoder-Decoder-and-Self-Attention](Day-68-GenAI-LLMs-Encoder-Decoder-and-Self-Attention)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-68-GenAI-LLMs-Encoder-Decoder-and-Self-Attention/Day68_GenAI_LLMs_Encoder_Decoder_and_Self_Attention.pptx) |
| Compressed slides | [Download PDF](Day-68-GenAI-LLMs-Encoder-Decoder-and-Self-Attention/Day68_GenAI_LLMs_Encoder_Decoder_and_Self_Attention.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-68-GenAI-LLMs-Encoder-Decoder-and-Self-Attention/Day68_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-68-GenAI-LLMs-Encoder-Decoder-and-Self-Attention/Day68_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-68-GenAI-LLMs-Encoder-Decoder-and-Self-Attention/Day68_Practice_Solutions.ipynb) — share after class |

---

### Day 69 — Prompt Design Fundamentals, Few-shot and Chain-of-thought

The 38-slide lesson improves one vague support-note prompt in four visible stages: task, source context, constraints and JSON output. It then explains zero-shot, one-shot and few-shot classification with held-out tickets, followed by a worked arithmetic example, an independent check and a few-shot worked-solution prompt. The teaching notebook uses the Groq Python SDK with a key entered through hidden input at runtime. It compares actual responses from one model with low temperature, validates JSON and exact labels, and checks the arithmetic in Python. The model output is not prefilled and improvement is not guaranteed. The notebook makes about eleven calls on first run and caches unchanged requests in memory; practice and solutions include four tasks. First run requires your own Groq key.

📁 [Day-69-Prompt-Design-Few-Shot-and-Chain-of-Thought](Day-69-Prompt-Design-Few-Shot-and-Chain-of-Thought)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-69-Prompt-Design-Few-Shot-and-Chain-of-Thought/Day69_Prompt_Design_Few_Shot_and_Chain_of_Thought.pptx) |
| Compressed slides | [Download PDF](Day-69-Prompt-Design-Few-Shot-and-Chain-of-Thought/Day69_Prompt_Design_Few_Shot_and_Chain_of_Thought.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-69-Prompt-Design-Few-Shot-and-Chain-of-Thought/Day69_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-69-Prompt-Design-Few-Shot-and-Chain-of-Thought/Day69_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-69-Prompt-Design-Few-Shot-and-Chain-of-Thought/Day69_Practice_Solutions.ipynb) — share after class |

---


### Day 70 — Working with LLM APIs using Groq

The 38-slide lesson explains the request/response lifecycle, API authentication, model discovery, generation settings, token usage, latency, conversation history, streaming, JSON validation and API error handling. Students use their own Groq API key through hidden runtime input; a separate OpenAI or Claude key is not needed. The teaching notebook prefers the Groq-hosted `openai/gpt-oss-20b` model when available, then selects a supported alternative from the models accessible to the key. It uses seven normal chat requests and finishes with a small campus helpdesk assistant. Free-tier access is subject to the account's actual model permissions and quotas. The practice and solutions notebooks include four tasks.

📁 [Day-70-Working-with-LLM-APIs-Groq](Day-70-Working-with-LLM-APIs-Groq)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-70-Working-with-LLM-APIs-Groq/Day70_Working_with_LLM_APIs_Groq.pptx) |
| Compressed slides | [Download PDF](Day-70-Working-with-LLM-APIs-Groq/Day70_Working_with_LLM_APIs_Groq.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-70-Working-with-LLM-APIs-Groq/Day70_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-70-Working-with-LLM-APIs-Groq/Day70_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-70-Working-with-LLM-APIs-Groq/Day70_Practice_Solutions.ipynb) — share after class |

---

### Day 71 — RAG Basics, Vector Databases and Embeddings

The 39-slide lesson follows a fictional campus handbook from documents to overlapping chunks, 384-dimensional MiniLM sentence embeddings, cosine similarity, top-k retrieval, ChromaDB search, metadata filtering and a grounded answer with citations. Students compare exact NumPy search with a real local Chroma collection and evaluate Hit@1 and Hit@3 on six labeled questions. The notebook then builds an augmented prompt and optionally compares an answer without retrieval with a Groq-generated answer using the retrieved passages, including a question whose answer is missing from the handbook. All embedding and retrieval exercises run without an API key or GPU; the optional generation exercises require a Groq key and available quota. The practice and solutions notebooks include four tasks.

📁 [Day-71-RAG-Vector-Databases-and-Embeddings](Day-71-RAG-Vector-Databases-and-Embeddings)

| File | Link |
|---|---|
| PowerPoint | [Download PPTX](Day-71-RAG-Vector-Databases-and-Embeddings/Day71_RAG_Vector_Databases_and_Embeddings.pptx) |
| Compressed slides | [Download PDF](Day-71-RAG-Vector-Databases-and-Embeddings/Day71_RAG_Vector_Databases_and_Embeddings.pdf) |
| Teaching notebook | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-71-RAG-Vector-Databases-and-Embeddings/Day71_Teaching_Notebook.ipynb) |
| Practice questions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-71-RAG-Vector-Databases-and-Embeddings/Day71_Practice_Questions.ipynb) |
| Practice solutions | [Open in Colab](https://colab.research.google.com/github/Chava-Sai/Artificial-Intelligence-Course/blob/main/Day-71-RAG-Vector-Databases-and-Embeddings/Day71_Practice_Solutions.ipynb) — share after class |

---

## Working with the notebooks

**Open in Colab** — click any badge above. Colab loads the notebook straight from this
repository; Colab downloads any datasets needed by that lesson.

**Save your own copy before you start working.** In Colab: `File → Save a copy in Drive`.
Otherwise your edits are lost when the tab closes.

**Run every cell yourself.** Reading a notebook teaches you far less than running it,
changing a value, breaking a line on purpose and reading the error. The teaching notebooks
are written to be edited.

---

## Homework set so far

**Day 1** — rebuild the result calculator using `input()` with `try` / `except` ·
write a tip calculator (bill, tip %, people → per-person amount)

**Day 2** — extend the guessing game with a hot/cold hint · print a centred star pyramid
of height `n` · sum every third number from 1 to 100

**Day 3** — rewrite the guessing game using three functions · write
`is_valid_email(text)` returning `True` / `False` · add docstrings to everything

**Day 4** — write `remove_duplicates(items)` that keeps the original order · given two
lists, print the items in both, in either, and in only one · rotate a list by `n` positions
using slicing

**Day 5** — count how many times each letter appears in a sentence · invert a dictionary
so the values become keys · extend the gradebook with a `top_student()` function

**Day 6** — rewrite three loops from Days 2–5 as comprehensions · build `{word: length}`
for a sentence · find one comprehension that is worse than its loop, and explain why

**Day 7** — write a `Book` class with a `summary()` method and `__str__` · rewrite Day 5's
gradebook as a `Gradebook` class with `add_mark()` and `top_student()`

**Day 8** — build a `Shape` parent with `Circle` and `Square` children · extend Day 7's
`BankAccount` into a `SavingsAccount` that adds interest · find one place where inheritance
would be the wrong choice

**Day 9** — write a word-frequency counter that reads a text file · read a CSV and write
out only the rows that pass a filter · add `try`/`except` to every file function you have written

**Day 11** — add proper exception handling to your Day 9 CSV functions · write a custom
exception for one rule in your own code · split a notebook into a `helpers.py` module and import it

**Day 12** — rewrite Day 2's times table using `np.arange` and `reshape` · take a 5×4 array
and print each row's maximum without a loop · prove a slice is a view, then break the link with `.copy()`

**Day 13** — standardise a 10×4 random array and prove each column has mean 0 · build a
10×10 multiplication table with broadcasting and no loops · write down three shape pairs that
will **not** broadcast, and why

**Day 14** — write `describe()` for a 2-D array, reporting per column · find the outliers in
a dataset using the 1.5 × IQR rule · take a clean array, blank out three values, and compare
every summary before and after

**Day 15** — rebuild Day 9's CSV report in pandas and compare the line counts · create a
DataFrame of 5 things you own, with 4 columns of different types · run the five inspection
commands on any CSV you can find

**Day 16** — filter a dataset, then show `loc` and `iloc` disagreeing on the same number ·
write five questions about a CSV and answer each with one filter · set a meaningful index on a
dataset and look up three rows by name

**Day 17** — rewrite Day 15's loop-over-cities as a single `groupby` · build a report with
four named aggregations and an `assert` that the counts add up · use `transform` to find every
row above its own group's average

**Day 18** — take two CSVs and run all four joins, recording the row count of each ·
deliberately duplicate a key and watch the row count explode · rebuild Day 9's city lookup as
a merge instead of a dictionary

**Day 19** — take a messy CSV and write a cleaning pipeline that prints a receipt · fill one
column three different ways and compare the mean and std each time · find a dataset where
dropping the gaps biases the result, and say how

**Day 20** — find the outliers in a dataset by IQR and by z-score and explain any
disagreement · rebuild the 2×2 overview grid for a dataset of your own · take one chart and
improve it until a classmate reads it correctly

**Day 21** — complete Project B and submit the notebook: six labelled steps, an audit cell,
four or more labelled charts, and five written findings with caveats

**Day 23** — reproduce the n−1 simulation and try n = 3, 10 and 50 · find a real dataset
where the mean and median disagree, and explain why · run `honest_summary` on three columns
of your Day 21 project data

**Day 43** — finish `Day43_Practice_Questions.ipynb`, twelve questions in four parts:
running the loop, choosing k, breaking it, and using it · you write the four-line
algorithm yourself in Part A · Part B ends with **iris**, where the silhouette confidently
picks the wrong number of species · Part C shows an *unscaled* clustering scoring a
**better** silhouette than the correct one · Questions 3, 8, 11 and 12 are marked on the
**explanation**, and Q12 asks for one sentence a manager could act on

**Day 42** — finish `Day42_Practice_Questions.ipynb`, twelve questions in four parts:
counting and Bayes' rule, the naive assumption, smoothing and logs, and choosing a
flavour · a **new corpus of 24 product reviews**, so you cannot reuse the lecture
numbers · Questions 3, 7, 10 and 12 are marked mostly on the **explanation** · Q3 asks
you to describe where confusing `P(A|B)` with `P(B|A)` sends somebody badly wrong

**Day 41** — finish `Day41_Practice_Questions.ipynb`, twelve questions in four parts:
the street and the points that hold it open, the `C` knob, kernels and `gamma`, and
judgement · Questions 6, 8, 10, 11 and 12 are marked mostly on the **explanation**, so a
correct number with no reasoning earns little · pay particular attention to Q11, where the
faster model is not the one that scales

**Day 40** — take the dataset you used for Day 39 and fit a random forest beside your
tree · report both CV scores on the **same folds**, and repeat it enough times to say
whether any difference is real · run the stability test: refit both on a random 90% five
times and count how many rows change answer · check `oob_score_` against your CV score,
and say which you would report · then print `feature_importances_`, print
`permutation_importance` on held-out data beside it, and write down every column where
the two disagree

**Day 39** — take any classification dataset you have and fit a decision tree · print it
with `export_text` and write the rule it found in plain English, then say which parts of
it you believe · build the depth curve with `cross_validate(..., return_train_score=True)`
and find where the two lines start pulling apart · tune `max_depth` and
`min_samples_leaf` together with `GridSearchCV`, and report the CV score beside the
baseline · fit the same data with logistic regression and say, from the *shape* of your
boundary, which one should have won before you look at the numbers · finally, duplicate
one of your columns, refit, and watch what happens to its feature importance

**Day 38** — take any classification dataset you have and fit KNN twice, once with a
`StandardScaler` in the Pipeline and once without, and write down the two numbers · check
the standard deviation of each column first and predict which one will dominate the
distance · tune k with `GridSearchCV` over odd values, and plot the train and CV curves
together · compare against logistic regression and say, from the shape of your data, which
one *should* have won · then count your columns, and if there are more than about ten, say
what the curse of dimensionality means for your result

**Day 37** — take any classifier you have built and re-report it properly · print the
**confusion matrix** before any metric, and the **baseline** beside the accuracy · quote
precision and recall together, naming the cut-off they came from · sweep the cut-off from
0.05 to 0.90 and write down what changes · draw **both** the ROC and the precision-recall
curve, and say which one your class balance makes the honest one · then write down, in
money or in plain words, **what each of the two mistakes costs** — and pick the cut-off
from that, not from 0.5 · finally, if your problem has subgroups, compute recall
separately for each one and see whether your single number was telling the truth

**Day 36** — take any model you have already built in this course and re-measure it
honestly · report `.score()` on the rows it studied **and** on rows it never saw, and write
down the gap · replace your single `train_test_split` with 5-fold cross-validation and
report **mean ± standard deviation**, never the mean alone · put the baseline next to it
(what does guessing the majority class score?) · rebuild every preparation step inside a
`Pipeline` and confirm the score does not move — then say in one line *why* it did not ·
finally, sort your file by the target column, re-run `KFold(5)` with no `shuffle`, and
write down what happened

**Day 35** — find or build any dataset with a **yes/no** outcome · before fitting
anything, **count both classes** and write down the baseline you have to beat · fit it with
`stratify=y`, then write every coefficient as a sentence about **odds**, using `exp()` ·
report accuracy **next to that baseline**, and print the confusion matrix beside it · then
build the threshold table from 0.1 to 0.9 and write one paragraph naming what a false yes
costs and what a false no costs in **your** problem, and defend the cut-off you chose ·
finally, score one real row by hand, term by term, and check it against `predict_proba`

**Day 34** — take any dataset with at least three number columns and one word column ·
one-hot the word column and fit the lot · for **every** coefficient, write the sentence
including the clause *"holding the others constant"* · then refit with one column removed
and note which coefficients moved, and by how much · scale the columns and write down
which one actually matters most · finally, name one column that is **missing** from your
data and could be quietly doing the work of one that is there

**Day 33** — find any dataset with two number columns · **draw the scatter first** and
write one sentence saying whether a straight line is even the right shape · fit it, then
write the sentence *"one more unit of X is worth ___ of Y"* with the real units in it ·
report R² **next to a baseline** (what would guessing the average have cost?) · plot the
errors against the input and say whether you see a pattern · and write down your
minimum and maximum X, so you know where you are allowed to predict

**Day 32** — take any dataset you have and answer three questions in writing: which of
your models would care if you scaled it, and why · which single ratio or date part would
tell the model something it cannot currently express, and does it actually move the test
score when you add it · and for every column, would its value be known at the moment you
need the prediction? Flag the ones that would not

**Day 31** — find any table with at least one **word column** and one number you could
predict · write down what a sample is, what the features are and what the label is · name
the problem (supervised or unsupervised, regression or classification) · one-hot encode the
word column and report how many columns you ended up with, saying which you would group
into "OTHER" if it is more than about 15

**Day 30** — write a one-page test plan for a change you would actually make (unit, primary
metric, MDE, n per arm, end date) · find a published A/B result and work out what is missing
from the report · take a feature you believe works and name the smallest lift that would
justify building it

**Day 29** — run `correlate()` on three pairs of columns from your Day 21 project and
report all five numbers · find a news headline built on a correlation and work the
six-question checklist on it · take one correlation you believe is causal and name the
specific confounder you would need to rule out

**Day 28** — find a published claim with a p-value and work out what is missing from the
report · take any two groups in your Day 21 project and compare them properly, reporting all
five things · work out what power your comparison had

**Day 27** — run `clt_check` on every numeric column of your Day 21 project and say which ones
you could safely build an interval from · find a published ± figure and work out what n it
implies · take one skewed column and find the n its skew actually demands

**Day 26** — build a sampler for a distribution scipy does not have, using only
`rng.random()` · take any numeric column from your Day 21 project and test whether its leading
digits follow Benford · find one place in your own code where you assumed uniform without
checking

**Day 25** — write out all 16 outcomes of 4 coin flips and check they give `C(4,k)` · find
three situations at your own workplace or studies, one binomial and one Poisson, and say which
condition decided it · redo the staffing build with λ = 8

**Day 24** — run `normal_check` on every numeric column of your Day 21 project data and say
which are normal · find your own two-exam example and compute both z-scores · use `ppf` to
find the mark that would put a student in the top 5%

---

## Getting help

Bring questions to the start of the next session — the first five minutes are set aside
for exactly that. When you are stuck on an error, read the error message first: it names
the error type and the line, and that is usually enough.

---

*Materials prepared by Srinivasa Sai Chava · Boston University*
