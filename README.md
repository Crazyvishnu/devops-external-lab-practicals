# DevOps External Lab — Practical Answers

Git | Jenkins | Docker | Kubernetes | Selenium
Procedures, programs and commands for 19 practicals, with viva questions and troubleshooting.

Source: `DevOps_External_Lab_Practicals_Organized.pdf` (in this repo) — the same content,
organised as Markdown so it reads on GitHub. Exam: DevOps Lab External, Sat 28 Nov 2026, D-108.
3 questions in a SET — all 3 must be executed.

*Replace USERNAME and REPOSITORY in the commands with your own GitHub / Docker Hub names.*

## Contents

| No. | Practical |
| --- | --- |
| 1 | GitHub — publish an HTML project |
| 2 | Git — branching and merging |
| 3 | Jenkins — simple pipeline |
| 4 | Jenkins — scheduled build |
| 5 | Jenkins — GitHub integration |
| 6 | Jenkins — multistage pipeline |
| 7 | Docker — commands and Dockerfile |
| 8 | Docker — HTML registration form |
| 9 | Docker — Python interactive app |
| 10 | Docker — Java interactive app |
| 11 | Docker — Node.js interactive app |
| 12 | Kubernetes — commands |
| 13 | Docker Hub + Kubernetes — registration form |
| 14 | Docker Hub + Kubernetes — login form |
| 15 | Selenium Java — open Google |
| 16 | Selenium Java — open MGIT |
| 17 | Selenium Java — registration form testing |
| 18 | Selenium Java — test a Node.js application |
| 19 | Selenium setup in Eclipse with Maven |
| — | Viva questions and answers |
| — | Troubleshooting |

---

## 1. GitHub — Publish an HTML Project

**Aim:** To upload an HTML project to a GitHub repository.

Create `index.html` in a project folder and create an empty repository on GitHub (no README).
Open a terminal in the project folder and run:

```bash
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

*Replace USERNAME/REPOSITORY with your own. If git asks who you are, run:*
`git config --global user.name "Your Name"` *and* `git config --global user.email "you@example.com"`.

**Result:** The project files appear in the GitHub repository.

---

## 2. Git — Branching and Merging

**Aim:** To create a feature branch, commit changes, merge it into main and push.

**Step 1: initial commit on main**

```bash
git init
git add .
git commit -m "initial commit"
git branch -M main
```

**Step 2: create and switch to the feature branch**

```bash
git branch feature
git checkout feature
```

Edit and save a file, then run:

**Step 3: commit, merge and push**

```bash
git add .
git commit -m "feature update"
git checkout main
git merge feature
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

*`git checkout -b feature` creates and switches in one command. `git branch -M main` renames the
default branch (master) to main so it matches GitHub.*

**Result:** The feature changes are merged into main and pushed to GitHub.

---

## 3. Jenkins — Simple Declarative Pipeline

**Aim:** To create a simple Jenkins pipeline with Build, Test and Deploy stages.

**Pipeline script:**

```groovy
pipeline {
    agent any
    stages {
        stage('Build')  { steps { echo 'Building project' } }
        stage('Test')   { steps { echo 'Testing project' } }
        stage('Deploy') { steps { echo 'Deploying project' } }
    }
}
```

**How to run:**

1. Jenkins Dashboard > New Item > enter a name > Pipeline > OK.
2. Under Pipeline, choose 'Pipeline script' and paste the script.
3. Save, then click Build Now.
4. Open the build number > Console Output.

**Result:** The three stages run in order and the echo messages appear in the Console Output.

---

## 4. Jenkins — Scheduled Build

**Aim:** To run a Jenkins pipeline automatically on a schedule.

**Pipeline script:**

```groovy
pipeline {
    agent any
    triggers { cron('H 9 * * *') }
    stages {
        stage('Build') { steps { echo 'Scheduled build running' } }
    }
}
```

Explanation: `H` is a Jenkins-hashed minute, so the job runs around 9 AM every day (Jenkins
controller timezone). Cron fields: minute, hour, day of month, month, day of week.

*Run the job once manually first (Build Now) so Jenkins registers the trigger.*

