Environment variables can be loaded from a `.env` file. There are custom functions in place to handle validations and parsing.

> RuStream also supports custom filename/filepath to load the env vars.<br>
> All environment variables are **case sensitive**.

<details>
<summary><strong>How to use a custom filepath to load environment variables?</strong></summary>

RuStream is capable of using any plain text file to load env vars.<br>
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

```shell
# quotes are not required
secure_session=false
workers=10

# quotes are not required, but preferred
video_source="/home/hannibal/hosted"

# quotes are mandatory
authorization='{"hannibal": "s0m3ranDomP@sswOrD"}'
file_formats='["mp4", "mov", "mkv"]'
```

> Note that the file extensions in ` file_formats` **should not** have a preceding `.` (dot) in them
