# Definitions (EXTERNAL_COMMANDS)

> Assumption: These definitions are for the common "external commands" interface used by monitoring systems like Nagios/Icinga (commands written to a command pipe/file). If you meant a different system, tell me and I can adjust.

## Synopsis
The canonical synopsis (notation) for an external command:

```text
[<timestamp>] <COMMAND_NAME>;<arg1>;<arg2>;...;<argN>
```

## Terms

- **External command**: An instruction submitted to a running service from outside its normal UI/API, typically to trigger an action (e.g., acknowledge a problem, schedule downtime, reschedule a check).
- **Command interface (command pipe/file)**: The configured file (often a named pipe/FIFO) that the service monitors for incoming external commands. Commands are appended/written to this file by an external tool or script.
- **Synopsis**: The formal, compact notation that describes the required structure and ordering of a command's fields and arguments.
- **Timestamp**: The Unix epoch time (seconds since 1970-01-01 00:00:00 UTC) indicating when the command was submitted. In the synopsis it appears in square brackets, e.g. `[1718600000]`.
- **Command name**: The uppercase identifier of the command to execute (e.g., `ACKNOWLEDGE_HOST_PROBLEM`). It determines which action is performed and which arguments are expected.
- **Argument (arg)**: A positional parameter that supplies data required by the command (e.g., host name, service description, comment). Arguments are interpreted in the order defined by the command's synopsis.
- **Delimiter (`;`)**: The semicolon character used to separate the command name and its arguments. Because `;` is structural, argument values must follow the system's escaping/quoting rules (or avoid semicolons) to prevent parsing errors.
- **Required vs. optional arguments**: Required arguments must be present for the command to be valid; optional arguments may be omitted only when the command's specification allows it (often by leaving the field empty while preserving delimiter positions, depending on the implementation).
- **Comment/author fields**: Common string arguments used for auditability (who issued the command and why). These are typically free-text but should be sanitized/escaped as needed.
- **Command execution result**: The outcome of the service reading and processing the command (accepted, rejected, or ignored). Many implementations do not return a direct synchronous response; verification is done via logs or by observing the resulting state change.
- **Idempotency / replay safety**: Whether submitting the same command more than once has the same effect as submitting it once. External command scripts should consider timestamps and deduplication to avoid unintended repeated actions.

## Example

```text
[1718600000] ACKNOWLEDGE_HOST_PROBLEM;example-host;1;1;1;ops-user;Investigating outage
```

This example follows the synopsis: a timestamp, a command name, then semicolon-delimited arguments in the order expected by that command.
Wrote typical definitions to `DEFINITIONS.md` (assumed the Nagios/Icinga-style external commands/command-pipe interface, since this environment couldn’t prompt for clarification).

It includes:
- A canonical synopsis: `[<timestamp>] <COMMAND_NAME>;<arg1>;<arg2>;...;<argN>`
- Common term definitions (timestamp, command name, positional args, `;` delimiter, command pipe/file, execution/result behavior, etc.)
- A short example command

If you meant a different “EXTERNAL_COMMANDS” context (e.g., a specific product’s CLI/man-page synopsis), tell me the target system/format and I’ll adjust the definitions to match.