**Result:** The pipeline starts automatically around 9 AM every day.

---

## 5. Jenkins — GitHub Integration

**Aim:** To clone a GitHub repository inside a Jenkins pipeline and run build and test stages.

**Pipeline script:**

```groovy
pipeline {
    agent any
    stages {
        stage('Clone') {
            steps { git branch: 'main', url: 'https://github.com/USERNAME/REPOSITORY.git' }
        }
        stage('Build') { steps { echo 'Building source code' } }
        stage('Test')  { steps { echo 'Testing source code' } }
    }
}
```

*Requires the Jenkins Git plugin and Git installed on the Jenkins machine. The branch must be
named explicitly (here main); the plain `git 'url'` form defaults to master and fails for
repositories that use main. This example assumes a public repository; private repositories need
credentials (add credentialsId).*

**Result:** The repository is cloned into the Jenkins workspace and the Build and Test stages complete.

---

## 6. Jenkins — Multistage Pipeline

**Aim:** To create a Jenkins pipeline with multiple stages.

**Pipeline script:**

```groovy
pipeline {
    agent any
    stages {
        stage('Build')  { steps { echo 'Build stage' } }
        stage('Test')   { steps { echo 'Test stage' } }
        stage('Deploy') { steps { echo 'Deploy stage' } }
        stage('Finish') { steps { echo 'Pipeline completed' } }
    }
}
```

**Result:** All four stages execute in sequence and the pipeline completes successfully.

---

## 7. Docker — Commands and Dockerfile

**Aim:** To use common Docker commands and write a Dockerfile.

**Docker commands:**

| Command | Description |
| --- | --- |
| `docker --version` | Displays Docker version. |
| `docker info` | Displays Docker system information. |
| `docker --help` | Displays help. |
| `docker images` | Lists local images. |
| `docker pull nginx` | Downloads an image. |
| `docker build -t myapp .` | Builds an image from the Dockerfile in the current folder. |
| `docker rmi IMAGE` | Removes an image. |
| `docker ps` | Lists running containers. |
| `docker ps -a` | Lists all containers. |
| `docker run -d -p 8080:80 nginx` | Runs a container in the background and maps host port 8080 to container port 80. |
| `docker run -it IMAGE` | Runs interactively with a terminal. |
| `docker stop CONTAINER` | Stops a running container. |
| `docker start CONTAINER` | Starts a stopped container. |
| `docker restart CONTAINER` | Restarts a container. |
| `docker rm CONTAINER` | Removes a stopped container. |
| `docker logs CONTAINER` | Displays container logs. |
| `docker exec -it CONTAINER sh` | Opens a shell in a running container, if available. |
| `docker port CONTAINER` | Shows port mappings. |
| `docker volume ls` | Lists volumes. |
| `docker network ls` | Lists networks. |
| `docker system prune` | Removes unused Docker data after confirmation. |

**Common Dockerfile instructions:**

```dockerfile
FROM nginx:latest
WORKDIR /app
COPY index.html /usr/share/nginx/html/
RUN echo "image build step"
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

`FROM` selects the base image; `WORKDIR` sets the working directory; `COPY` copies files;
`RUN` executes build-time commands; `EXPOSE` documents a port; `CMD` supplies the default command.

**Result:** Docker commands and Dockerfile instructions were demonstrated.

---

## 8. Docker — HTML Student Registration Form

**Aim:** To package an HTML registration form in an Nginx Docker image and run it as a container.

**index.html:**

```html
<!DOCTYPE html>
<html>
<head><title>Student Registration</title></head>
<body>
<h2>Student Registration</h2>
<form>
Name: <input type="text"><br><br>
Email: <input type="email"><br><br>
Roll No: <input type="text"><br><br>
<button type="submit">Register</button>
</form>
</body>
</html>
```

**Dockerfile:**

```dockerfile
FROM nginx:latest
COPY index.html /usr/share/nginx/html/
EXPOSE 80
```

**Build and run:**

```bash
docker build -t registration .
docker run -d -p 8080:80 --name regapp registration
```

Open http://localhost:8080 in a browser.

**Stop and remove:**

```bash
docker stop regapp
docker rm regapp
```

**Result:** The registration form is served from the container at http://localhost:8080.

---

## 9. Docker — Python Interactive Application

**Aim:** To run an interactive Python program inside a Docker container.

**app.py:**

```python
name = input("Enter your name: ")
age = input("Enter your age: ")
print("Name:", name)
print("Age:", age)
```

**Dockerfile:**

```dockerfile
FROM python:3.11
WORKDIR /app
COPY app.py .
CMD ["python", "-u", "app.py"]
```

**Build and run:**

```bash
docker build -t pythonapp .
docker run -it --name mypython pythonapp
```

*`-it` is required so the container accepts keyboard input.*

**Result:** The program prompts for name and age inside the container and prints them.

---

## 10. Docker — Java Interactive Application

**Aim:** To run an interactive Java program inside a Docker container.

**Main.java:**

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Enter name: ");
        String name = sc.nextLine();
        System.out.print("Enter age: ");
        int age = sc.nextInt();
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
    }
}
```

