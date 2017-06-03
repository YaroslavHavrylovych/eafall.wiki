## Preconditions
You need to have downloaded 
[Java](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html),
[Android SDK](https://developer.android.com/studio/index.html),
[git](https://git-scm.com/) and maybe some other corresponding tools. 

## Download
Project is used submodules, so if you wouldn't load them build will fail. On most system (I'm using git 2.11) next would work:

```
git clone --recursive git@github.com:YaroslavHavrylovych/eafall.git
```

## Build
Once project is loaded you could build with

```
./gradlew clean assembleDebug
```

## Run
Just find built *apk* file and run it on device or emulator :)
