### Steps:

1. **Initialize a New Node.js Project:**

    ```sh
    npm init -y
    ```

2. **Create a Simple Express Application:**

    - Install Express:

      ```sh
      npm install express
      ```

    - Create `app.js`:

      ```javascript
      // app.js
      const express = require("express");
      const app = express();

      app.get("/", (req, res) => {
        res.send("Hello, World!");
      });

      const port = process.env.PORT || 3000;
      app.listen(port, () => {
        console.log(`App listening on port ${port}`);
      });
      ```

3. **Write a Dockerfile to Containerize the Application:**

    - Create `Dockerfile`:

      ```dockerfile
      # Dockerfile
      FROM node:14

      WORKDIR /app

      COPY package*.json ./
      RUN npm install

      COPY . .

      EXPOSE 3000
      CMD ["node", "app.js"]
      ```

    - Update `package.json`:
```
      {
  "name": "toye-devops-project",
  "version": "1.0.0",
  "description": "",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "test": "jest"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "express": "^4.19.2"
  },
  "devDependencies": {
    "jest": "^27.0.0",
    "supertest": "^7.0.0"
  }
}
```

4. **Add a Script to Test the Application Locally:**

    - Test the application locally:

      ```sh
      npm start
      ```

![image](https://github.com/user-attachments/assets/5bad1dc1-e6ee-417c-aad3-927773b6b61d)


5. **Build and Run the Docker Container:**

    - Build the Docker image:

      ```sh
      docker build -t toye-devops-project .
      ```
![image](https://github.com/user-attachments/assets/6591ecbd-42ee-46f8-8981-7bab6f42d4f7)



    - Run the Docker container:

      ```sh
      docker run -p 3000:3000 toye-devops-project
      ```

    - Verify the application is running by visiting [http://localhost:3000](http://localhost:3000) in your browser. You should see the message "Hello, World!".
![image](https://github.com/user-attachments/assets/1149a43e-e713-4f85-b191-8d7b94bb14f5)


6. **Commit the Changes to the GitHub Repository:**

    ```sh
    git add .
    git commit -m "Add simple Node.js application with Docker support"
    git push origin main
    ```
![image](https://github.com/user-attachments/assets/2b642593-da79-4f0e-9e48-9f2f3ee4f4e9)

[Previous: Step 2: Create .gitignore and .dockerignore Files](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-2:-Create-.gitignore-and-.dockerignore-Files) | [Next: Step 4: Infrastructure as Code (IaC) with Terraform on AWS](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-4:-Infrastructure-as-Code-(IaC)-with-Terraform-on-AWS)
