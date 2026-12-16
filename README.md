# Azure SQL Backup and Point-in-Time Recovery

[![Azure SQL backup and recovery checks](docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

[Editable draw.io diagram](docs/diagrams/architecture.drawio)

## Business problem

An accidental update can change employee records or timesheets before anyone notices. Staff need a way to recover the earlier data while keeping newer work available. Restoring to a separate database gives the team somewhere to check the records, linked files and encrypted fields before deciding what to recover.

## Try it locally

Use Git and Python 3.12 to review a fictional restore request. The checker uses local metadata and requires no Azure account.

```bash
git clone https://github.com/truthofsource/azure-sql-backup-and-recovery.git
cd azure-sql-backup-and-recovery
python -B -m lab demo
python -B -m unittest discover -s tests -v
```

The demo runs **seven checks**. Look for `prepared-not-submitted` on the valid request. Try comparing it with the source-overwrite and too-old restore point cases: both are rejected before a provider operation. All **16 readiness tests** passed, including checks for an existing target, public access and a mismatched source.

## What the backup policy covers

The [Terraform module](infra/modules/sql/) defines the database and its protection settings. The documented production configuration used Standard S0, geo-redundant backup storage and 14 days of point-in-time retention. The nonproduction configuration used Basic, local redundancy and seven days. Inspect the live database’s available restore window when planning an actual recovery.

## What to verify in Azure

1. **Choose the recovery point.** In a disposable test database, record a known value and the UTC time before changing it. Select an available restore point when the original value was present.
2. **Restore to a separate database.** Confirm the source, unused target name, private access path and cleanup owner. Record how long Azure takes to make the restored database available.
3. **Check the recovered data.** Connect with the intended identity and verify the known value and expected schema. For an application rehearsal, also check that referenced files and the required encryption-key versions are available.
4. **Close the rehearsal.** Record the outcome, elapsed recovery time and any missing dependencies. Remove the disposable target after review.

The local checker evaluates the proposed request. A completed Azure restore and successful data checks provide the evidence for recovery time and usability. [Hands-on build guide](docs/BUILD-YOUR-OWN.md) · [Restore rehearsal](docs/RESTORE-REHEARSAL.md) · [Validation record](docs/VALIDATION.md)