**Dockerfile:**

```dockerfile
FROM eclipse-temurin:17-jdk
WORKDIR /app
COPY Main.java .
RUN javac Main.java
CMD ["java", "Main"]
```

**Build and run:**

```bash
docker build -t javaapp .
docker run -it --name myjava javaapp
```

**Result:** The Java program prompts for name and age inside the container and prints them.

---

## 11. Docker — Node.js Interactive Application

**Aim:** To run an interactive Node.js program inside a Docker container.

**app.js:**

```javascript
const readline = require('readline');

const rl = readline.createInterface({ input: process.stdin, output: process.stdout });

rl.question('Enter your name: ', (name) => {
    rl.question('Enter your age: ', (age) => {
        console.log('Name:', name);
        console.log('Age:', age);
        rl.close();
    });
});
```

**Dockerfile:**

```dockerfile
FROM node:20
WORKDIR /app
COPY app.js .
CMD ["node", "app.js"]
```

**Build and run:**

```bash
docker build -t nodeapp .
docker run -it --name mynode nodeapp
```

**Result:** The Node.js program prompts for name and age inside the container and prints them.

---

## 12. Kubernetes — Commands

**Aim:** To use common kubectl commands to manage pods, deployments and services.

**kubectl commands:**

| Command | Description |
| --- | --- |
| `kubectl version --client` | Displays client version. |
| `kubectl cluster-info` | Displays cluster information. |
| `kubectl get nodes` | Lists cluster nodes. |
| `kubectl get pods` | Lists pods in the current namespace. |
| `kubectl get pods -A` | Lists pods in all namespaces. |
| `kubectl get deployments` | Lists deployments. |
| `kubectl get services` | Lists services. |
| `kubectl get namespaces` | Lists namespaces. |
| `kubectl describe pod NAME` | Displays detailed pod information. |
| `kubectl logs NAME` | Displays pod/container logs. |
| `kubectl delete pod NAME` | Deletes a pod. |
| `kubectl exec -it NAME -- sh` | Opens a shell in a container, if available. |
| `kubectl create deployment app --image=nginx` | Creates a deployment. |
| `kubectl scale deployment app --replicas=3` | Scales to three replicas. |
| `kubectl rollout status deployment app` | Checks rollout status. |
| `kubectl expose deployment app --port=80 --type=NodePort` | Creates a NodePort service. |
| `kubectl apply -f file.yaml` | Creates or updates YAML resources. |
| `kubectl delete -f file.yaml` | Deletes YAML resources. |
| `kubectl get all` | Lists common resources in the current namespace. |

**Example command sequence:**

```bash
kubectl create deployment app --image=nginx
kubectl get pods
kubectl scale deployment app --replicas=3
kubectl get deployments
kubectl expose deployment app --port=80 --type=NodePort
kubectl get services
kubectl delete service app
kubectl delete deployment app
```

**Result:** A deployment was created, scaled and exposed as a service, then deleted using kubectl commands.

---

## 13. Docker Hub + Kubernetes — Student Registration Form

