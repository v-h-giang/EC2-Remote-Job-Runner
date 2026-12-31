# EC2 Remote Job Runner v0.3.6

**English** · [Tiếng Việt](README.vi.md)

Run prebuilt applications on Windows or Linux EC2. Results are saved to S3 and the EC2 instance is terminated automatically. No compiler, Docker, SSH, or continuously open local terminal is required.

## Contents

- [Prerequisites](#section-prerequisites)
- [Install the prebuilt app](#section-installation)
- [AWS setup](#section-aws-setup)
- [Prepare a job](#section-prepare-job)
- [Run and download](#section-run-and-download)
- [Costs and safety](#section-costs-and-safety)
- [License](#section-license)

---

<a name="section-prerequisites"></a>

## Prerequisites

- AWS CLI v2 installed.
- An AWS account with the required IAM permissions.
- A configured and authenticated AWS CLI profile.

<a name="section-installation"></a>

## Install the prebuilt app

On Windows, extract the ZIP and run the local installer from the extracted folder:

```powershell
.\ec2-run.exe --install
```

On Linux, extract the TAR.GZ archive and run the executable (its execute permission is preserved):

```bash
tar -xzf EC2-Remote-Job-Runner-v0.3.6-linux-x64.tar.gz
./ec2-run --install
```

Use `install` instead of `--install` if preferred. It copies the native binary into the current user’s command directory, registers PATH without administrator/root access, and preserves AWS configuration. Reopen the terminal. On Linux, use APT to upgrade an installed Debian package. You can still add the extracted folder to PATH manually.
On Debian-compatible Linux, the `.deb` package installs `ec2-run` into `PATH`.
The prebuilt app does not need a local Python installation.

```text
ec2-run --version
```

For a private source installation, see [BUILD.md](BUILD.md). Python 3.11+ is required for that installation.

### Command-line help

```text
ec2-run --help
ec2-run install --help
ec2-run help
ec2-run setup --help
ec2-run submit --help
ec2-run guide
```

<a name="section-aws-setup"></a>

## AWS setup

Replace `my-aws-profile` with your actual profile name.

```text
ec2-run setup --profile my-aws-profile --region ap-northeast-1
```

> [!NOTE]
> Setup creates shared AWS resources, but does not launch EC2. A Lambda probe, API calls and storage may incur small charges. There is no recurring watchdog while idle.

Upgrading from v0.2.x or v0.3.x? Reinstall the CLI only; no AWS setup is required. From v0.1.0, rerun setup with the same profile, region and stack after all jobs and cleanup finish.

<a name="section-prepare-job"></a>

## Prepare a job

For a Windows EC2 job:

```text
ec2-run init --os windows
```

Create the app folder.

For a Linux EC2 job, use `ec2-run init --os linux` instead.

Place your executable (`main.exe` on Windows, `main` on Linux), any required libraries, and input files in app. The app folder is relative to `job.toml`. The executable must be compatible with the target OS and architecture.

> [!NOTE]
> If omitted, `job.source` now defaults to `./app` and `aws.market` defaults to `spot`. Set source explicitly if you previously used the TOML folder.

Open `job.toml` and check:

| Setting | Description |
| --- | --- |
| `job.name` | `my-job` by default; use a different name for each distinct job. |
| `job.source` | the source folder (default: `./app`). |
| `execution.command` | change it if your executable has a different filename. |
| `hardware` | choose CPU, RAM and disk requirements. |
| `aws.market` | the template selects `spot`; omitted also means `spot`. Set `on-demand` explicitly if needed. |
| `output.include` | specify the files to retain. |
| `budget.max_compute_usd` | maximum estimated compute cost. |
| `checkpoint.enabled` | enable periodic output backup if needed. |

### Example output selection

```toml
[output]
include = ["result_*", "*.log"]
exclude = ["*.exe", "*.dll"]
changed_only = false
delete_after_download = true
```

Edit the existing output section, rather than adding another one. These patterns match files at the app root; use `**/result_*` for recursive matching. Checkpoints use the same output filters. The default OpenMP setting is commented out.

<a name="section-run-and-download"></a>

## Run and download

```text
ec2-run plan job.toml
ec2-run submit job.toml
```

> [!IMPORTANT]
> Plan checks the configuration and estimates cost without launching an EC2 instance. Submit incurs AWS charges. Wait for `SUBMITTED` before closing the terminal or shutting down your PC.

Use the name in `job.toml`:

```text
ec2-run list
ec2-run history my-job
ec2-run status my-job
ec2-run get-result my-job
ec2-run get-checkpoint my-job
ec2-run logs my-job
ec2-run cleanup
```

Get-result downloads the newest retained final result for the named job. Failed or timed-out jobs may have partial results; a warning is displayed. Run ID is optional. Results are saved in `results/NAME/RUN_ID/result/output/`.

> [!IMPORTANT]
> Cancel a running job with `ec2-run cancel my-job`. It terminates EC2 and may lose unsaved output. Cleanup only audits resources; it does not bulk-delete them.

If no files match the final output filters, check the logs. A previously saved checkpoint remains available for that run.

> [!NOTE]
> The final archive is deleted from S3 after checksum verification and successful local extraction by default. Set `output.delete_after_download = false` before submission, or add `--keep-s3` to `get-result`, to retain it. Checkpoints and small metadata remain.

To delete the newest run and its retained data, use:

```text
ec2-run delete-result my-job --yes
```

Use `--run-id` only to select a different run. Deletion waits for confirmation that the instance, its volumes, the input files and the watchdog have been cleaned up.

<a name="section-costs-and-safety"></a>

## Costs and safety

- Template: Spot, at least 2 vCPUs and 8 GiB RAM, 40 GiB disk, a six-hour app timeout, and a USD 2 compute estimate limit. Actual costs and available capacity vary; always run plan.
- **The budget is not a hard billing cap.** Bootstrap, teardown, EBS, IP, S3, requests, logs and data transfer may add costs.
- Spot can be interrupted. Checkpoints save selected files, not live process memory; automatic resume is not supported.
- The watchdog removes per-run resources after completion or a deadline. S3 results remain until downloaded or explicitly deleted; shared setup resources remain; verify cleanup when needed.
- Run only trusted executables. The shared EC2 IAM role can access other job prefixes in the same bucket. Never put credentials or secrets in the source folder or `job.toml`.
- Offline tests pass; live AWS and Windows execution have not been verified. Run a short smoke test first.

[AWS EC2 pricing](https://aws.amazon.com/ec2/pricing/on-demand/) - [S3 pricing](https://aws.amazon.com/s3/pricing/)

<a name="section-license"></a>

## License

Proprietary freeware. Free for personal and commercial use. See [LICENSE](LICENSE).
