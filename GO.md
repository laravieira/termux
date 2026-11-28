## Termux Go Apps
To run Go on Termux you need to consider 2 points:
1. Go default DNS doesn't work on android, so you need to build any go application from source
2. Building Go application requires Android NDK of your Android version

### Build from source
To build go aaplication for Termux I recomend an external system. I choose Debian on WSL.

##### Download and install Android compilers
Get the commandlinetools zip on [this page](https://developer.android.com/studio?utm_source=chatgpt.com#command-tools)
```shell
sudo apt install openjdk-17-jdk unzip -y
mkdir -p $HOME/Android/Sdk
mkdir -p $HOME/Android/Sdk/cmdline-tools
cd /tmp

wget https://dl.google.com/android/repository/commandlinetools-linux-14742923_latest.zip
unzip commandlinetools-linux-*.zip
mv cmdline-tools $HOME/Android/Sdk/cmdline-tools/latest

export ANDROID_HOME=$HOME/Android/Sdk
export ANDROID_SDK_ROOT=$ANDROID_HOME
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools

source ~/.bashrc
sdkmanager --version
yes | sdkmanager --licenses
sdkmanager "platforms;android-30" "build-tools;30.0.3" "platform-tools" "ndk;27.0.12077973"

export NDK=$HOME/Android/Sdk/ndk/27.0.12077973
export TOOLCHAIN=$NDK/toolchains/llvm/prebuilt/linux-x86_64/bin
export CC=$TOOLCHAIN/aarch64-linux-android30-clang
export CXX=$TOOLCHAIN/aarch64-linux-android30-clang++
```
###### The Android compiler version needs to match your Android device

Make sure you have on the linux machine the same Go version as your application requires, in my case is 1.26.3:
```shell
sudo apt remove golang golang-go -y

wget https://go.dev/dl/go1.26.3.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.26.3.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
go version
```

### Building your application
Everytime you need to re-export the envs or save then on the .bahsrc:
```shell
export ANDROID_HOME=$HOME/Android/Sdk
export ANDROID_SDK_ROOT=$ANDROID_HOME
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
export NDK=$HOME/Android/Sdk/ndk/27.0.12077973
export TOOLCHAIN=$NDK/toolchains/llvm/prebuilt/linux-x86_64/bin
export CC=$TOOLCHAIN/aarch64-linux-android30-clang
export CXX=$TOOLCHAIN/aarch64-linux-android30-clang++
```
Then use the build command with these prefix:
```shell
GOOS=android GOARCH=arm64 CGO_ENABLED=1 CC=$CC CXX=$CXX go build -o [output-bin-path] [go.main-path]
```