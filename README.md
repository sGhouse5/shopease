# ShopEase: automated deployment pipeline for an online shopping application

**GitHub + Gradle + Jenkins + Ansible + Azure DevOps** | MCA mini project, Mohan Babu University

A small Spring Boot shop is built, tested and deployed automatically on every push. After each deployment the pipeline checks that the
new version is healthy and, if it is not, switches back to the previous version by itself. Azure DevOps provides work tracking (Boards)
and a second, independent build-and-test pipeline.

**Status:** works end to end on Windows 11 Home with Ubuntu 24.04 under WSL2 (automatic deploy, automatic rollback, production approval, Azure Pipelines run).
The Azure virtual-machine target is prepared but was **not run** (no Azure subscription was available).

## Pipeline at a glance

```
Developer --push--> GitHub --(Jenkins polls every 2 min)--> Jenkins (WSL2, Ubuntu 24.04)
                       |                                        1 checkout
                       |                                        2 gradle build
                       |                                        3 gradle test (15 tests, JaCoCo)
                       |                                        4 archive shopease.jar
                       |                                        5 approval (production only)
                       |                                        6 ansible-playbook over SSH
                       |                                             |
                       |                                             v
                       |                          /opt/shopease/releases/<build>/shopease.jar
                       |                          /opt/shopease/current  -> newest release
                       |                          systemd service "shopease" (port 8081)
                       |                          health check + smoke test
                       |                          fails? -> link switched back (automatic rollback)
                       v
           Azure DevOps: Boards (6 work items) + Pipelines (build and test on every push/PR)
```

## Tech stack

| Part | Technology |
|---|---|
| Application | Java 17 target, Spring Boot 3.5.0 (web, data-JPA, validation, actuator), H2 database |
| Build | Gradle 8.14 (wrapper), JUnit 5, Mockito, MockMvc, JaCoCo |
| CI/CD server | Jenkins 2.580.2 (needs Java 21), declarative `Jenkinsfile` |
| Deployment | Ansible playbook, systemd service, release folders + symlink |
| Environment | Windows 11 + WSL2 Ubuntu 24.04 (default); Azure VMs prepared (untested) |
| Work tracking / second CI | Azure DevOps Boards and Pipelines (`azure-pipelines.yml`) |

## Repository layout

```
Jenkinsfile                  the CI/CD pipeline
azure-pipelines.yml          Azure Pipelines build and test
build.gradle, settings.gradle, gradlew(.bat)
src/main/java/com/shopease   model, repository, service, web (controllers)
src/main/resources           application.properties, application-prod.properties, static/index.html
src/test/java/com/shopease   15 tests
ansible/                     deploy.yml (deploy + rollback), templates/shopease.service.j2, inventory/*.ini
scripts/                     install-jenkins.sh, wsl-stage1.sh, wsl-stage2.sh (run inside Linux)
use-target.cmd               creates/starts the environment and switches target (local | azure)
docs/adr/                    decision records 0001-0004
.github/pull_request_template.md
```

## How it works

| # | Stage | What happens | On failure |
|---|---|---|---|
| 1 | Trigger | Jenkins polls GitHub every 2 minutes (`pollSCM`) | waits for next poll |
| 2 | Checkout | source retrieved | build fails |
| 3 | Build | `gradlew clean assemble` | build fails, nothing deployed |
| 4 | Test | `gradlew test jacocoTestReport`, JUnit results published | build fails, nothing deployed |
| 5 | Package | `build/libs/shopease.jar` archived (fingerprinted) | build fails |
| 6 | Approve production | only for `DEPLOY_ENV=production`: waits up to 15 minutes for Proceed | build aborted |
| 7 | Deploy | Ansible uploads the jar to `releases/<build number>`, moves the `current` link, restarts the service | build fails |
| 8 | Verify | `/actuator/health` must report UP (12 tries, 5 s apart), then `/api/products` must return 200 with data | automatic rollback, build fails |

On a failed check the playbook points `current` back to the previous release, restarts it and fails the build, so users keep the old version.
The version shown in the page footer is `0.1.<Jenkins build number>`, which makes every deployment visible.
Only application files are rolled back; database changes are not.

## Prerequisites

- Windows 11 with WSL2 (`wsl --status` must work), about 10 GB free disk, 8 GB RAM or more
- Git; a GitHub account (push access to your copy of the repo)
- **JDK 17 to 21** for local builds. Gradle 8.14 does not run on Java 25 ("Unsupported class file major version 69"). If your default Java is newer, in that CMD window:
  `set JAVA_HOME=C:\path\to\jdk17` and `set PATH=%JAVA_HOME%\bin;%PATH%`
