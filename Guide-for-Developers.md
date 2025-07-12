## 0. Requirements

#### **Java 11 JDK**

Install `Java JDK 11 (Java Development Kit)` (recommend: `[adoptopenjdk](https://adoptium.net/installation/)`). To verify the installation, run:
```console
java -version
```

Next, set `JAVA_HOME`. On macOS you can run:
```
export JAVA_HOME=$(/usr/libexec/java_home -v 11)
```
On Windows, add a system environment variable called `JAVA_HOME` that points to the JDK directory.

#### Python@3.10

We recommended you to create a virtualenv (follow this [guide](https://virtualenv.pypa.io/en/latest/user_guide.html)) to get a new copy of Python. 
  **Note**: if you are using Apple's new M1 chip, please install Python through [Anaconda](https://docs.anaconda.com/anaconda/install/mac-os/), then create a virtualenv with this version of Python. 

#### **Git**

On Windows, install the software from https://gitforwindows.org/. `Git Bash` is available after installing `Git`.

On Mac and Linux, see https://git-scm.com/book/en/v2/Getting-Started-Installing-Git

Verify the installation by:
```console
git --version
```

#### **sbt (Scala Build Tool)**

Install `sbt` for building the project. Please refer to [sbt Reference Manual — Installing sbt](https://www.scala-sbt.org/1.x/docs/Setup.html). We recommend you to use [sdkman](https://sdkman.io/install) to install sbt. 

Verify the installation by:
```console
sbt --version
```

If the above command fails on Windows after installation, it is recommended to restart your computer.

#### **node LTS Version > 18.x**

Install an LTS version (not the latest) of `node`. Currently, we require LTS version > 18.x. 

On Windows, install from [https://nodejs.org/en/](https://nodejs.org/en/).

On Mac and Linux, [use NVM to install NodeJS](https://www.linode.com/docs/guides/how-to-install-use-node-version-manager-nvm/) as it avoids permission issues.

Verify the installation by:
```console
node -v
```

#### **Angular 16 Cli**

Install the angular 16 cli globally:
```console
npm install -g @angular/cli@16
```

Verify the installation by:
```console
ng version
```

#### **Yarn**

Install `yarn` package manager: https://classic.yarnpkg.com/en/docs/install/. Use Yarn@4.5.1.
```console
npm install -g yarn
corepack enable
corepack prepare yarn@4.5.1 --activate
```

#### **winutils.exe (Windows users only)**
Download `winutils.exe` from the [WinUtils GitHub repository](https://github.com/kontext-tech/winutils). Use "hadoop-3.3.1/bin".

Place the `bin` folder into your local Hadoop folder. For Texera, Hadoop is installed under:
 ```
C:\Users\username\AppData\Local\Coursier\cache\v1\https\repo1.maven.org\maven2\org\apache\hadoop
```
Set a new environment variable `HADOOP_HOME` to your Hadoop installation directory.

Add `%HADOOP_HOME%\bin` to your `PATH` environment variable.

Verify the installation by:
```console
winutils.exe
```
Create a new folder named `tmp` under C:\\. Then run:
```console
winutils.exe chmod 777 C:\tmp
```

</details>

<summary>

## 1. Setup Backend Development.

</summary>

### Clone and Configure Texera

In the terminal, clone the Texera repo:
```console
git clone git@github.com:Texera/texera.git
```

Do the following changes to the configuration files:
- Edit `core/config/src/main/resources/storage.conf` to set the catalog type to be `postgres`
```diff
 storage {
     # ...
     iceberg {
         catalog {
-            type = hadoop # either hadoop, rest, or postgres
+            type = postgres
         }
     }
 }
```

- Edit `core/config/src/main/resources/user-system.conf` to enable the user-system:
```diff
user-sys {
- enabled = false
+ enabled = true 
  # ...
}
```

- Edit `core/config/src/main/resources/udf.conf` to use the correct python executable path(can be obtained by command `which python` or `where python`):
```diff
python {
-   path = 
+   path = "/the/executable/path/of/python"
}
```

### Setup PostgreSQL locally

Texera uses [PostgreSQL](https://www.postgresql.org/) to manage the user data and system metadata. To install and configure it:
Install [Postgres](https://www.postgresql.org/download/). If you are using Mac, simply execute:
```console
brew install postgres
```

Install [Pgroonga](https://pgroonga.github.io/install/) for enabling full-text search, if you are using Mac, simply execute:
```console
brew install pgroonga
```

Execute `core/scripts/sql/texera_ddl.sql`  to create `texera_db` database for storing user system data & metadata storage

Execute `core/scripts/sql/iceberg_postgres_catalog.sql`  to create the database for storing Iceberg catalogs.


### Setup the LakeFS+Minio locally

Texera requires [LakeFS](https://lakefs.io/) and S3([Minio](https://min.io/docs/minio/kubernetes/upstream/index.html) is one of the implementations) as the dataset storage. Setting up these two storage services locally are required to make Texera's dataset feature functioning. You may also refer to [this PR](https://github.com/Texera/texera/pull/3296) to see how we introduce them as the underlying storage and the architecture.

Here are two ways of setting up LakeFS+Minio:

#### 1. Use Docker (Highly recommended for local development)
Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/) which contains both docker engine and docker compose. Make sure you launch the Docker after installing it.

In the terminal, enter the directory containing the docker-compose file:
```
cd core/file-service/src/main/resources
```

Edit `docker-compose.yml` by: search for `volumes` in the file and follow the instructions in the comment. This step is required otherwise your data will be lost if containers are deleted

Execute the following command to start LakeFS and Minio:
```
docker compose up
```

And you are all set for LakeFS+Minio!

#### 2. Use Binary (Not recommended for local development)

Refer to https://docs.lakefs.io/howto/deploy/ for how to deploy LakeFS, https://min.io/docs/minio/kubernetes/upstream/index.html for how to deploy Minio. Once you finish the deployment, you also need to change the related configurations in the `core/config/src/main/resources/storage.conf`

Now you have successfully setup the storage services used by Texera.
### Import the Core project into IntelliJ


Before you import the project, you need to have "Scala", and "SBT Executor" plugins installed in Intellij.
<img width="479" alt="Screenshot 2024-12-02 at 5 59 34 PM" src="https://github.com/user-attachments/assets/415f2130-e885-499e-8f16-44ea48942406">


1. In Intellij, open `File -> New -> Project From Existing Source`, then choose the `core` folder.
2. In the next window, select `Import Project from external model`, then select `sbt`. 
3. In the next window, make sure `Project JDK` is set. Click OK. 
4. IntelliJ should import and build this Scala project. In the terminal under `core`, run:
```
sbt clean protocGenerate
```
This will generate proto-specified codes. And the IntelliJ indexing should start. Wait until the indexing and importing is completed. And on the right, you can open the sbt tab and check the loaded `core` project and couple of sub projects under `core`: 

<img width="516" alt="Screenshot 2025-06-16 at 3 35 12 PM" src="https://github.com/user-attachments/assets/ee971b8e-77ae-44d1-8017-fdc8988b4e91" />

5. When IntelliJ prompts "Scalafmt configuration detected in this project" in the bottom right corner, select "Use scalafmt formatted".
If you missed the IntelliJ prompt, you can check the `Event Log` on the bottom right

### Your PR should pass scalafix check (lint) and scalafmt check. 
- To check lint, under `core` run command `sbt "scalafixAll --check"`; to fix lint issues, run `sbt scalafixAll`.
- To check format, under `core` run command `sbt scalafmtCheckAll`; to fix format, run `sbt scalafmtAll`. 
- When you need to execute both, scalafmt is supposed to be executed after scalafix.


### Run the backend micro services in IntelliJ
The easiest way to run backend services is in IntelliJ. 
Currently we have couple of micro services for different purposes:
- `ConfigService`: host the system configurations to let the frontend retrieve these configurations.
- `TexeraWebApplication`: provide user login, community resources read & write, and loading of available operators metadata.
- `FileService`: provide dataset-related endpoints, including datasets management, access control and read&write files across datasets.
- `WorkflowCompilingService`: propagate the schema and check for static errors during the workflow constructing.
- `ComputingUnitMaster`: manage workflow execution, and serve as the master node of the computing cluster. **It must start before `ComputingUnitWorker` can start**.
- `ComputingUnitWorker`: a worker node in the computing cluster. (It is not a web server)
- `ComputingUnitManagingService`: manages the lifecycle of different types of computing units, and their connections to users' frontend

To run each of the above web service, go to the corresponding scala file(i.e. for `TexeraWebApplication`, go find TexeraWebApplication.scala), then run the main function by pressing on the green run button and wait for the process to start up. 


For `TexeraWebApplication`, the following message indicates that it is successfully running:
```
[main] [akka.remote.Remoting] Remoting now listens on addresses:
org.eclipse.jetty.server.Server: Started
```
* If IntelliJ displays CreateProcess error=206, The filename or extension is too long : [add the -Didea.dynamic.classpath=true in Help | Edit Custom VM Options and restart the IDE](https://youtrack.jetbrains.com/issue/IDEA-285090)


For `ComputingUnitMaster`, the following prompt indicates that it is successfully running:

```
---------Now we have 1 node in the cluster---------
``` 


### Run the backend engine in the command line (optional)
An alternative to run the backend engine is to run it in the command line. 

Navigate to `core` folder in terminal window, then run:
```console
scripts/deploy-daemon.sh
```

It will launch all micro services as background processes; to terminate them, run 
```console
scripts/terminate-daemon.sh
```

### Enable Python-based Operators

Texera has lots of Python-based operators like visualizations, and UDF operators. To enable them, install python dependencies by executing:
```console
cd texera
pip install -r core/amber/requirements.txt -r core/amber/operator-requirements.txt -r core/amber/r-requirements.txt
```

### Testing the backend
1. The test framework is `scalatest`, for the amber engine, tests are located under `core/amber/src/test`; for `WorkflowCompilingService`, tests are located under `core/workflow-compiling-service`. You can find unit tests and e2e tests.
2. To execute it, navigate to `core` directory in the command line and execute `sbt test`.
3. If using IntelliJ to execute the test cases please make sure to be at the correct working directory.
* For the amber engine's tests, the working directory should be `core/amber`
* For the other services' tests, the working directory should be `core`

</details>



<details>
<summary>

## 2. Launch Frontend
</summary>
This is for developers that work on the frontend part of the project. This step is NOT needed if you develop the backend only.

Before you start, make sure the backend services are all running.

### Install Angular CLI

Enable Yarn 4.5.1 and install gui dependencies:
```console
cd core
corepack enable && corepack prepare yarn@4.5.1 --activate && yarn --cwd core/gui set version 4.5.1

cd gui
yarn install
```

Ignore those warnings (warnings are usually marked in yellow color or start with `WARN`).

### Launch Frontend in IntelliJ for local development

1. In Intellij, open `File -> Open`, then choose the `gui` folder inside `core`. 
2. IntelliJ should import this project. Wait until the indexing and importing is completed.
3. Click on the Green Run button next to the `Angular CLI Server`.
4. Wait for some time and the server will get started. Open a browser and access `http://localhost:4200`. You should see the Texera UI with a canvas.

Every time you save the changes to the frontend code, the browser will automatically refresh to show the latest UI.

### Testing the frontend 
Before merging your code to the master branch, you need to pass the existing unit tests first.
1. Open a command line. Navigate to the `core/gui` directory.
2. Start the test:
```
ng test --watch=false
```
3. Wait for some time and the test will get started.
You should also write some unit tests to cover your code. When others need to change your code, they will have to pass these unit tests so that you can keep your features safe.
The unit tests should be written inside `.spec.ts` file. 

### Launch Frontend in the production environment

Run the following command
```
yarn run build
```
This command will optimize the frontend code to make it run faster. This step will take a while. After that, start the backend engine in IntelliJ and use your browser to access `http://localhost:8080`.


### Formatting frontend code
Run the following command
```
yarn format:fix
```
This command will fix the formatting of the frontend code.
</details>


<details>
<summary>

## 3. Email Notification (Optional)
</summary>

1. Set `smtp` in `core/config/src/main/resources/user-system.conf`.
2. Login to Texera with an admin account.
3. Open the Gmail dashboard under the admin tab.
4. Authorize a Google account for sending emails.
5. Send a test email.

</details>

<details>
<summary>

## 4. Misc (Optional)

</summary>

This part is optional, you only need to do this if you are working on a specific task.


### To create a new database table and write queries using Java through Jooq
1. Create the needed new table in MySQL and update `core/scripts/sql/texera_ddl.sql` to include the new table.
2. Run `core/dao/src/main/scala/edu/uci/ics/texera/dao/JooqCodeGenerator.scala` to generate the classes for the new table.
3. Create a helper class under `core/amber/src/main/scala/edu/uci/ics/texera/web/resource/dashboard`.

Note: Jooq creates DAO for simple operations if the requested SQL query is complex, then the developer can use the generated Table classes to implement the operation

### Disable password login
Edit `core/gui/src/environments/environment.default.ts`, change `localLogin` to `false`.

### Enforce invite only
Edit `core/gui/src/environments/environment.default.ts`, change `inviteOnly` to `true`.

### Backend endpoints Role Annotation
There are two types of permissions for the backend endpoints:
1. @RolesAllowed(Array("Role"))
2. @PermitAll
Please don't leave the permission setting blank. If the permission is missing for an endpoint, it will be @PermitAll by default.

</details>