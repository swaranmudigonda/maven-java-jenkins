# Q4 Jenkins Automation for a Maven Java Project

This example adds two numbers and checks the result with one JUnit test.
Use JDK 17 or 21 and Maven 3.9.x for the lab.

## Push to GitHub

Create an empty GitHub repository named `maven-java-jenkins`.
Open a terminal in the extracted folder containing `pom.xml`. Replace
`YOUR_USERNAME` with your GitHub username before running these commands.

```bash
git init
git add .
git commit -m "Add Maven Java project and Jenkins pipeline"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/maven-java-jenkins.git
git push -u origin main
```

## Run locally

```bash
mvn clean install
java -cp target/maven-java-jenkins-1.0.0.jar lab.App
```

Expect one passing test, `BUILD SUCCESS`, and `2 + 3 = 5` from Java.

## Run in Jenkins

Configure Maven under **Manage Jenkins → Tools** with the exact name
`MAVEN-HOME`. Make sure a JDK is available on the Jenkins build agent.
Use the Git plugin for checkout, Maven Integration for the Freestyle build
step, and Pipeline and JUnit for the Jenkinsfile.

- **Freestyle**. Create `MavenJava_Build`, select Git SCM, enter the repository URL,
  and set the branch to `*/main`. Add two **Invoke top-level Maven targets**
  steps using `MAVEN-HOME`, with goals `clean` and `install`. To archive the
  JAR, add **Archive the artifacts** with `target/*.jar`. If asked for a
  separate test job, create `MavenJava_Test` with the same SCM settings and goal
  `test`, then trigger it from the build job using **Build other projects**.
- **Pipeline**. Create `MavenJava_Pipeline`. Select **Pipeline script from SCM**,
  choose Git, enter the same URL and branch, and use `Jenkinsfile` as the script
  path. The pipeline checks out the repo, runs Maven, publishes the test results,
  and archives the JAR on success. It supports Windows and Linux agents.

Click **Build Now** and open **Console Output**. A successful run shows
`BUILD SUCCESS` and `Finished: SUCCESS`. If the repository is private, select
its Git credentials in the Jenkins SCM configuration.
