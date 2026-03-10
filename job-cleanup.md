# DataStage Job Run Retention and Cleanup

Job run logs and artifacts are stored in the file-api-claim PVC at `/mnt/asset_file_api/projects/<PROJECT_ID>/assets/job_run/log` within the asset-files-api pod. Over time, the number of files in this location continues to grow, and if they are not cleaned up properly, the storage can eventually fill up.

In DataStage versions CPD 5.3.1 and earlier, the default project job run retention is set to "No limit". This means job run logs accumulate indefinitely, leading to storage issues.

To properly manage job run retention in DataStage, follow these steps in this order:

### Step 1: Cleanup Existing Job Runs

Use the `pruneJobs.sh` script to remove old job runs from existing jobs. This process may take several hours depending on the number of runs in each job. Run this script during a maintenance window when no jobs are scheduled, as it may impact job run performance. Script will retry Failed operations up to 3 times.

### Command Syntax

```
pruneJobs.sh <PROJECT_NAME> --keep-runs <number> [OPTIONS]
pruneJobs.sh <PROJECT_NAME> --keep-days <number> [OPTIONS]
```

### Available Options

```
--keep-runs <number>     Number of most recent job runs to keep (mutually exclusive with --keep-days)
--keep-days <number>     Keep job runs from the last N days (mutually exclusive with --keep-runs)
--job "<JOB_NAME>"       Prune a specific job only (mutually exclusive with --input-file). This field is optional
--input-file <file>      File containing list of job names, one per line (mutually exclusive with --job). This field is optional
--save-failures          Save failed job names to logs/failed_<PROJECT>_<timestamp>.txt. This field is optional
--threads <number>       Number of parallel threads to use (default: 5). This field is optional

```

### Usage Examples

Prune all jobs in a project:

```
pruneJobs.sh MyProject --keep-runs 10
pruneJobs.sh MyProject --keep-days 30
```

Prune a single job:

```
pruneJobs.sh MyProject --job "RowgenToPeek.DataStage job" --keep-runs 5
pruneJobs.sh MyProject --job "RowgenToPeek.DataStage job" --keep-days 7
```

Prune multiple jobs from a file:

```
pruneJobs.sh MyProject --input-file jobs_list.txt --keep-runs 10
pruneJobs.sh MyProject --input-file jobs_list.txt --keep-days 30
```

Save failed jobs to a log file:

```
pruneJobs.sh MyProject --keep-runs 10 --save-failures
pruneJobs.sh MyProject --job "RowgenToPeek.DataStage job" --keep-days 7 --save-failures
```

Combine options:

```
pruneJobs.sh MyProject --input-file jobs_list.txt --keep-runs 5 --save-failures
pruneJobs.sh MyProject --job "RowgenToPeek.DataStage job" --keep-days 7 --save-failures --threads 10
```


Ex: Run the script with keep-runs 10 option on whole project. If the threads is not specified, default it will use 5.

