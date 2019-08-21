## Prepare the project

Download latest [SDL2](https://libsdl.org/release/download-2.0.php) sources. Extract them, to get `SDL2-2.0.10` directory (actual version might be different).

Copy or symlink `SDL2-2.0.10` directory into `build/asgradle/mangclient/jni/SDL2`.

*Optional* Copy `SDL2-2.0.10/android-project/gradle` into mangband `build/asgradle/gradle`. If you skip this step Android Studio will download the latest version of graddle wrapper for you.

Download latest [SDL2_ttf](https://libsdl.org/tmp/SDL_ttf) sources. Extract them, to get `SDL2_ttf-2.0.15` directory (actual version might be different).

Copy or symlink `SDL2_ttf-2.0.15` directory into `build/asgradle/mangcleint/jni/SDL2_ttf`.

Copy or symlink mangband `lib` directory into mangband `build/asgradle/mangclient/src/assets/lib`.

Here's a shell script that can perform those steps for you:
```sh
# Run form mangband top-level directory.
SDL_VERSION="2.0.10"
SDL_TTF_VERSION="2.0.15"
cd build/asgradle

curl -O https://www.libsdl.org/release/SDL2-${SDL_VERSION}.tar.gz
#wget https://libsdl.org/release/SDL2-${SDL_VERSION}.tar.gz
tar -xzf SDL2-${SDL_VERSION}.tar.gz
cp -r SDL2-${SDL_VERSION}/android-project/gradle .
mv SDL2-${SDL_VERSION} mangclient/jni/SDL2

curl -O https://www.libsdl.org/tmp/SDL_ttf/release/SDL2_ttf-${SDL_TTF_VERSION}.tar.gz
#wget https://libsdl.org/tmp/SDL_ttf/release/SDL2_ttf-${SDL_TTF_VERSION}.tar.gz
tar -xzf SDL2_ttf-${SDL_TTF_VERSION}.tar.gz
mv SDL2_ttf-${SDL_VERSION} mangclient/jni/SDL2_ttf

ln -s ../../../../../../lib mangclient/src/main/assets/lib
```

## Prepare gradle

Download and install [Android Studio](https://developer.android.com/studio).

Run it, select 'Open existing project' and navigate to mangband `build/asgradle` directory.

Android Studio will prompt you to download lots of stuff, android SDK, NDK, platform-tools, etc, and will ask to accept several EULAs. Do it.

**Note:** Android Studio will also ask if you want to add some of the newly generated files to git. Don't!

After all is done, both `build` and `run` buttons should work! That's it.

You can also build from command line, by running `./gradlew build` (or `gradlew.bat`, on Windows), but you will need to prepare some environmental variables, like JAVA_HOME and ANDROID_HOME, to do so.