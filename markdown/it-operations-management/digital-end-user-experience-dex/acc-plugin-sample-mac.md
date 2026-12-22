---
title: Sample ACC plugin package for macOS
description: Use this sample Agent Client Collector \(ACC\) plugin package, which deletes old files from the temp folder on macOS devices, as a starting point for your own custom remedial action.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/digital-end-user-experience-dex/acc-plugin-sample-mac.html
release: brazil
product: Digital End-User Experience \(DEX\)
classification: digital-end-user-experience-dex
topic_type: reference
last_updated: "2026-12-11"
reading_time_minutes: 3
keywords: [acc plugin sample mac, custom remedial action sample, clear\_temp\_files]
breadcrumb: [ACC plugin reference for custom remedial actions, DEX Application and Device Health reference, Reference, Digital End-User Experience, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Sample ACC plugin package for macOS

Use this sample Agent Client Collector \(ACC\) plugin package, which deletes old files from the temp folder on macOS devices, as a starting point for your own custom remedial action.

## Folder structure

The sample package uses the following folder structure. To create the package, compress the root folder into a file named `acc-dex-custom-mac.tar.gz`.

```
acc-dex-custom-mac/
├── allow_list/
│   └── check-allow-list.json
└── bin/
    ├── clear_temp_files.rb
    └── scripts/
        └── clear_temp_files.sh
```

## Shell script

`bin/scripts/clear_temp_files.sh` deletes files older than the number of days passed as the first argument from the temp folder \(`$TMPDIR`\) of the account that runs the ACC agent. The script prints the result as one JSON object.

```
#!/bin/bash
# Deletes files older than N days from the temp folder ($TMPDIR) of the account that runs the ACC agent.
# Usage: clear_temp_files.sh <days_old>
# Prints one line of JSON: {"files_removed":N,"bytes_freed":N,"days_old":N}

DAYS_OLD="$1"
TARGET_DIR="${TMPDIR%/}"

if ! [[ "$DAYS_OLD" =~ ^[0-9]{1,3}$ ]] || [ "$DAYS_OLD" -lt 1 ] || [ "$DAYS_OLD" -gt 365 ]; then
    echo "days_old must be between 1 and 365" >&2
    exit 1
fi

if [ -z "$TARGET_DIR" ] || [ ! -d "$TARGET_DIR" ]; then
    echo "Temp folder (TMPDIR) is not available" >&2
    exit 1
fi

BYTES=$(find "$TARGET_DIR" -type f -mtime +"$DAYS_OLD" -exec stat -f %z {} + 2>/dev/null | awk '{s+=$1} END {print s+0}')
COUNT=$(find "$TARGET_DIR" -type f -mtime +"$DAYS_OLD" 2>/dev/null | wc -l | tr -d ' ')
find "$TARGET_DIR" -type f -mtime +"$DAYS_OLD" -delete 2>/dev/null

printf '{"files_removed":%s,"bytes_freed":%s,"days_old":%s}\n' "$COUNT" "$BYTES" "$DAYS_OLD"
exit 0
```

## Ruby script

`bin/clear_temp_files.rb` validates the **--days\_old** argument, runs the shell script with `/bin/bash` through the runCmd method, and prints the result JSON. If the action fails, the result includes an error code.

```
require "json"
require "logger"
require "optparse"
require "shellwords"
require "ostruct"
require_relative "../../acc-f-commons/bin/command_runner.rb"

class ClearTempFiles
  SHELL_PREFIX = "/bin/bash ".freeze
  DEFAULT_DAYS_OLD = 7
  ERROR_CODE_INVALID_INPUT = "SN-DEX-0701".freeze
  ERROR_CODE_SCRIPT = "SN-DEX-0500".freeze  # out-of-the-box DEX error code for script failures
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

    script_path = File.expand_path("scripts/clear_temp_files.sh", __dir__)
    command = SHELL_PREFIX + Shellwords.escape(script_path) + " " + days_old.to_s

    output, error = @cmd_runner.runCmd(command, @logger, nil, true, false)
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

