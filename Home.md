RuStream is a video streaming engine that is self-hosted and cross compatible.<br>
It is designed to function both as a standalone binary and as an integrated library.

<details>
<summary><strong>Download executable binary</strong></summary>
<br>

**macOS**

```shell
curl -o RuStream-Darwin-x86_64.tar.gz -LH "Accept: application/octet-stream" "https://github.com/thevickypedia/RuStream/releases/latest/download/RuStream-Darwin-x86_64.tar.gz"
```

**Linux**

```shell
curl -o RuStream-Linux-x86_64.tar.gz -LH "Accept: application/octet-stream" "https://github.com/thevickypedia/RuStream/releases/latest/download/RuStream-Linux-x86_64.tar.gz"
```

**RaspberryPi**

```shell
curl -o RuStream-RaspberryPi.tar.gz -LH "Accept: application/octet-stream" "https://github.com/thevickypedia/RuStream/releases/latest/download/RuStream-RaspberryPi.tar.gz"
```

**Windows**

```shell
curl -o RuStream-Windows-x86_64.zip -LH "Accept: application/octet-stream" "https://github.com/thevickypedia/RuStream/releases/latest/download/RuStream-Windows-x86_64.zip"
```
</details>

<details>
<summary><strong>Import as a library</strong></summary>
<br>

**Installation**

```shell
cargo add RuStream
```

**Usage**

```rust
use rustream;

#[actix_rt::main]
async fn main() {
    match rustream::start().await {
        Ok(_) => {
            println!("RuStream session terminated")
        }
        Err(err) => {
            eprintln!("Error starting rustream: {}", err)
        }
    }
}
```

> Refer to the [troubleshooting](https://github.com/thevickypedia/RuStream/wiki/Troubleshooting) section of the Wiki if there are errors during the build process.

</details>

### Limitations

RuStream allows a user to hold only ONE active session at any given time.<br>
Meaning, if a user initiates a duplicate session using the same username, the previous session becomes invalidated.
