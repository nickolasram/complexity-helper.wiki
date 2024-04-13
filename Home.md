# Dev Map

![Complexity Helper Dev Map](https://github.com/nickolasram/complexity-helper/assets/91910852/7866cd9f-5e1b-4b4e-b46e-6147101eeab1)

# Styling Conventions:
## Class Naming Convention:
Follow BEM practices
## CSS File Structure:
* At the top of the file are the :root, *, and body rules
* Below that are all the typography rules
* Deliniate individual pages with comments such as

/* ==========

 Flashcard

========== */

* Deliniate bigger sections within each page with a comment such as 

/* ======Flashcard====== */

* If one rule is applied to multiple classes or types of items, place it before the rules for either individual class/item type.

e.g.

[rules for class 1, class 2]

[rules for class 1]

[rules for class 2]

* The same applies for classes that span across multiple pages