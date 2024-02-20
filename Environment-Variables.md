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