**Aim:** To build the registration form image, push it to Docker Hub, then deploy that same image with Kubernetes.

**index.html:** same as Practical 8 (Student Registration form — Name, Email, Roll No).

**Dockerfile:**

```dockerfile
FROM nginx:latest
COPY index.html /usr/share/nginx/html/
EXPOSE 80
```

**Login, build and push** (create a public Docker Hub repository named `registration`):

```bash
docker login
docker build -t USERNAME/registration:v1 .
docker push USERNAME/registration:v1
```

*Replace USERNAME with your Docker Hub username.*

Standalone files in this repo: `practical-13-registration-form/deployment.yaml` and
`practical-13-registration-form/service.yaml` (same content as below, split into two files).

**deployment.yaml:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: registration
spec:
  replicas: 2
  selector:
    matchLabels:
      app: registration
  template:
    metadata:
      labels:
        app: registration
    spec:
      containers:
      - name: registration
        image: USERNAME/registration:v1
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: registration-service
spec:
  type: NodePort
  selector:
    app: registration
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

**Deploy, verify and delete:**

```bash
kubectl apply -f deployment.yaml
kubectl get pods
kubectl get services
kubectl delete -f deployment.yaml
```

*For a local Kubernetes cluster that exposes NodePort on localhost, open http://localhost:30080.
Access varies by cluster environment. YAML is indentation-sensitive: use spaces, not tabs.*

**Result:** The registration image is pushed to Docker Hub and deployed on Kubernetes with
2 replicas behind a NodePort service.

---

## 14. Docker Hub + Kubernetes — Login Form

**Aim:** To build a login form image, push it to Docker Hub, then deploy it with Kubernetes.

**index.html:**

```html
<!DOCTYPE html>
<html>
<head><title>Login Form</title></head>
<body>
<h2>Login Form</h2>
<form>
Username: <input type="text"><br><br>
Password: <input type="password"><br><br>
<button type="submit">Login</button>
</form>
</body>
</html>
```

**Dockerfile:**

```dockerfile
FROM nginx:latest
COPY index.html /usr/share/nginx/html/
EXPOSE 80
```

**Build and push:**

```bash
docker login
docker build -t USERNAME/login:v1 .
docker push USERNAME/login:v1
```

Standalone files in this repo: `practical-14-login-form/deployment.yaml` and
`practical-14-login-form/service.yaml` (same content as below, split into two files).

**deployment.yaml:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: login
spec:
  replicas: 2
  selector:
    matchLabels:
      app: login
  template:
    metadata:
      labels:
        app: login
    spec:
      containers:
      - name: login
        image: USERNAME/login:v1
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: login-service
spec:
  type: NodePort
  selector:
    app: login
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30081
```

**Deploy and check:**

```bash
kubectl apply -f deployment.yaml
kubectl get pods
kubectl get services
kubectl delete -f deployment.yaml
```

*For a local cluster that exposes NodePort on localhost, open http://localhost:30081.*

**Result:** The login image is pushed to Docker Hub and deployed on Kubernetes with 2 replicas
behind a NodePort service.

---

## 15. Selenium Java — Open Google

**Aim:** To open the Google website in Chrome using Selenium WebDriver in Java.

**GoogleTest.java:**

```java
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class GoogleTest {
    public static void main(String[] args) throws InterruptedException {
        WebDriver driver = new ChromeDriver();
        driver.get("https://www.google.com");
        System.out.println("Google opened successfully");
        Thread.sleep(5000);
        driver.quit();
    }
}
```

**Expected output:** Google opens in Chrome; the console prints: `Google opened successfully`

**Result:** Google was opened in Chrome using Selenium.

---

## 16. Selenium Java — Open MGIT

**Aim:** To open the MGIT website in Chrome using Selenium WebDriver in Java.

**MGITTest.java:**

```java
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class MGITTest {
    public static void main(String[] args) throws InterruptedException {
        WebDriver driver = new ChromeDriver();
        driver.get("https://mgit.ac.in");
        System.out.println("MGIT website opened successfully");
        Thread.sleep(5000);
        driver.quit();
    }
}
```

**Expected output:** The MGIT website opens in Chrome; the console prints: `MGIT website opened successfully`

**Result:** The MGIT website was opened in Chrome using Selenium.

---

## 17. Selenium Java — Registration Form Testing

**Aim:** To test a registration form by filling its fields and clicking Register using Selenium.

**register.html** (save as `C:/Selenium/register.html`):

```html
<!DOCTYPE html>
<html>
<head><title>Student Registration</title></head>
<body>
<h2>Student Registration</h2>
<form>
Name: <input type="text" id="name"><br><br>
Email: <input type="email" id="email"><br><br>
<button type="submit" id="submit">Register</button>
</form>
</body>
</html>
```

**RegisterTest.java:**

```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class RegisterTest {
    public static void main(String[] args) throws InterruptedException {
        WebDriver driver = new ChromeDriver();
        driver.get("file:///C:/Selenium/register.html");
        driver.findElement(By.id("name")).sendKeys("Vishnu");
        driver.findElement(By.id("email")).sendKeys("test@gmail.com");
        driver.findElement(By.id("submit")).click();
        System.out.println("Registration form tested");
        Thread.sleep(3000);
        driver.quit();
    }
}
```

*Change the file URL to the actual location of register.html (use forward slashes). This sample
fills the fields and clicks Register; it does not verify server-side registration.*

**Result:** The form fields were filled and the Register button was clicked automatically;
the console printed 'Registration form tested'.

---

## 18. Selenium Java — Test a Node.js Application

**Aim:** To test a Node.js login page using Selenium WebDriver in Java.

**app.js — Node.js login page:**

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, {'Content-Type': 'text/html'});
    res.end(`
