# PowerShell Windows Event Check

A PowerShell example intended for a scheduled Jenkins job that checks whether a Windows Application event has occurred recently and sends an email when the latest matching event is older than 15 minutes.

## Script

`CheckEvant` queries the latest event with ID `103` and compares its timestamp with the current time minus 15 minutes.

## Setup requirements

- Windows PowerShell, access to the target event log, and configured PowerShell remoting.
- Jenkins credential bindings exposed as `SrvUser` and `SrvPassword`.
- An accessible SMTP server and configured mail addresses.

Review and replace the target server, event filter, and mail configuration before use. Schedule the Jenkins job separately; the script does not schedule itself.

## Limitations

The script assumes a matching event is returned and does not explicitly handle an empty or failed query. Review error handling and SMTP compatibility before using it for operational alerting.

Store credentials in Jenkins rather than in source files.
