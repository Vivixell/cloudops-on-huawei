# CloudOps on Huawei

Technical guides, explainers and research on running things on Huawei Cloud. Where an entry includes commands, it explains **what each step is for**, not just what to type, so you can adapt it when your situation differs from the example.

These are working notes from hands-on work, written to be useful to anyone who lands here.

## Contents

| Topic | Service | What it covers |
| --- | --- | --- |
| [Initialize, Mount and Expand an EVS Disk on Linux](guides/evs-disk-mount-linux/README.md) | EVS, ECS | Partitioning, formatting and mounting a new data disk, handling snapshot-restored disks, persisting mounts across reboots, expanding a disk, and combining disks with LVM. |
| [Mount SFS Turbo File Storage on Linux and Windows Server](guides/sfs-turbo-mount-linux-windows/README.md) | SFS Turbo, ECS, VPC | How SFS Turbo differs from EVS, mounting a shared file system on Linux and Windows Server, mount options explained, persistence on Linux, why Windows and Linux disagree about file permissions, and what differs across OS versions. |


*New entries are added as I build, test and document them.*

## How Entries Are Written

- **Why before how.** Entries explain the reasoning behind a step or a design choice, so you understand it instead of memorizing it.
- **Options, not just one path.** Where there are real alternatives, they're listed with trade-offs.
- **Destructive steps are flagged.** Anything that can erase data or cause cost is clearly marked.
- **Placeholders are examples.** Device names, IDs, IPs and folder names are samples. Substitute your own and confirm them before running anything.

## Notes

- Commands and behavior can differ by operating system, distribution and service version. Each entry states what it applies to.
- Cloud resources cost money. Entries that create resources end with cleanup steps.
- This is an independent project and is **not affiliated with or endorsed by Huawei**. Always check the [official Huawei Cloud documentation](https://support.huaweicloud.com/intl/en-us/) for the latest service behavior and limits.

## Feedback

Spotted a mistake or have a suggestion? Open an issue or pull request.

## Author

**Victor Robin Okon**: [GitHub](https://github.com/Vivixell) · [LinkedIn](https://linkedin.com/in/victorrobino)

## License

See [LICENSE](LICENSE).