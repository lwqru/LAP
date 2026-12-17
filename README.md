# Study Planner — CSC 402 Semester App

**Course:** CSC 402 – Mobile Application Programming
**Student:** Shahed Al-Harbi
**Instructor:** Dr. Noura
**University:** Imam Abdulrahman Bin Faisal University – College of Science and Humanities, Jubail

Study Planner is an Android app built step by step during the semester, one lab at a time, in a single project.
It is written in **Kotlin** with **Jetpack Compose** and **Material 3**, and uses one Activity only.

---

## Labs in this repository

Each lab is one commit on the `main` branch. Open **Commits** to see the project at the end of any lab.

| Lab | Lecture topic | What was added |
|---|---|---|
| Lab 4 | Semester App Part 1 | Home screen, immutable UI state (`data class`), stateless screen, Route that owns the state, two previews |
| Lab 5 | Semester App Part 2 | Task Details screen, Navigation Compose between two screens, Share Intent |
| Lab 7 | Semester App Part 4 | `StudyTask` class, stateless `TaskItem`, `LazyColumn` with keys, done toggle with `map` + `copy`, three previews |
| Lab 8 | Lecture 8: ViewModel and coroutines | New Study Planner project (`com.example.studyplanner`): `TodayScreen`, `TodayViewModel` exposing a `StateFlow`, a `FakeTaskRepository`, coroutines for loading tasks, and a `.gitignore` |
| Lab 10 | Lecture 10: Room | Room database (`StudyDatabase`, `StudyTaskDao`, `TaskRepository`) in place of the fake repository, an add-task field, and a **Clear done** button (challenge); tasks stay saved after the app is closed |
| Lab 12 | Lecture 12: BroadcastReceiver and WorkManager | Focus banner using a `BroadcastReceiver` for airplane mode, a daily reminder with `WorkManager`, a notification channel, and the notification permission for Android 13+ |

> From Lab 8 the repository holds the Study Planner project from the lecture build guides (`com.example.studyplanner`); Labs 4, 5 and 7 (`sa.edu.iau.cshj.studyplanner`) are in the earlier commits. Lab 6 was a separate starter project and is not in this repository.

Uploads made before the single-project structure are still in the commit history with their original dates.

---

## How to run

1. Clone or download this repository.
2. In Android Studio choose **File → Open** and select the repository folder (the one that contains `app` and `settings.gradle.kts`).
3. If asked about the Gradle JVM, choose **JVM 21**.
4. Wait for Gradle Sync to finish.
5. Choose an emulator or a phone and press **Run ▶**.

Note: keep the project in a folder whose path has English letters only (for example `C:\MOBL\Repos\LAP`). Android tools fail on paths with Arabic characters.

---

## Project structure

```
app/src/main/java/...   Kotlin source (screens, state, navigation, database)
app/build.gradle.kts    App dependencies
build.gradle.kts        Project plugins
settings.gradle.kts     Project settings
gradle/                 Gradle wrapper
```

---

## AI Use & Disclosure

I used **Claude (Anthropic)** as an assistant during this semester. I am listing what it did and what I did myself.

**What Claude helped with**
- **Setup problems:** found why the Android emulator and the Kotlin compiler failed on my laptop (my Windows user folder has an Arabic name) and showed me how to move the Android SDK, AVD and Gradle folders to an English path.
- **Lab 4:** fixed two Gradle settings (Java 17 target, Gradle wrapper file) so the project would build.
- **Lab 5:** merged the Lab 5 navigation files with my Lab 4 project, corrected library versions to match the project's Kotlin version, and kept the "Mark one task done" button.
- **Lab 6:** completed the seven TODOs in the starter files and explained each one.
- **Lab 7:** drafted the Part 4 code: `StudyTask`, `TaskItem`, the `LazyColumn`, the `map` + `copy` toggle, navigation by task id and the three previews.
- **Lab 8:** wrote the project files from the Lecture 8 build guide (ViewModel, StateFlow, fake repository) and helped fix build errors (leftover template code, package and theme names).
- **Lab 10:** wrote the Room files (entity, DAO, database, repository), the add-task field and the Clear done challenge, and the test checklist.
- **Lab 12:** wrote the airplane-mode receiver, the notification channel and permission, the `ReminderWorker` with WorkManager, and the notification icon.
- **GitHub:** explained how to keep all labs in one repository with GitHub Desktop, how to write a `.gitignore`, and how to find older uploads in the commit history.

**What I did myself**
- Ran every lab in Android Studio on the emulator and checked each test listed in the lab sheet.
- Fixed errors that appeared while running and moved the code into the one project.
- Wrote the commit messages and uploaded each lab with GitHub Desktop.

**What I learned**
- Android tools fail when the Windows user folder has Arabic letters, so I moved the SDK, emulator and Gradle folders to an English path (C:\MOBL) using environment variables.
- How to read an emulator log to find why it crashed, and how to start the emulator from the command line.
- How to keep a whole semester project in one GitHub repository: each lab is a commit, a .gitignore keeps build files out, and older uploads stay in the commit history.
- Most of the Kotlin code was written with AI help.
