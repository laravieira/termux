## Termux HomeBox
To run HomeBox on Termux you need to consider 2 points:
1. Go default DNS doesn't work on android, so you need to build HomeBox from source
2. Building HomeBox requires Android NDK of your Android version

### Build from source
To build HomeBox for Termux I recomend an external system. I choose Debian on WSL.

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

Make sure you have on the linux machine the same Go version as your Termux, in my case is 1.26.3:
```shell
sudo apt remove golang golang-go -y

wget https://go.dev/dl/go1.26.3.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.26.3.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
go version
```

Clone the HomeBox repository and build
```shell
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install 22
nvm use 22
corepack enable
git clone https://github.com/sysadminsmedia/homebox.git
cd homebox
git fetch --tags
git checkout "$(git tag --sort=-v:refname | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | head -1)"
```
Build the frontend
```shell
cd frontend
pnpm install --frozen-lockfile
pnpm build
```
Append frontend on the backend build
```shell
rm -rf ../backend/app/api/static/public
mkdir -p ../backend/app/api/static
cp -r .output/public ../backend/app/api/static/public
cd ../backend
```
Build backend
```shell
go mod download
GOOS=android GOARCH=arm64 CGO_ENABLED=1 CC=$CC CXX=$CXX \
go build -trimpath \
  -tags nodynamic \
  -ldflags "-s -w \
    -X main.version=$(git describe --tags --always) \
    -X main.commit=$(git rev-parse HEAD) \
    -X main.buildTime=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -o ../build/homebox-android-arm64 ./app/api
```
After build, you can transfer the file to your phone
```shell
scp -P 8022 ../build/homebox-android-arm64 [phone-ip]:~/projects/homebox/homebox
```
You can than run homebox on your phone
```shell
pkg install glibc-repo glibc-runner -y
cd ~/projects/homebox
chmod +x homebox
./homebox
```

### Environment Variables
```bash
HBOX_MODE=production
HBOX_WEB_PORT=7745
HBOX_WEB_HOST=0.0.0.0
HBOX_WEB_MAX_UPLOAD_SIZE=100
HBOX_WEB_READ_TIMEOUT=10s
HBOX_WEB_WRITE_TIMEOUT=10s
HBOX_WEB_IDLE_TIMEOUT=30s
HBOX_STORAGE_CONN_STRING=file:///./
HBOX_STORAGE_PREFIX_PATH=/.data
HBOX_LOG_LEVEL=info
HBOX_LOG_FORMAT=json

HBOX_MAILER_HOST=
HBOX_MAILER_PORT=
HBOX_MAILER_USERNAME=
HBOX_MAILER_PASSWORD=
HBOX_MAILER_FROM=

HBOX_DATABASE_DRIVER=postgres
HBOX_DATABASE_HOST=localhost
HBOX_DATABASE_PORT=5432
HBOX_DATABASE_USERNAME=homebox
HBOX_DATABASE_PASSWORD=[password]
HBOX_DATABASE_DATABASE=homebox
HBOX_DATABASE_SSL_MODE=disable

HBOX_OPTIONS_ALLOW_REGISTRATION=true
HBOX_OPTIONS_ALLOW_ANALYTICS=true
HBOX_OPTIONS_GITHUB_RELEASE_CHECK=true
HBOX_OPTIONS_ALLOW_LOCAL_LOGIN=true
HBOX_OPTIONS_TRUST_PROXY=true
HBOX_SEARCH_DRIVER=database
HBOX_AUTH_API_KEY_PEPPER= # openssl rand -base64 48
```

### Database configuration
```sql
CREATE EXTENSION IF NOT EXISTS unaccent;
```

### Enable as service
```shell
mkdir -p $PREFIX/var/service/homebox/log
ln -sf $PREFIX/share/termux-services/svlogger $PREFIX/var/service/homebox/log/run
touch $PREFIX/var/service/homebox/run
chmod +x $PREFIX/var/service/homebox/run
```
`$PREFIX/var/service/homebox/run`
```shell
#!/data/data/com.termux/files/usr/bin/sh
cd ~/projects/homebox
exec 2>&1
HBOX_MODE=production \
HBOX_WEB_PORT=7745 \
HBOX_WEB_HOST=0.0.0.0 \
HBOX_WEB_MAX_UPLOAD_SIZE=100 \
HBOX_WEB_READ_TIMEOUT=10s \
HBOX_WEB_WRITE_TIMEOUT=10s \
HBOX_WEB_IDLE_TIMEOUT=30s \
HBOX_STORAGE_CONN_STRING=file:///./ \
HBOX_STORAGE_PREFIX_PATH=/.data \
HBOX_LOG_LEVEL=info \
HBOX_LOG_FORMAT=json \
HBOX_MAILER_HOST= \
HBOX_MAILER_PORT= \
HBOX_MAILER_USERNAME= \
HBOX_MAILER_PASSWORD= \
HBOX_MAILER_FROM= \
HBOX_DATABASE_DRIVER=postgres \
HBOX_DATABASE_HOST=localhost \
HBOX_DATABASE_PORT=5432 \
HBOX_DATABASE_USERNAME=homebox \
HBOX_DATABASE_PASSWORD= \
HBOX_DATABASE_DATABASE=homebox \
HBOX_DATABASE_SSL_MODE=disable \
HBOX_OPTIONS_ALLOW_REGISTRATION=true \
HBOX_OPTIONS_ALLOW_ANALYTICS=true \
HBOX_OPTIONS_GITHUB_RELEASE_CHECK=true \
HBOX_OPTIONS_ALLOW_LOCAL_LOGIN=true \
HBOX_OPTIONS_TRUST_PROXY=true \
HBOX_SEARCH_DRIVER=database \
HBOX_AUTH_API_KEY_PEPPER= \
cd $HOME/projects/homebox \
./homebox
```
Enable the service and start it
```shell
sv enable homebox && sv up homebox
```
