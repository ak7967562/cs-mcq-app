# CS MCQ App

Class 11 Computer Science MCQ Practice Web Application.


## Git Error Faced

While merging branches, the following error occurred:
refusing to add unrealistic history

###  Reason

This error happens when:
- Local repository and GitHub repository have different commit histories.
- Both were initialized separately.


## 🛠 Solution Steps

### 1 Fetch Remote Branch
git fetch origin

### 2Merge with Allow Unrelated Histories
git merge origin/main --allow-unrelated-histories

### 3 Resolve Merge Conflicts
Open conflicted files and remove conflict markers:

### 3Resolve Merge Conflicts
Open conflicted files and remove conflict markers:
<<<<<<< HEAD
your code
=======
other branch code
>>>>>>> main
Then save the file.

### 4 Add Resolved Files
git add README.md index.html

### 5 Commit the Merge
git commit -m "Resolved merge conflicts"

### 6 Push to GitHub
git push origin main

---

##  Project Files

- index.html → Main MCQ application
- README.md → Project documentation

---

##  How to Run

1. Open index.html in browser
2. Start solving MCQs

---

##  Author

Ak
how to add only readme.md file on github
file edit
nano README.md
only for README.md add
git add README.md
git commit -m "Updated README with error solution steps"
git push origin main

Now step to add both readme.md and index.html file
to check status
git status
git add README.md index.html
git commit -m "Updated README and fixed index merge errors"
git push origin main

or for all add
git add .
git commit -m "Updated project files"
git push origin main

for two file add
git status
git add README.md index.html
git commit -m "Updated README and fixed index merge errors"
git push origin main

For har refresh 
chrome/Firefox: ctrl+shift+R
if error showing when push two file readme.md and index.html 
git add index.html
git commit -m "Removed merge conflict markers from index.html"
git push origin main
