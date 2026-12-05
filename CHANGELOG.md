# Changelog

## v1.0.1-beta — Visual corrections

- Fixed selected case colors being overridden by semantic debit/credit card styles.
- Made Bank action buttons and text legible on dark header backgrounds.
- Corrected invalid legacy five-digit hex colors in CSS where they impacted rendering.
- Tested the UI with synthetic cases on desktop and narrow viewports.
- Confirmed the JavaScript application/storage logic matches the previous public build byte-for-byte; only the embedded HTML/CSS segment of the Windows executable changed.

**Compatibility:** existing `Data/vault.json` and `Backups/` were not included, modified, migrated or reset. Back up your data before replacing the EXE.

**Limits:** Windows EXE execution, power-loss resilience, and a comprehensive penetration audit were not verified in the Linux test environment.