```
pruneJobs.sh DSTest_cleanup --keep-runs 10
Found 23 jobs.
...
Pruning: RowgenToPeek.DataStage job
Found 1 jobs to process.
successfully issued delete on RunID: d13b3c4a-f05b-4bbf-98c0-5b30ab40f335
successfully issued delete on RunID: 6ea2e4cd-ff04-467e-95f8-a6f885615fa6
successfully issued delete on RunID: 7f8a0593-e74d-402f-a299-9c44c4daabca
successfully issued delete on RunID: 77b47bd4-d0e0-4bde-b0dd-8895f43ec308
successfully issued delete on RunID: f17097b0-3ff7-4c43-aa8d-f344feef148c
successfully issued delete on RunID: 9e04e111-6821-4523-bdba-1a3fecd21fbf
successfully issued delete on RunID: be6579a3-00e8-4a05-8fe2-a710086543f7
successfully issued delete on RunID: 14282c1f-8841-452a-92ce-fa994365dfc9
successfully issued delete on RunID: 3ea7a7c5-13c5-412f-87a7-1de5cfda5282
successfully issued delete on RunID: af8d80a0-53db-4de2-89dc-c338a7f87341
successfully issued delete on RunID: 0f6eb765-16d5-435b-8c88-2bc9d6e2ffb5
successfully issued delete on RunID: 9d877436-3bd4-41cb-a2a7-bbf5d0ce6958
successfully issued delete on RunID: 0495a9b7-857d-4bc0-b7b2-180d5fe8102c
successfully issued delete on RunID: 3d4da4d1-f6f7-4fed-b1f2-e425fa4348f2
successfully issued delete on RunID: bfb8da0a-2600-41c8-9ccd-b157e4bd7c78
successfully issued delete on RunID: 5dba10f2-3555-496c-bcbc-461924002f6e
successfully issued delete on RunID: 730f8559-c68f-4d45-978f-3c2f18e5c7f7
successfully issued delete on RunID: 603085c0-140a-4d52-bcec-4a39dbf7f1f0
successfully issued delete on RunID: e25f5680-ca50-4441-88aa-c938ab3072bd
successfully issued delete on RunID: 76706dc7-16f5-4626-a2d6-c2d1dbe9f7f3
successfully issued delete on RunID: 0cdafccb-f080-49f1-8fa5-e2017d18c7aa
successfully issued delete on RunID: 3c8e1f2f-ee7b-4a0b-b6f4-6a4a1a6e1035
successfully issued delete on RunID: 023cadc1-94a8-47b9-88dd-72457407df62
successfully issued delete on RunID: 791ab99d-03bf-48d1-ae98-4df8ed843da1
successfully issued delete on RunID: e3d6f93d-bdc2-4d2b-aeb9-7724d32d025f
successfully issued delete on RunID: 53888d04-925d-4986-a220-dac729565eee
successfully issued delete on RunID: 7d25d234-4c11-42d4-8aaa-ceead3b12025
successfully issued delete on RunID: 907421b1-d2a3-46a6-85c9-8c17576e4e0a
successfully issued delete on RunID: b6f82145-b5e4-4f3b-83f5-775c190a420b
successfully issued delete on RunID: 86153dae-d3b6-4036-9247-db5c94bafc1e
successfully issued delete on RunID: 78411416-2733-4d73-a08e-5c26372fbeb4
successfully issued delete on RunID: b215a923-b8b5-473f-8594-d269d9c8a963
successfully issued delete on RunID: 6608b30e-ca51-439f-938a-27733603f8f3
successfully issued delete on RunID: ff5d996a-6d00-4cf6-9223-2e7f5b60775b
successfully issued delete on RunID: a5cf0b37-7f23-4538-9ca3-c749b50ab8c1
successfully issued delete on RunID: 5969ea38-f851-4441-8b62-c24b248b9887
successfully issued delete on RunID: b0ae66f3-c40e-423f-9f77-557f639d228f
successfully issued delete on RunID: bfc5bc3a-4af1-45c4-afbd-175803da63b2
successfully issued delete on RunID: f397a9ee-75d3-4403-a0a6-a5ae321b051d
successfully issued delete on RunID: cdcdd49c-f381-45bd-8683-85db1efe8536
successfully issued delete on RunID: 292abb93-0a40-418c-ada9-d1b716fc3db3
Successfully completed processing Job: RowgenToPeek.DataStage job(e9ebbb58-1970-4f24-84e9-b7913f19c0cf)

Status code = 0


========= SUMMARY =========
Project        : DSTest_cleanup
Mode           : --keep-runs 10
Total Jobs     : 23
Successful     : 23
Failed         : 0
Retry Attempts : 0
```

Before pruning, this job has 51 runs.

![Job Runs UI](jobrunsUI.png)

After prune the job will have 10 runs.

![Job Runs UI After Cleanup](jobrunsUIaftercleanup.png)

### Step 2: Set Retention Policy for Existing Jobs

Use the `jobRunHistoryRetention.sh` script to configure retention policies for existing jobs.

### Step 3: Update Project Default Retention Policy

Update the project default job run retention policy to the desired value for all future jobs created in the project.

Changes to project default retention settings apply only to newly created jobs. Existing jobs are not affected by default retention changes.

---

## Script 1: pruneJobs.sh

Use the `pruneJobs.sh` script to clean up existing job runs.

Prerequisites: `cpdctl` must be configured before running the script.

### Command Syntax

```
pruneJobs.sh <PROJECT_NAME> --keep-runs <number> [OPTIONS]
pruneJobs.sh <PROJECT_NAME> --keep-days <number> [OPTIONS]
```

### Available Options

