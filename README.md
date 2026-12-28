# CENG 201 – Lab 9: Binary Trees & BST

## Student Information

- **Name:** SAFİYE ZEYNEP DEMİRYÜLEK
- **Student ID:** 240440010
- **Date:** 14/12/2026

## Project Structure

```text
CENG201_LAB9/
├── README.md
├── .gitignore
├── COMPLEXITY_NOTES.md
├── LAB9_Exercise1/
│   └── BinaryTreeOperations.java
└── LAB9_Exercise2/
    └── BinarySearchTree.java
```

## Requirements

- Java JDK (with `javac` and `java`) installed.
- Run each exercise from its own directory, or provide the source path to `javac`.

## Exercise 1 – Binary Tree Operations

Compile and run:

```bash
cd LAB9_Exercise1
javac BinaryTreeOperations.java
java BinaryTreeOperations
```

Sample input:

```text
7
50 30 70 20 40 60 80
```

Expected output after the input prompts:

```text
--Output--
--- Original Tree ---
Preorder: 50 30 20 40 70 60 80
Inorder: 20 30 40 50 60 70 80
Postorder: 20 40 30 60 80 70 50
Height: 2

--- Tree After Interchange ---
Preorder: 50 70 80 60 30 40 20
Inorder: 80 70 60 50 40 30 20
Postorder: 80 60 70 40 20 30 50
Height: 2
```

## Exercise 2 – BST Insertion and Deletion

Compile and run:

```bash
cd LAB9_Exercise2
javac BinarySearchTree.java
java BinarySearchTree
```

Sample input:

```text
8
50 30 70 20 40 60 80 65
20
60
70
```

Expected traversal values:

```text
Initial BST:
Inorder: 20 30 40 50 60 65 70 80
Preorder: 50 30 20 40 70 60 65 80

After deleting the leaf node:
Inorder: 30 40 50 60 65 70 80

After deleting the node with one child:
Inorder: 30 40 50 65 70 80

After deleting the node with two children:
Inorder: 30 40 50 65 80

Final BST:
Preorder: 50 30 40 80 65
```

## Git and GitHub Submission

Create an empty repository on GitHub named `CENG201_LAB9`. Do not initialize it with a README, license, or `.gitignore` because these files are already included here.

Run the following commands from the `CENG201_LAB9` root directory:

```bash
git init
git checkout -b lab9-trees-bst
git add LAB9_Exercise1/BinaryTreeOperations.java LAB9_Exercise2/BinarySearchTree.java
git commit -m "feat: implement binary tree operations and BST deletion"
git add README.md COMPLEXITY_NOTES.md .gitignore
git commit -m "docs: add lab 9 instructions and complexity analysis"
git remote add origin https://github.com/zeynepdemiryyy/CENG201_LAB9.git
git push -u origin lab9-trees-bst
```

If `origin` is already configured, update it instead of adding it again:

```bash
git remote set-url origin https://github.com/zeynepdemiryyy/CENG201_LAB9.git
```
