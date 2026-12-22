---
title: Sample ACC plugin package for Windows
description: Use this sample Agent Client Collector \(ACC\) plugin package, which deletes old files from the temp folder on Windows devices, as a starting point for your own custom remedial action.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/digital-end-user-experience-dex/acc-plugin-sample-windows.html
release: brazil
product: Digital End-User Experience \(DEX\)
classification: digital-end-user-experience-dex
topic_type: reference
last_updated: "2026-12-11"
reading_time_minutes: 3
keywords: [acc plugin sample windows, custom remedial action sample, clear\_temp\_files]
breadcrumb: [ACC plugin reference for custom remedial actions, DEX Application and Device Health reference, Reference, Digital End-User Experience, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Sample ACC plugin package for Windows

Use this sample Agent Client Collector \(ACC\) plugin package, which deletes old files from the temp folder on Windows devices, as a starting point for your own custom remedial action.

## Folder structure

The sample package uses the following folder structure. To create the package, compress the root folder into a file named `acc-dex-custom-windows.tar.gz`.

```
acc-dex-custom-windows/
├── allow_list/
│   └── check-allow-list.json
└── bin/
    ├── clear_temp_files.rb
    └── ps/
        └── clear_temp_files.ps1
```

## PowerShell script

`bin/ps/clear_temp_files.ps1` deletes files older than the number of days in the **DaysOld** parameter from the temp folder of the account that runs the ACC agent. The script prints the result as one JSON object.

```
# Deletes files older than -DaysOld days from the temp folder of the account that runs the ACC agent.
# Prints a single JSON object to standard output.
param(
    [ValidateRange(1, 365)]
    [int]$DaysOld = 7
)

$ErrorActionPreference = "SilentlyContinue"

$tempDir = $env:TEMP
$cutoff = (Get-Date).AddDays(-$DaysOld)

$files = Get-ChildItem -Path $tempDir -Recurse -File -Force | Where-Object { $_.LastWriteTime -lt $cutoff }

$removed = 0
$bytes = 0
foreach ($file in $files) {
    $size = $file.Length
    Remove-Item -LiteralPath $file.FullName -Force
    if (-not (Test-Path -LiteralPath $file.FullName)) {
        $removed++
        $bytes += $size
    }
}

@{
    files_removed = $removed
    files_skipped = (@($files).Count - $removed)
    bytes_freed   = $bytes
    days_old      = $DaysOld
} | ConvertTo-Json -Compress
exit 0
```

## Ruby script

`bin/clear_temp_files.rb` validates the **--days\_old** argument, runs the PowerShell script with the runCmd method, and prints the result JSON. If the action fails, the result includes an error code.

```
require "json"
require "logger"
require "optparse"
require "ostruct"
require_relative "../../acc-f-commons/bin/command_runner.rb"

class ClearTempFiles
  POWERSHELL = "powershell -NoProfile -ExecutionPolicy Bypass -File ".freeze
  CMD_PREFIX = "mode con:cols=32766 lines=1 & chcp 65001 > nul & ".freeze
  DEFAULT_DAYS_OLD = 7
  ERROR_CODE_INVALID_INPUT = "SN-DEX-0701".freeze
  ERROR_CODE_SCRIPT = "SN-DEX-0300".freeze  # out-of-the-box DEX error code for script failures
  ERROR_CODE_RUBY = "SN-DEX-0001".freeze
  ACTION_KEY = "clear_temp_files".freeze

  def initialize()
    @options = OpenStruct.new
    @logger = Logger.new(STDOUT)
    @cmd_runner = CommandRunner.new
    @result = {
      "status" => "failure",
      "type" => "device",
      "metric_type" => "remedial_action",
      "keys" => ACTION_KEY,
      "message" => nil,
      "data" => {},
      "errors" => {},
    }
    process_options()
  end

  def process_options()
    OptionParser.new do |opt|
      opt.on("-d", "--days_old=days_old", "Delete files older than this many days") { |o| @options.days_old = o }
      opt.on("-l", "--log_level {FATAL | ERROR | WARN | INFO | DEBUG}", "The specified log level") { |o| @options.log_level = o }
    end.parse!
    @logger.level = @options.log_level.nil? ? "FATAL" : @options.log_level
  end

  def execute()
    days_old = @options.days_old.nil? ? DEFAULT_DAYS_OLD : Integer(@options.days_old, 10)
    return set_failure(ERROR_CODE_INVALID_INPUT, "days_old must be between 1 and 365") unless (1..365).cover?(days_old)

    script_path = File.expand_path("ps/clear_temp_files.ps1", __dir__)
    command = POWERSHELL + "\"#{script_path}\" -DaysOld #{days_old}"

    output, error = @cmd_runner.runCmd(command, @logger, CMD_PREFIX, true, false)
    if error.nil? && !output.to_s.strip.empty?
      set_success(JSON.parse(output.strip), days_old)
    else
      set_failure(ERROR_CODE_SCRIPT, "Failed to clear temp files: #{error.to_s.strip.empty? ? "script returned no output" : error.to_s.strip}")
    end
  rescue ArgumentError
    set_failure(ERROR_CODE_INVALID_INPUT, "days_old must be a whole number between 1 and 365")
  rescue => e
    set_failure(ERROR_CODE_RUBY, "Failed to clear temp files: #{e.message}")
  end

  # success: data must not be empty, errors must be {}
  def set_success(script_output, days_old)
    @result["status"] = "success"
    @result["message"] = "Removed #{script_output["files_removed"]} file(s) older than #{days_old} day(s)"
    @result["data"] = { ACTION_KEY => script_output }
    @result["errors"] = {}
  end

  # failure: data must be {}, errors must contain an out-of-the-box DEX error code (the message can be custom)
  def set_failure(code, message)
    @result["status"] = "failure"
    @result["message"] = message
    @result["data"] = {}
    @result["errors"] = { ACTION_KEY => { "code" => code, "message" => message } }
  end

  def print_result()
    puts JSON.generate(@result)
  end
end

action = ClearTempFiles.new
action.execute()
action.print_result()
```

## Allowlist

`allow_list/check-allow-list.json` allows `clear_temp_files.rb` to run with the **--days\_old** and **--log\_level** arguments, which are validated as regular expressions.

```
[
  {
    "exec": "clear_temp_files.rb",
    "args": [
      "(\")?--days_old=[0-9]{1,3}(\")?",
      "(\")?--log_level=(FATAL|ERROR|WARN|INFO|DEBUG)(\")?"
    ],
    "skip_arguments": false,
    "use_regex": true
  }
]
```

**Parent Topic:**[ACC plugin reference for custom remedial actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/acc-plugin-reference.md)

