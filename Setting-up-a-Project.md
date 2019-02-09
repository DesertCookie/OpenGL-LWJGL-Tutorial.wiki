## Setting up a Project
In this article, you'll find instructions on how to set up an LWJGL project in Eclipse and IntelliJ IDEA, with and without build tools like Gradle.

#### Eclipse or IntelliJ (no build tools)
1. Visit [lwjgl.org](https://lwjgl.org/customize) and chose the type of release you are comfortable with. Traditionally that would be `Release` or 
`Stable`.
2. Select the following settings:
   - Mode: `ZIP Bundle`
   - Options: `Include source`, `Include JavaDoc` (always useful to have source and documentation)
   - Natives: `Windows`, `Linux`, `macOS` (if you want to go multi-platform)
   - Presets: `Minimal OpenGL` (which adds `LWJGL core`, `Assimp`, `GLFW`, `OpenAL`, `OpenGL` and `stb`)
   - Addons: `JOML` (in our case `JOML v1.9.12`)
3. Now hit `DOWNLOAD ZIP` and wait for the download to finish.
4. Extract the downloaded archive into a folder in your project, `lib` for example.
5. Optionally, you can sort the downloaded files into different folders for example, `jars`, `natives` and `licenses`.
6. **IntelliJ IDEA:**<br>
   Right-click the folders containing your jar files (libraries, sources, javadoc and natives) and hit `Add as Library...`. Chose a name like 
   `natives` or `sources` for the individual sets of jars and finish the process by clicking `OK`.<br>
   **Eclipse:**<br>
   Open the project properties by going into `Project` and hitting `Properties`. Select the option `Java Build Path` and open the tab `Libraries`. 
   Select the module path and hit `Add JARs`. Navigate to the folder containing your libraries, select the jar files and add them by clicking `OK`. 
   To add your sources and documentation extend the dependencies you just added and configure `Source attachment` and `Javadoc location` to be the 
   individual sources or javadoc jar. To add the natives first, select all files in your explorer and extract them, then add the folder containing 
   the extracted native files under `Native library location`. Hit `Apply and Close`.

#### Gradle
1. Visit [lwjgl.org](https://lwjgl.org/customize) and chose the type of release you are comfortable with. Traditionally that would be `Release` or 
`Stable`.
2. Select the following settings:
   - Mode: `Gradle`
   - Natives: `Windows`, `Linux`, `macOS` (if you want to go multi-platform)
   - Presets: `Minimal OpenGL` (which adds `LWJGL core`, `Assimp`, `GLFW`, `OpenAL`, `OpenGL` and `stb`)
   - Addons: `JOML` (in our case `JOML v1.9.12`)
3. Now hit `DOWNLOAD BUILD.GRADLE` or scroll down and copy the displayed dependencies into your existing `build.gradle` file.
4. If you haven't copied the displayed dependencies, place the downloaded `build.gradle` file in your project and refresh your Gradle project.

#### Maven
1. Visit [lwjgl.org](https://lwjgl.org/customize) and chose the type of release you are comfortable with. Traditionally that would be `Release` or 
`Stable`.
2. Select the following settings:
   - Mode: `Maven`
   - Natives: `Windows`, `Linux`, `macOS` (if you want to go multi-platform)
   - Presets: `Minimal OpenGL` (which adds `LWJGL core`, `Assimp`, `GLFW`, `OpenAL`, `OpenGL` and `stb`)
   - Addons: `JOML` (in our case `JOML v1.9.12`)
3. Not hit `DOWNLOAD POM.XML` or scroll down and copy the displayed dependencies into your existing `pom.xml` file.
4. If you haven't copied the displayed dependencies, place the downloaded `pom.xml` file in your project and refresh your Maven project.
