# PowerShell operations scripts

> **Maintenance status:** Historical examples. Retained for reference and no longer actively maintained.

A collection of Windows PowerShell examples for monitoring NetScaler and SQL Server and testing monitoring alerts. The original files are stored without a `.ps1` extension.

| Script | Purpose | Output or impact |
| --- | --- | --- |
| [CitrixNetscalerADCMonitoring](CitrixNetscalerADCMonitoring) | Queries a NetScaler appliance through NITRO and checks HA, load-balancing state, CPU, memory, disk usage and certificate expiry. | Configured alerts use Windows Application event ID `1500` and source `NSNitro`. Resource warnings trigger above 85%, and certificate warnings trigger below 60 days. It also manages local working and log files. |
| [MonitorAlwaysOn](MonitorAlwaysOn) | Uses the `SqlServer` module to evaluate SQL Server Always On availability-group health on its primary replica. | Application event ID `1501`, source `SQLAlwaysOn`, on critical health. The script skips health evaluation on a secondary replica. |
| [StopServiceOnRandomServer](StopServiceOnRandomServer) | Tests whether monitoring notices a temporary Windows service outage on a server picked from a list. | Stops a service, waits, attempts to start it again and sends an SMTP notification. Running the file invokes its configured test immediately. |

## Before using a script

- **NetScaler monitoring.** Review appliance addresses, API access, credentials, connection scheme, log paths and Application event-source setup. Validate the NITRO responses against your appliance version. The script contains environment-specific settings.
- **SQL Server Always On.** Install `SqlServer`, set the instance and availability group inside the script, and confirm that the Windows account can query SQL Server and write to the Application log. The command-line parameter block in the original is commented out.
- **Service alert test.** Use a controlled maintenance or lab environment. Review the server list, service, timing and SMTP settings before execution. Arrange a separate way to restore the service if execution is interrupted.

Take a local copy of the script you want to review and give it a `.ps1` extension before using it as a PowerShell script. The repository includes a [license](LICENSE).
