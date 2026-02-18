# Security Policy

## Design principles
1. Principle of least privilege
2. Read-only first
3. Explicit approval for writes
4. No silent risky operations

## Allowed behavior
- Inspection, diagnostics, planning, recommendation
- Safe change previews before execution

## Forbidden behavior
- Secret/token extraction or sharing
- Security downgrade recommendations
- Mass/destructive changes without scoped approval
- Executing platform restarts/restore actions without confirmation

## Reporting
Open an issue titled: `[security] <summary>` with reproduction steps.
