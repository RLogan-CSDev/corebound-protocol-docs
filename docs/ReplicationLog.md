# Corebound Protocol - Replication Log

> **Version:** 0.1.0 | **Last Updated:** 2026-12-18 | **Author:** Robert Logan

> **Status:** In-Progress

*This document serves as the method and design details in how various tools and systems were implemented into the project. This document is directly subordinate to the [Technical Design Documentation](TechnicalDesign.md) with reference links to official online documentation sites for further investigation as needed.*

---

## Table of Contents

1. [Build Scheme](#1-build-scheme)
2. [CI/CD](#2-continuous-integration--continuous-deployment)

---

## 1. Build Scheme
CMake is used to enable cross-platform builds for Corebound Protocol. Implementing CMake was done simultaneously with the CI/CD integration.

### 1.1 Methodology
#### Creating a CMake-Based Project
1. Choose the CMake template when creating a new project in Visual Studio 2022.
2. The `CMakeLists.txt` file should generate with some initial text that can be commented out or deleted as the situation dictates.
3. For SFML, use the following text:
```
include(fetchContent)
FetchContent_Declare(SFML
    GIT_REPOSITORY      https://github.com/SFML/SFML.git
    GIT_TAG             3.1.0
    GIT_SHALLOW         ON
    EXCLUDE_FROM_ALL
    SYSTEM)
FetchContent_MakeAvailable(SFML)
```
4. Push the project to GitHub and pull / clone it on Fedora (this depends on build processing and/or CI/CD)

#### Download Required Packages
**Note:** SFML acknowledges the packages and commands are specific to Debian-based distributions. So, for Fedora, the package names and commands differ from official SFML documentation. Using the Fedora Package Manager Lookup site, I confirmed that the packages were similar. Some of the packages were excluded despite SFML stating that they were needed. This is due to how the packages are built with Red Hat Enterprise Linux (RHEL) package managers.
> sudo dnf install git cmake ninja-build gcc-c++ libXrandr-devel libXcursor-devel libXi-devel systemd-devel freetype-devel flac-devel libvorbis-devel mesa-libGL-devel mesa-libEGL-devel


### 1.2 References
- [CMake Linux Package Requirements](https://sfml-dev.org/tutorials/3.1/getting-started/cmake/#requirements)
- [Fedora Package Manager Lookup](https://packages.fedoraproject.org)
- [Disabling Modules in CMake](https://www.sfml-dev.org/tutorials/3.0/getting-started/build-from-source/#configuring-your-sfml-build)

### 1.3 Troubleshooting / Lessons Learned
- **Disable unnecessary and unused library modules.** After successfully implementing the Jenkins pipeline into this project, one of the builds had produced an error during the building process. The error involved the networking module in the SFML library. So, inside my CMake file, I had to add a line that disabled the network module. I also disabled other modules that were not being used either.
- **Game code compatibility.** The logging system that I use within my source code did not allow the game to compile on a Linux kernel as evidenced by the build stage failing. Since the source code was built on a Windows 11 computer, the compiler used windows-compatible function calls. However, by adding a preprocessor directive and changing the applicable function name, the game is now able to compile based on different operating systems.

---

## 2. Continuous Integration & Continuous Deployment
Jenkins and Pipeline as Code is used to automate the building, testing, and version-controlled deploying of each build for Corebound Protocol.

### 2.1 Replication Steps
#### Installing Jenkins on Fedora 45
1. `sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo`
2. `sudo dnf upgrade`
3. `sudo dnf install fontconfig java-21-openjdk`
4. `sudo dnf install jenkins`
5. `sudo systemctl daemon-reload`

#### Starting Jenkins
1. `sudo systemctl enable jenkins` (this allows the Jenkins server to start on boot)
2. `sudo systemctl start jenkins`
3. `sudo systemctl status jenkins` (verify previous commands worked)

#### Unlocking Jenkins
1. In the terminal, use the command `sudo cat /var/lib/Jenkins/secrets/initialAdminPassword` to reveal the password needed. Copy this password.
2. Using the IP address of the Fedora system, navigate to http://{FEDORA_IP}:8080.
3. After the *Unlock Jenkins* page appears, paste the initial admin password in the *Administrator password* field. Click *Continue*.
4. In the *Customize Jenkins* page, click the *Install suggested plugins* option.
5. In the *Create First Admin User* page, type the desired username, password, and email in the respective fields. Click *Save and finish*.
6. After the *Jenkins is ready* page appears, click *Start using Jenkins*. If need be, refresh the page or click *Restart* if prompted with *Jenkins is almost ready!*. ***NOTE*: You can click the option for skipping instance configurations for the Jenkins URL.**
7. Log in using the previously created credentials.

#### Linking a Private GitHub Repository
*This step is drastically simplified if linking a public repository instead.*
1. Generate public and private keys: `ssh-keygen -t ed25519 -C "jenkins-fedora" -f ~/jenkins_coreboundprotocol -N ""`
*This command places the public and private keys inside the /home/{username} directory*
2. Expose the public key: `cat jenkins_coreboundprotocol_key.pub`
3. Copy the key. Navigate to the private GitHub repository. **First ensure that the private repo was created using SHA1 instead of SHA256. See [Troubleshooting / Lessons Learned below](#23-troubleshooting--lessons-learned).** Go to `Settings`, `Deploy keys`, `Add deploy key`. Add a title and paste the key in the appropriate fields. **Do not allow write access unless it is required. This maintains Principle of Least Privilege.**
4. Expose the private key: `cat jenkins_coreboundprotocol_key`
5. Copy the key. Navigate to the Jenkins UI. Click the `gear icon` that appears in the top-right of the screen. Go to `Credentials`, `System`, `Global credentials`, `Add Credentials`. Click the `SSH Username with private key` option.
6. Set the ID to `corebound-protocol-jenkins` and Username to `git`. Paste the full private key. **Ensure that the header and footer is included and that each line is broken based on the output from the cat command. If SSH connection fails between GitHub and the Jenkins server, come back here to ensure private key was pasted properly.**
7. Navigate back to the main Jenkins UI. Click the `gear icon` in the top-right. Go to `Security`, `Git Host Key Verification Configuration`. Choose `Manually provided keys`.
8. Since the ed25519 fingerprint was used for SSH key generation, copy this key: `AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl`. Paste this key in the appropriate field.

#### Creating the Jenkinsfile
This step is arbitrary and depends completely on the project. Since this repository is a documentation-based repository, I will not be revealing the contents of my Jenkinsfile here. However, to add a Jenkinsfile to a project, the process is simple:
> Inside the project's root directory, add a new file simply called `Jenkinsfile`. There is no file extension.

#### Creating the Jenkins Pipeline
1. In the Jenkins UI, click `New Item` and give the name `Corebound-Protocol`. Click `Pipeline` and `OK`.
2. Add a brief description. Scroll down to the `Pipeline` section and change the definition to `Pipeline-script from SCM`.
3. Set `SCM` to `Git`.
4. Set the repository URL to `git@github.com:{YOUR-GITHUB-PROFILE-NAME}/{YOUR-PRIVATE_REPO}.git`
5. Set the credentials to `git` that was created previously. Set `Branch` to `*/main` (or to the desired branch).
6. Leave the `Script Path` as `Jenkinsfile`. **This would only change if you called the Jenkinsfile something else.**
7. Click `Save` and `Build Now`.

### 2.2 References
- [Jenkins Install Process on Fedora](https://jenkins.io/doc/book/installing/linux/#fedora)
- [GitHub's SSH Key Fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints)
- [Jenkins SHA256 Problem](https://github.com/jenkinsci/git-client-plugin/issues/1687)

### 2.3 Troubleshooting / Lessons Learned
- **Ensure hashing algorithms are the same with every system involved.** My private GitHub repository was initially created using the SHA256 algorithm. The Jenkins git plugin only supports SHA1. This was problematic and did not allow the Jenkins server to pull the private repo to run the stages in my pipeline. According to the official Jenkins GitHub repository, this problem has been documented with no plan to update the git plugin for SHA256 compatibility. So, the **solution** was to recreate my private repo using the SHA1 algorithm instead by deleting the incompatible repo. To ensure that the project is hashed using SHA1, include the object format (`git init --object-format=sha1`) during the git initialization process. One downside to this was that the commit history was gone. However, given that the project was in it's earlier stages with other forms of documentation present in this repository, I was willing to tolerate that risk.
- **Ensure that keys that need to be reused are removed from repos before deleting them.** In an effort to triage the above problem, I inadvertently deleted a repository that still contained the SSH key linked to the Jenkins server. Since GitHub does not "let go" of that key for some time (if at all), I had to recreate new public and private keys for the Jenkins server following the same steps as above.
