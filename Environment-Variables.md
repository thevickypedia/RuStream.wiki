Environment variables can be loaded from a `.env` file. There are custom parsers in place for validating and parsing.

> RuStream supports custom filename to load the env vars.<br>
> All environment variables are case sensitive.

<details>
<summary><strong>How to use a custom filename to load environment variables?</strong></summary>

RuStream is capable of loading any plain text file at any path to load env vars from.<br>
To use a custom file (_other than `.env`_) please set the filepath as env var `env_file` before triggering RuStream

```shell
export env_file="/home/secrets/custom_env_file"
./rustream  # If initiated using binary
cargo run  # If initiated using crate
```

</details>

---

Environment variables are parsed as JSON strings, so quote them appropriately.

**For example**

```text
// quotes are not required
secure_session=false
workers=10

// quotes are not required, but preferred
video_source="/home/hannibal/hosted"

// quotes are mandatory
authorization='{"hannibal": "s0m3ranDomP@sswOrD"}'
file_formats='["mp4", "mov", "mkv"]'
```

> Note that the items in file formats should not have a `.` (dot) in them
