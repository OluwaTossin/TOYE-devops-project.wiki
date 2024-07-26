### Steps:
1. Create `.gitignore` and `.dockerignore` files to exclude unnecessary files.

    **.gitignore:**
    ```txt
    # .gitignore
    node_modules/
    .env
    ```

    **.dockerignore:**
    ```txt
    # .dockerignore
    node_modules/
    ```

2. Push to GitHub repository:

    ```sh
    git add .gitignore .dockerignore
    git commit -m "Add .gitignore and .dockerignore files"
    git push origin main
    ```

[Previous: Step 1: Set Up GitHub Repository](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-1:-Set-Up-GitHub-Repository) | [Next: Step 3: Create a Simple Node.js Application](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-3:-Create-a-Simple-Node.js-Application)
