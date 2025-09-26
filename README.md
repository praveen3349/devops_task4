 ## Version-Controlled Workflow with Git

## Overview
This project demonstrates best practices for managing a DevOps project using **Git and GitHub**.  
It includes proper **branching**, **pull requests**, **commit management**, **version tagging**, and **documentation**.

The project helps you learn how to maintain a **clean and structured version control workflow**, which is essential for collaborative software development and DevOps practices.

---

## Tools Used
- Git (Command-line or GUI)
- GitHub

---

## Project Structure
devops-project/
- .gitignore # Ignore unnecessary files
- README.md # Project overview
<img width="1920" height="1080" alt="Screenshot (18)" src="https://github.com/user-attachments/assets/10406519-3c27-46a6-8c44-20ed522edc9d" />

---

## Branching Strategy
- **main** → Production-ready code
- **dev** → Integration/testing branch
- **feature/** → Individual feature branches

### Workflow
1. Create a feature branch from `dev`:
    ```bash
    git checkout -b feature/my-feature dev
    ``` 
<img width="1222" height="361" alt="Screenshot 2025-09-26 114013" src="https://github.com/user-attachments/assets/6f1c108d-463b-4f04-9dc8-55eb46a964e0" />

2. Make changes, commit, and push:
    ```bash
    git add .
    git commit -m "Implement my feature"
    git push -u origin feature/my-feature
    ```
3. Open a **Pull Request** to merge `feature/*` → `dev`.
4. After testing, merge `dev` → `main`.
<img width="1017" height="364" alt="Screenshot 2025-09-26 114024" src="https://github.com/user-attachments/assets/fef14810-2d78-4e0a-aade-ca7d304b03c5" />

---

## Versioning
Use **Git tags** for release management:
```bash
git tag -a v1.0 -m "First stable release"
git push origin v1.0
```

