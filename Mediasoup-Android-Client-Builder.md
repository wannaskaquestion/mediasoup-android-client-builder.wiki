The project with scripts to simplify the build of Mediasoup client with WebRTC for Android OS.

## Build
You need to run the main script file `./0_launch_building_android_mediasoup_client.sh` to build Mediasoup Android Client

The entire build process looks like this:
* Install build dependencies 
* Download WebRTC sources 
* Build WebRTC 
* Download [Mediasoup-client-android](https://github.com/foxaice/mediasoup-client-android) sources 
* Download Android SDK dependencies 
* Final build

<br/>

The result of a successful build will be in the `output` directory
```bash
./output/mediasoup-client-release.aar
./output/mediasoup-client-debug.aar
./output/libwebrtc.aar
```

## Integration
To integrate Mediasoup Android Client to any project you should add `libwebrtc.aar` and `mediasoup-client-release.aar` to the project.

## Project composition
`0_launch_building_android_mediasoup_client.sh` - The main script contains the build constants and launches other scripts.

`1_install_prebuild_dependencies.sh` - Downloads dependencies needed for build.

`2_inject_prebuild_dependencies.sh` - Injects dependencies at build time.

`3_get_webrtc_android_sources.sh` - Downloads WebRTC sources.

`4_checkout_webrtc_working_branch.sh` - Selects a specific WebRTC version. The list of WebRTC versions can be found at [link](https://chromiumdash.appspot.com/branches)

`5_build_webrtc.sh` - Builds WebRTC.

`6_get_actual_android_mediasoup_client_version.sh` - Downloads Mediasoup-client-android sources.

`7_inject_webrtc_dependencies_to_android_mediasoup_client.sh` - Injects WebRTC sources into Mediasoup-client-android project.

`8_get_android_sdk_dependencies.sh` - Downloads Android SDK dependencies.

`9_build_android_mediasoup_client.sh` - The final build script.


## Additional Information
Build tested and works on [Ubuntu 20.04.4 LTS](https://releases.ubuntu.com/20.04/)

[List of WebRTC versions](https://chromiumdash.appspot.com/branches) 