<html><body>
<h2>Student Login</h2>
Username: <input id="user"><br><br>
Password: <input id="pass" type="password"><br><br>
<button id="login" onclick="document.getElementById('result').innerHTML = 'Login Successful';">Login</button>
<p id="result"></p>
</body></html>
    `);
});

server.listen(3000, () => {
    console.log('Server running at http://localhost:3000');
});
```

**Start the server in a terminal and keep it running:**

```bash
node app.js
```

**NodeTest.java:**

```java
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

public class NodeTest {
    public static void main(String[] args) {
        WebDriver driver = new ChromeDriver();
        driver.get("http://localhost:3000");
        driver.findElement(By.id("user")).sendKeys("Vishnu");
        driver.findElement(By.id("pass")).sendKeys("12345");
        driver.findElement(By.id("login")).click();
        String result = driver.findElement(By.id("result")).getText();
        System.out.println(result);
        driver.quit();
    }
}
```

**Expected output:** `Login Successful`

**Result:** The Node.js login page was tested with Selenium and 'Login Successful' was read from the page.

---

## 19. Selenium — Setup and Run in Eclipse using Maven

**Aim:** To set up Selenium WebDriver in Eclipse using a Maven project and run a Java program.

**Prerequisites:**

- Install JDK 11 or later; check `java -version` and `javac -version` in Command Prompt.
- Install Eclipse IDE for Java Developers.
- Install Google Chrome.

**Create the Maven project:**

1. Eclipse > File > New > Maven Project.
2. Tick 'Create a simple project (skip archetype selection)'.
3. Group Id: `com.example`, Artifact Id: `SeleniumDemo`, then Finish.

**Add the Selenium dependency in pom.xml:**

```xml
<dependencies>
    <dependency>
        <groupId>org.seleniumhq.selenium</groupId>
        <artifactId>selenium-java</artifactId>
        <version>4.46.0</version>
    </dependency>
</dependencies>
```

**Run a program:**

1. Save pom.xml. Right-click the project > Maven > Update Project > OK.
2. Create a class under src/main/java (tick the 'public static void main' option).
3. Paste a Selenium program and save.
4. Run As > Java Application.

*4.46.0 was the latest selenium-java version found when this document was prepared; you can use
the newest version listed on Maven Central. Selenium Manager (built into Selenium 4) downloads a
compatible ChromeDriver automatically. If Chrome does not start, check the Chrome installation,
internet access, the Maven dependency download and the exception message.*