- Optional: an Azure DevOps organisation (free) for Boards and the second pipeline

## Quick start A: run only the application

```
git clone https://github.com/sGhouse5/shopease.git
cd shopease
gradlew.bat test
gradlew.bat bootRun --args="--server.port=8081"
```

Open http://localhost:8081 (stop with Ctrl+C). Use another port if 8081 is taken. Try the API:

```
curl http://localhost:8081/api/products
curl -X POST http://localhost:8081/api/carts/demo/items -H "Content-Type: application/json" -d "{\"productId\":1,\"quantity\":2}"
curl -X POST http://localhost:8081/api/carts/demo/checkout -H "Content-Type: application/json" -d "{\"customerName\":\"Asha\"}"
```

| Method and path | Purpose |
|---|---|
| `GET /api/products`, `GET /api/products/{id}`, `POST /api/products` | list, show, create (validated) |
| `GET /api/carts/{cartId}`, `POST /api/carts/{cartId}/items` | view cart, add item |
| `POST /api/carts/{cartId}/checkout` | place order, reduce stock |
| `GET /actuator/health`, `GET /actuator/info` | health check; version |

## Quick start B: run the full pipeline (local Linux target)

Run these in Command Prompt from the repository folder.

1. **Create the environment** (first time takes about 10 to 20 minutes):
   ```
   use-target.cmd local
   ```
   It creates an SSH key `%USERPROFILE%\.ssh\shopease_vm` if missing; downloads the Ubuntu 24.04.5 WSL image (about 371 MB, checksum-verified, resumes if interrupted);
   imports it as the WSL distro `shopease`; creates the user `deploy`; enables systemd and SSH; installs Java 21, Ansible and Jenkins (port **8090**);
   opens a minimised **keep-alive window** (leave it open); then commits and pushes `ansible/inventory`, so use a clone you can push to.
   It ends by printing the Jenkins unlock password.
2. **Set up Jenkins** (browser, once): open http://localhost:8090, paste the unlock password, install the suggested plugins, create an admin user.
3. **Add the SSH credential:** run `type %USERPROFILE%\.ssh\shopease_vm | clip`, then Manage Jenkins > Credentials > System > Global > Add credentials:
   kind *SSH Username with private key*, ID `shopease-vm-ssh` (exactly), username `deploy`, private key *Enter directly*, paste.
4. **Create the job:** New Item > `shopease` > Pipeline > *Pipeline script from SCM* > Git > your repository URL > branch `*/main` > script path `Jenkinsfile` > Save.
5. **First build:** *Build Now* once (it only builds and tests; it registers the `DEPLOY_ENV` parameter). Then *Build with Parameters* > `staging` > Build.
6. **Check the result:**
   ```
   curl http://localhost:8081/actuator/health
   start http://localhost:8081
   ```
   The footer shows `Version: 0.1.<build number>`.

### Everyday use

```
use-target.cmd local                                              start the environment (also after a PC restart); wait about 2 minutes
wsl -d shopease -u root -- systemctl is-active jenkins shopease   should print: active, active
start http://localhost:8090                                       Jenkins
```

Reset the environment: `use-target.cmd reset-local`. Back it up: `wsl --export shopease %USERPROFILE%\wsl\shopease-backup.tar`.
Show the current deploy target: `use-target.cmd show`.

## Demo scenarios

1. **Automatic deploy.** Change and push; within about 2 minutes Jenkins builds and deploys, and the footer version goes up:
   ```
   echo ^<p^>Demo change^</p^>>> src\main\resources\static\index.html
   git commit -am "Demo: visible change"
   git push
   ```
2. **Automatic rollback.** Break the production database setting on purpose, push, and watch the build fail while the site keeps running on the previous version.
   The console shows "failed its health check. Rolling back". Then repair:
   ```
   echo spring.datasource.url=jdbc:h2:tcp://localhost:1/none>> src\main\resources\application-prod.properties
   git commit -am "DEMO: break datasource on purpose"
   git push
   (wait for the red build, check the site, then)
   git revert --no-edit HEAD
   git push
   ```
3. **Production approval.** *Build with Parameters* > `production` > Build; the pipeline pauses at "Deploy build #N to PRODUCTION?"; click *Proceed*.

