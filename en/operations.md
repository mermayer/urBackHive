# Operation and disaster preparedness

[Deutsch](../de/betrieb.md) · [Overview](README.md) · [Recovery](recovery.md) · [Maintenance](maintenance.md)

A confirmed cloud point protects the UrBackup backup set if the NAS fails. Rebuilding also requires a working recovery environment, access to pCloud, and the personal recovery key package. Prepare these items before an outage.

## The personal recovery kit

| Item | Purpose after an outage |
| --- | --- |
| A suitable recovery VM or installation package for a replacement NAS | Start an environment that can read the stored UrBackup point |
| Personal, protected recovery key package | Open and verify the encrypted backup |
| Access to the pCloud account and knowledge of the backup folder | Find and download a confirmed cloud point |
| Instructions and available working space | Choose between a targeted retrieval and a full rebuild and supply enough storage |

Keep a copy of the recovery kit away from the NAS, such as on protected external storage. Keep the information for unlocking the key package separately available. You can then bring access and decryption together after the loss of the original device.

The recovery kit should match the UrBackup version in use and the intended recovery environment. Review the recovery environment and instructions whenever the server changes.

**Read or continue backing up?** A read-only key package is enough to retrieve data in the recovery VM. Keep the full key package if you plan to continue backups after losing the NAS. Make sure you can also sign in to pCloud independently of the NAS. See [continuing backups on a replacement NAS](recovery.md#continue-backups-on-a-replacement-nas).

## Everyday scheduling and transfers

- Schedule capture after the usual client backup and UrBackup maintenance windows. Take any still-running client jobs into account.
- Set upload limits that suit the network load. The initial baseline can benefit from a longer upload window. Later changes can be sent against the Btrfs baseline.
- Check both the **capture time** and the **pCloud confirmation time** in the dashboard. With a slow upload, confirmation can arrive considerably later than the date and time of the captured data.
- After an interrupted transfer, resume the same job. Already confirmed segments can be reused. Pausing a job can free up the connection during a long transfer.
- Monitor available storage on the NAS and in pCloud. Older snapshots that are still needed can occupy NAS storage. Required baselines and deltas can similarly remain in pCloud.

## If a transfer stops

| Status or situation | What to do |
| --- | --- |
| UrBackup is still busy | Allow time until the configured cutoff. The same deadline applies if UrBackup becomes busy again just before capture. |
| Upload paused | Resume the same job with **Weiter**. **Abbrechen** ends the job after confirmation. |
| Waiting for pCloud confirmation | Leave the upload buffer intact. urBackHive checks whether the segment arrived. Avoid starting another copy of the same job. |
| Completion details are missing | Check the log for the last confirmed point and check free space on the NAS. A full progress bar alone cannot confirm the backup. |

## Web interface and activity log

Each profile shows its settings alongside the latest result. The activity log records scheduled rate changes, interruptions, missing file indexes and skipped source comparisons. Upload compression figures reflect the segments processed so far.

Under [Maintenance](maintenance.md), you can schedule inventory checks, read back sample files and disk image blocks, and enable email alerts. The [storage overview](btrfs.md#read-pcloud-usage) shows NAS usage, space per cloud destination and account capacity.

You can export the visible activity log as text. With configuration permissions, you can clear the log and dashboard history. The dashboard then shows active jobs and jobs completed since the reset. The last confirmed cloud point stays visible. Job data needed for resuming transfers, recovery, and retention remains available.

## Updating the UrBackup server

For a supported standalone UrBackup Docker container, the web interface can check for an update and install it after approval. The update runs while backup and capture jobs are idle. urBackHive saves the server state, checks the web interface after startup, and retains the previous state for a controlled rollback. Docker Compose installations are updated through their Compose configuration.

After a successful update, the web interface reminds you to update the recovery kit to match the new UrBackup version. The reminder stays visible until you confirm that the kit has been updated. If the state changes unexpectedly during the switch, automatic rollback may be blocked. Review the previous and current states before allowing clients to reconnect.

## When data needs to be recovered

1. Identify the computer, file, and time frame you need. Use targeted retrieval for a single lost document.
2. Check the expected recovery scope and free space before downloading. For a full failure, use a replacement environment with a separate workspace.
3. Check the recovered point and file contents after retrieval. For a full server recovery, first open the separate instance and check that its UrBackup catalog matches the restored backup data.
4. Before a production switch, retain the previous backup data and server settings for a possible rollback. Put the recovered state into production once everything needed is accessible.

[Detailed recovery paths](recovery.md) · [Set up cloud backup](backup.md)