**Result:** Selenium was set up in Eclipse with Maven and a program was run successfully.

---

## Viva Questions and Answers

| Question | Answer |
| --- | --- |
| What is Git? | A distributed version control system. |
| What is GitHub? | A platform for hosting and collaborating on Git repositories. |
| What is a branch? | A separate line of development in Git. |
| What is merging? | Combining changes from one branch into another. |
| What is Jenkins? | An automation server used for CI/CD. |
| What is a Jenkins pipeline? | A sequence of automated stages such as build, test and deploy. |
| What is a cron trigger? | A schedule expression used to run Jenkins jobs at specified times. |
| What is Docker? | A platform for building and running applications in containers. |
| What is a Docker image? | A template used to create containers. |
| What is a container? | A runnable instance of an image. |
| What is a Dockerfile? | A text file containing instructions to build a Docker image. |
| What is Docker Hub? | A registry for storing and sharing Docker images. |
| What does docker push do? | Uploads an image to a registry. |
| What does docker pull do? | Downloads an image from a registry. |
| What is Kubernetes? | A platform for orchestrating containerized applications. |
| What is a Pod? | The smallest deployable unit in Kubernetes. |
| What is a Deployment? | A Kubernetes resource that manages replicated Pods and updates. |
| What is a Service? | A resource that provides network access to a set of Pods. |
| What is NodePort? | A Service type that exposes an app on a port of each node. |
| What is Selenium? | A tool for automating web browsers. |
| What is WebDriver? | The Selenium interface used to control a browser. |
| What is ChromeDriver? | A browser driver used to automate Chrome. |
| What does findElement() do? | Finds a web element on a page. |
| What does sendKeys() do? | Types text into an element. |
| What does click() do? | Clicks an element. |
| What does getText() do? | Reads visible text from an element. |
| What does quit() do? | Closes all windows in the WebDriver session. |

---

## Troubleshooting

- **Git push rejected:** check the remote URL and permissions; pull and resolve remote changes if needed.
- **Jenkins cannot find git:** install/configure the Git plugin and Git on the Jenkins machine, and check repository access.
- **Docker cannot connect:** start Docker Desktop / Docker Engine.
- **Port already in use:** select another host port, for example `-p 8081:80`.
- **Interactive container does not accept input:** use `docker run -it`.
- **Kubernetes ImagePullBackOff:** verify the image name/tag, repository visibility and pull credentials.
- **NodePort not reachable:** check the cluster type, node address, service and port mapping.
- **Selenium imports unresolved:** add the selenium-java dependency and run Maven > Update Project.
- **Selenium cannot start Chrome:** check the Chrome installation, Selenium Manager network access and error details.
- **HTML file not found:** use the correct `file:///` URL.

---

## Notes

- Practical 5: `git 'URL'` was changed to `git branch: 'main', url: 'URL'`. The short form defaults to the master branch and fails for repositories whose branch is main.
- Practical 2: the initial commit now includes `git branch -M main` so the branch name matches the push to main, and `git checkout -b feature` is mentioned as a shortcut.
- Practical 19: the Selenium version 4.54.0 could not be confirmed; the latest version found was 4.46.0, so that is used (with a note to take the newest from Maven Central). The JDK requirement is stated as 11 or later.
- Practicals 13 and 14: the Kubernetes YAML indentation, which was lost in the old PDF, is restored. Without it the files do not work.
- Practicals 8, 13, 14 and 17: HTML pages now have a DOCTYPE and a title so browsers render them in standard mode.
- Every practical now has the same layout (Aim, Program/Commands, Output/Notes, Result), and code is shown in aligned boxes. The Docker and Kubernetes command lists became tables.
- Practicals 3 and 19: step-by-step run instructions were laid out as numbered lists. A note on running a Jenkins job once to register the cron trigger was added to Practical 4.
- The Viva questions are now a Question / Answer table, and troubleshooting is a bulleted list.
- **None of the commands, pipelines or programs were run while preparing this document; test them in your own environment before the exam.**

---

*Original PDF: `DevOps_External_Lab_Practicals_Organized.pdf` in this repo.*