## Azure DevOps

- **Boards:** the six user stories in `docs/BACKLOG.md` exist as work items in the project `shopease`.
- **Pipelines:** Pipelines > Create pipeline > GitHub > this repository > *Existing Azure Pipelines YAML file* > `/azure-pipelines.yml`.
  It builds and tests on every push and pull request to `main`, publishes the test results and the artifact `shopease-jar`.
  A new organisation may need the free "parallelism" grant before the first run (the error message links to the request form).

## Deploy targets: local vs Azure VMs

`use-target.cmd` only rewrites `ansible/inventory/*.ini`; the Jenkinsfile and the playbook are identical for both targets.

| Target | Command | Status |
|---|---|---|
| Local WSL2 (Jenkins 8090, app 8081, sshd 22, user `deploy`) | `use-target.cmd local` | used and verified |
| Azure VMs | `use-target.cmd azure` | written, **not run** |

For Azure you need a subscription, `az login`, a resource group `shopease-rg` with Ubuntu 24.04 VMs `jenkins-vm` and `shop-staging` (user `azureuser`, public key from `shopease_vm.pub`),
and port 8080 open on the staging VM. The script reads their public IPs, installs Jenkins on `jenkins-vm` if missing and writes the inventory.

## Configuration reference

| Setting | Where | Default |
|---|---|---|
| `DEPLOY_ENV` (staging, production, none) | Jenkins build parameter | staging |
| `shop_port` | inventory variable | 8080 (8081 in the local inventory) |
| `app_home`, `app_user` | `ansible/deploy.yml` | `/opt/shopease`, `shopease` |
| `keep_releases` | `ansible/deploy.yml` | 3 newest releases kept |
| `health_retries`, `health_delay` | `ansible/deploy.yml` | 12 tries, 5 s apart |
| Application port | `application.properties` | 8080 (overridden by the service) |
| Production database | `application-prod.properties` | H2 file in `SHOPEASE_DATA_DIR` (`/opt/shopease/data` on the server) |

## Testing

`gradlew.bat test` runs 15 tests: `ProductServiceTest` (4), `CartServiceTest` (4), `OrderServiceTest` (2), `ProductControllerTest` (3), `ProductRepositoryTest` (1), `ShopEaseApplicationTests` (1).
Reports: `build/reports/tests/test/index.html` and `build/reports/jacoco/test/html/index.html`.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Jenkins login page mentions `C:\ProgramData\Jenkins` | You reached a Windows Jenkins on port 8080. This project's Jenkins is on **8090**. |
| Jenkins or the shop does not load after a restart | Run `use-target.cmd local`, keep the keep-alive window open, wait about 2 minutes. |
| `Unsupported class file major version` during a local build | The JDK is too new for Gradle 8.14. Use JDK 17 to 21. |
| First Jenkins build does not deploy | Expected: a new job has no parameters yet. Use *Build with Parameters* afterwards. |
| Deploy stage fails with an SSH error | Check the credential ID `shopease-vm-ssh`, the username `deploy` and the pasted private key. |
| Ubuntu image download stalls | Run `use-target.cmd local` again (it resumes), or save `ubuntu-24.04.5-wsl-amd64.wsl` from releases.ubuntu.com into your Downloads folder first. |
| Build is red and the site shows an older version | The rollback worked: read the console for the failed health check or smoke test. |
| Azure pipeline stays queued | Request the free parallelism grant linked in the error message. |

## Decision records

`docs/adr/` holds four short records: Gradle as the build tool, Ansible with release folders and a symlink, an embedded H2 file database, and in-memory carts.
Later environment decisions (Java 21 for Jenkins, Jenkins on 8090 because a Windows Jenkins uses 8080, WSL2 instead of Azure VMs) are described in this README only.

## Limitations and future work

- Jenkins, the build and the application share one laptop; staging and production point to the same host.
- Jenkins polls GitHub (no webhook), and it builds on its own built-in node.
- H2 database and in-memory carts; no login, HTTPS or payment; rollback does not undo database changes.
- Future: Azure VMs with separate staging and production, GitHub webhook, container image, static analysis (SonarQube), failure notifications, blue-green releases.

## Note on older documents

`docs/SETUP.md`, `docs/COMMANDS.md` and `docs/DEMO-SCRIPT.md` were written for the original Azure-VM plan and are superseded by this README.

## Author

S Ghouse Mohiuddin (25102D020065), MCA, Mohan Babu University. Academic project.