```
--keep-runs <number>     Number of most recent job runs to keep (mutually exclusive with --keep-days)
--keep-days <number>     Keep job runs from the last N days (mutually exclusive with --keep-runs)
--job "<JOB_NAME>"       Prune a specific job only (mutually exclusive with --input-file). This field is optional
--input-file <file>      File containing list of job names, one per line (mutually exclusive with --job). This field is optional
--save-failures          Save failed job names to logs/failed_<PROJECT>_<timestamp>.txt. This field is optional
--threads <number>       Number of parallel threads to use (default: 5). This field is optional

```

### Usage Examples

Prune all jobs in a project:

```
pruneJobs.sh MyProject --keep-runs 10
pruneJobs.sh MyProject --keep-days 30
```

Prune a single job:

```
pruneJobs.sh MyProject --job "RowgenToPeek.DataStage job" --keep-runs 5
pruneJobs.sh MyProject --job "RowgenToPeek.DataStage job" --keep-days 7
```

Prune multiple jobs from a file:

```
pruneJobs.sh MyProject --input-file jobs_list.txt --keep-runs 10
pruneJobs.sh MyProject --input-file jobs_list.txt --keep-days 30
```

Save failed jobs to a log file:

```
pruneJobs.sh MyProject --keep-runs 10 --save-failures
pruneJobs.sh MyProject --job "RowgenToPeek.DataStage job" --keep-days 7 --save-failures
```

Combine options:

```
pruneJobs.sh MyProject --input-file jobs_list.txt --keep-runs 5 --save-failures
pruneJobs.sh MyProject --job "RowgenToPeek.DataStage job" --keep-days 7 --save-failures --threads 10
```

### Script Features

- Automatic retry: Failed operations are retried up to 3 times
- Failure tracking: Use `--save-failures` to save failed job names to a log file in the `logs/` directory
- Input file updates: When using `--input-file`, the file is automatically updated with only failed jobs after execution
- Validation: Ensures positive integer values for retention parameters

---

## Script 2: jobRunHistoryRetention.sh

Use the `jobRunHistoryRetention.sh` script to configure retention policies for existing jobs.

Prerequisites: `cpdctl` must be configured before running the script.

### Command Syntax

```
jobRunHistoryRetention.sh <PROJECT_NAME> --runs <number> [OPTIONS]
jobRunHistoryRetention.sh <PROJECT_NAME> --days <number> [OPTIONS]
```

### Available Options

```
--runs <number>          Number of job runs to keep (mutually exclusive with --days)
--days <number>          Number of days to keep job runs (mutually exclusive with --runs)
--job "<JOB_NAME>"       Apply to a specific job only (mutually exclusive with --input-file)
--input-file <file>      File containing list of job names, one per line (mutually exclusive with --job)
--save-failures          Save failed job names to logs/failed_<PROJECT>_<timestamp>.txt
```

### Usage Examples

Set retention for all jobs in a project:

```
jobRunHistoryRetention.sh MyProject --runs 10
jobRunHistoryRetention.sh MyProject --days 30
```

Set retention for a single job:

```
jobRunHistoryRetention.sh MyProject --job "ETL_Daily_Load.DataStage job" --runs 5
jobRunHistoryRetention.sh MyProject --job "SQ_Load.DataStage sequence" --days 7
```

Set retention for multiple jobs from a file:

```
jobRunHistoryRetention.sh MyProject --input-file jobs_list.txt --runs 10
jobRunHistoryRetention.sh MyProject --input-file jobs_list.txt --days 30
```

Save failed jobs to a log file:

```
jobRunHistoryRetention.sh MyProject --runs 10 --save-failures
jobRunHistoryRetention.sh MyProject --job "ETL_Daily_Load.DataStage job" --days 7 --save-failures
```

Combine options:

```
jobRunHistoryRetention.sh MyProject --input-file jobs_list.txt --runs 5 --save-failures
```

### Script Features

- Automatic retry: Failed operations are retried up to 3 times
- Failure tracking: Use `--save-failures` to save failed job names to a log file in the `logs/` directory
- Input file updates: When using `--input-file`, the file is automatically updated with only failed jobs after execution

### When Retention Policy Takes Effect

The retention policy is triggered in the following scenarios:
- When a job is created with a retention policy
- When a job is updated with a retention policy
- When a job run is patched to a finished state

---

## Additional Resources

For more information and the latest scripts, visit the [IBM DataStage GitHub repository](https://github.com/IBM/DataStage/tree/main/dsjob/blogs).