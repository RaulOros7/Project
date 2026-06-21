# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
This repo is a single Java **Swing desktop GUI** application called "Formular Produs" (a product entry form). The entry point is `ProductForm.main()` in `src/main/java/ProductForm.java`. Saving a product appends one JSON line to `product_data.json` in the working directory via the `json-simple` dependency. There are no servers, databases, or web services.

### Toolchain caveat (important)
- Build tool is the Gradle wrapper pinned to **Gradle 7.2** (`gradle/wrapper/gradle-wrapper.properties`).
- Gradle 7.2 does **not** support the VM's default OpenJDK 21. The environment is set up so that **OpenJDK 17 is the default `java`/`javac`** (via `update-alternatives`), which Gradle 7.2 supports. Do not switch the default back to 21 or builds will fail. If needed, pass `-Dorg.gradle.java.home=/usr/lib/jvm/java-17-openjdk-amd64` explicitly.

### Build / lint / test
- Build: `./gradlew build`
- Tests: `./gradlew test` (none exist yet; JUnit 5 is declared but there are no test sources).
- There is no lint plugin configured; `./gradlew check` only runs the (empty) test task.

### Running the app (GUI)
- There is no `application` plugin, so `./gradlew run` does not exist. Run the built classes directly on the classpath together with the `json-simple` jar from the Gradle cache. Example:
  ```
  CP="build/classes/java/main:$(find ~/.gradle -name 'json-simple-1.1.1.jar' | head -1)"
  DISPLAY=:1 java -cp "$CP" ProductForm
  ```
- It is a `JFrame`, so a **display is required**. In Cloud, the desktop is available at `DISPLAY=:1`; use that (or `Xvfb` for a headless virtual display).
- The app writes/appends to `product_data.json` in the current working directory when "Salvare" (Save) is clicked.
