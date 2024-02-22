> Please note all the steps below apply only for troubleshooting the build process.<br>
> If you notice any issues during run time or when triggered via executable, please raise an [issue](https://github.com/thevickypedia/RuStream/issues)

## OpenSSL

OpenSSL has been the most notorious out of all dependencies since it relies on the OS level bindings.

### macOS

1. First install it with [homebrew](https://formulae.brew.sh/formula/openssl@3) if you haven't already

```shell
brew install openssl@3
```

> Step 1 should have automatically made `openssl` be available in `/usr/local/bin` and added to the `$PATH`, if not proceed to step 2

2. Try and force brew to link openssl

```shell
brew link --force openssl
```

> At this point running `which openssl` should show openssl under /usr/local/bin. If it still doesn't solve build errors, proceed to step 3

3. Set the openssl prefix as env var explicitly

```shell
export OPENSSL_DIR="$(brew --prefix openssl)"
```

### Linux

Installing `libssl` as standalone is the only solution for Linux in case there is an error building OpenSSL.

Dependency conflicts may also raise for Linux, but the fix is same as [SIGSEGV errors]

```shell
sudo apt-get install libssl-dev
```

### Windows

- Install the latest version of the Visual Studio Installer _(even if you have VS code installed)_
- Check the boxes to install desktop development tools for Linux and windows
- Check the box to install C++ CMake tools

1. Install Visual Studio Package

```shell
mkdir \Tools
cd \Tools
git clone https://github.com/Microsoft/vcpkg.git
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg.exe install openssl:x64-windows-static
```

2. Set the environment variables for OpenSSL

###### PoweShell
```shell
$env:vcpkg_dir = $pwd.Path
$env:OPENSSL_DIR = "$env:vcpkg_dir\installed\x64-windows-static"
$env:OPENSSL_STATIC = 'Yes'
[System.Environment]::SetEnvironmentVariable('OPENSSL_DIR', $env:OPENSSL_DIR, [System.EnvironmentVariableTarget]::User)
[System.Environment]::SetEnvironmentVariable('OPENSSL_STATIC', $env:OPENSSL_STATIC, [System.EnvironmentVariableTarget]::User)
```

###### Bash
```shell
export OPENSSL_DIR="$pwd\installed\x64-windows-static"
export OPENSSL_STATIC="Yes"
export VCPKG_ROOT="$pwd\installed\x64-windows-static"
```

**References**
- [rust-openssl](https://github.com/sfackler/rust-openssl/issues/1086)
- [vcpkg](https://github.com/microsoft/vcpkg/issues/24350)

## SIGSEGV

Segmentation fault is an error signal that may occur for linux systems (especially for machines with old/low CPU cores) during build process.

1. Descope the number of code generation units during the compilation process.

```shell
export RUSTFLAGS="-Ccodegen-units=1"
```

> Reducing the number of `codegen` units may reduce memory usage during compilation but might increase compilation time because fewer tasks can be parallelized.

2. Control the overall number of concurrent compilation jobs.

```shell
cargo build -j 1
```

By default, Cargo uses the number of available CPU cores as the number of jobs. By influencing the parallelization tasks during the compilation process, the resource usage can be kept to a minimum.

> Both of these options can be used in tandem.

#### References
- https://github.com/rust-lang/cargo/issues/6489
- https://github.com/rust-lang/rust/issues/84245
- https://github.com/rust-lang/rust/issues/113612
- https://github.com/rust-lang/rust/issues/119179
- https://github.com/rust-lang/rust-analyzer/issues/4692
