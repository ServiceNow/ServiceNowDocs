---
title: Create an ACC plugin package
description: Package a PowerShell or shell script, a Ruby script, and an execution allowlist into an Agent Client Collector \(ACC\) plugin to run remedial actions on endpoints from the platform.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/digital-end-user-experience-dex/create-acc-plugin-structure.html
release: brazil
product: Digital End-User Experience \(DEX\)
classification: digital-end-user-experience-dex
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 6
keywords: [acc plugin package, create plugin structure, acc plugin, remedial action plugin, powershell remedial action, ruby script plugin]
breadcrumb: [Creating a PowerShell remedial action, Creating DEX remedial actions, Configure, Digital End-User Experience, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create an ACC plugin package

Package a PowerShell or shellscript, a Ruby script, and an execution allowlist into an Agent Client Collector \(ACC\) plugin to run remedial actions on endpoints from the platform.

## Before you begin

Role required: admin

## Procedure

1.  Create a root folder for the ACC plugin on your local computer and name it.

    For example, `acc-dex-custom`.

2.  In the root folder, create two subfolders named `allow_list` and `bin`.

3.  For Windows devices, create a PowerShell script using PowerShell or command prompt commands to define the remedial action to run on an endpoint device.

    1.  In the `bin` folder, create a subfolder named `ps`. In the `ps` subfolder, create a file with the `.ps1` extension.

        For example, `clear_temp_files.ps1`.

    2.  Open the `.ps1` file and add the commands.

        For a sample PowerShell script, see [Sample ACC plugin package for Windows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/acc-plugin-sample-windows.md).

        To pass input values from the ServiceNow instance to the script, define them as check parameters:

        1.  In the PowerShell script, declare each parameter at the top of the file. For example, `param([int]$DaysOld = 7)`.
        2.  In the check definition, add a check parameter definition for each parameter. For more information, see [Create check parameters for a check](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/create-check-parameters-for-a-check.md).
        3.  In the **Command** field of the check definition, pass each parameter as `--<name>=<value>`, using `{{.labels.params_<name>}}` for the value. For example:

            ```
            clear_temp_files.rb {{if .labels.params_days_old}} "--days_old={{.labels.params_days_old}}" {{end}}
            ```

        4.  In the Ruby script, parse the parameters with OptionParser and pass them to the PowerShell script. For example, the sample Ruby script reads `--days_old` and appends `-DaysOld <value>` to the `powershell` command.
        5.  Add each parameter to the **args** list of the allowlist entry for the Ruby script. When **skip\_arguments** is false, the command doesn't run if an argument isn't in the allowlist.
        For more information about check parameters, see [Create a check definition](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/agent-client-collector/acc-api-check-def.md).

        **Important:** The script runs with the permissions of the account that runs the ACC agent on the endpoint. Make sure that account has the minimum permissions the script needs, and no more. Test the script on a device with the same account configuration before you deploy it. For information about the account the agent runs as, see [Run ACC as a local system account user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/run-acc-local-sys-account.md) and [Run ACC as a managed group user](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/run-acc-as-managed-group-user.md).

    3.  Save the file.

4.  For macOS devices, create a shell script that defines the remedial action to run on an endpoint device.

    1.  In the `bin` folder, create a subfolder named `scripts` and in the `scripts` subfolder, create a file with the `.sh` extension.

        For example, `clear_temp_files.sh`.

    2.  Open the `.sh` file, add the commands, and save the file.

        For a sample shell script, see [Sample ACC plugin package for macOS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/acc-plugin-sample-mac.md).

    3.  Run `chmod +x <script>.sh` so that the agent can run the script.

        For example, `chmod +x clear_temp_files.sh`.

5.  Create a Ruby script to call the `.ps1` or `.sh`file from the ServiceNow instance.

    On macOS, the Ruby script calls the shell script with `/bin/bash`. Pass `nil` as the **cmdPrefix** argument of runCmd. The PowerShell execution policy and the code page prefix aren't needed.

    1.  In the `bin` folder, create a Ruby file and name it with the `.rb` extension.

    2.  Open the `.rb` file and add your code using Ruby.

        The Ruby script must include the logic to:

        -   Call the `.ps1` or `.sh`script you created, making sure that you enter the correct file path.
        -   Validate if the command is successfully executed.
        -   Create an output JSON that includes the execution status, output, and errors, if any.
        The agent runs Ruby 3.3.13, so develop and test your script on that version. Ruby frameworks and additional gems aren't supported.

    3.  Execute the command and review the output to confirm if the `.ps1` or `.sh`file is called successfully or if there are any errors.

        The acc-f-commons plugin includes the CommandRunner class, which runs a PowerShell or shell command from your Ruby script and returns its output. Add the acc-f-commons plugin to the check definition so that the script can load it. Call the runCmd method. For the method arguments, see [ACC plugin script requirements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/acc-plugin-script-requirements.md).

        For sample Ruby scripts, see [Sample ACC plugin package for Windows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/acc-plugin-sample-windows.md) and [Sample ACC plugin package for macOS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/acc-plugin-sample-mac.md).

        The Ruby script must print one JSON object to standard output. For the required fields and error codes, see [ACC plugin script requirements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/acc-plugin-script-requirements.md).

        **Note:**

        If the PowerShell script is configured to accept input parameters from the ServiceNow instance, the Ruby script passes these parameters to the PowerShell script during execution.

6.  Create an allowlist file and specify the Ruby script permitted for execution on endpoint devices.

    1.  In the `allow_list` subfolder, create an allowlist JSON file.

        For example, `check-allow-list.json`.

    2.  Add an entry for the Ruby script and the arguments that it accepts.

        For the attributes of an entry, see [ACC plugin script requirements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/acc-plugin-script-requirements.md). For an example, see the allowlist file in [Sample ACC plugin package for Windows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/acc-plugin-sample-windows.md) or [Sample ACC plugin package for macOS](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/acc-plugin-sample-mac.md).

        The agent reads the plugin allowlist automatically. You don't need to add these entries to the `check-allow-list.json` file of the agent itself.

    3.  Save the file.

7.  Generate a `tar.gz` file for your ACC plugin folder using any utility.

    **Note:** The `tar.gz` file name must match the plugin root folder name. For example, `acc-dex-custom.tar.gz`.


