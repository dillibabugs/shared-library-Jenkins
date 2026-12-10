# Jenkins Shared Libraries Pipeline

**Date:** 1-Dec-2026

## Overview
This Jenkins Declarative Pipeline uses a Jenkins Shared Library (`sharedlib`) to modularize repository checkout, Maven build phases, and log filtering into reusable functions stored under the `vars/` directory.

## 1. Add Maven Tool in Jenkins (`mymaven`)
1. Open **Manage Jenkins** → **Tools** (or **Global Tool Configuration** on older Jenkins versions).
2. Scroll to **Maven** → **Maven installations** and click **Add Maven**.
3. Set **Name** to `mymaven` (must match `maven 'mymaven'` in the Jenkinsfile).
4. Choose **Install automatically** (select the Maven version, such as `3.10.2`) or uncheck it and enter your local Maven path.
5. Click **Save**.

## 2. Configure Shared Library (`sharedlib`)
1. Go to **Manage Jenkins** → **System** → **Global Trusted Pipeline Libraries**.
2. Add a library named `sharedlib` pointing to your shared library Git repository (`https://github.com/Sonal0409/shared-library-Jenkins-June.git`) with default version `master`.
3. Ensure the `vars/` folder in that repository contains:
   * `repo.groovy` – Accepts a Git repository URL and checks out the source code.
   * `build.groovy` – Executes Maven build goals (`Compile`, `Build`).
   * `filterlogs.groovy` – Scans build logs for specific log levels (e.g., `WARNING`) against a threshold count.

## 3. Which Pipeline Option to Choose When Creating the Job
Create a **Pipeline** item in Jenkins (**New Item** → enter name → **Pipeline** → **OK**), then scroll to the **Pipeline** section:

* **Pipeline script** *(Best for quick testing / inline setup)*: Choose **Pipeline script** in **Definition** and paste the Groovy code below directly into the **Script** box.
* **Pipeline script from SCM** *(Best for production / version control)*: Choose **Pipeline script from SCM** in **Definition**, select **Git**, enter your repository URL and branch, set **Script Path** to `Jenkinsfile`, and store the Groovy code below in a `Jenkinsfile` in your repository.

## Jenkinsfile

```groovy
@Library('sharedlib') _

pipeline {
    agent any

    tools {
        maven 'mymaven'
    }

    stages {
        stage('Checkout code') {
            steps {
                // repo = shared library function defined in vars/repo.groovy
                // Takes the repo URL as input and checks out the code
                repo('[https://github.com/Sonal0409/DevOpsCodeDemo.git](https://github.com/Sonal0409/DevOpsCodeDemo.git)')
            }
        }

        stage('Build and compile code') {
            steps {
                build('Compile')
                build('Build')
                filterlogs('WARNING', 5)
            }
        }
    }
}



<img width="1869" height="985" alt="image" src="https://github.com/user-attachments/assets/7e24c3c4-6d04-4286-bc96-621b666c9de7" />


<img width="1688" height="708" alt="image" src="https://github.com/user-attachments/assets/85865c53-c5a4-4c75-854e-bbbd6d8829bd" />


