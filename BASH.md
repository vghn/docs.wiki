# BASH

## Guidelines

- Respect the style described at <http://wiki.bash-hackers.org/scripting/style>
- Use [ShellCheck](http://www.shellcheck.net/about.html) to verify your code
- Keep scripts under 100 lines
- Each function should be prefixed with the name of the project and script: `vgs_{script_name}_{function_name}`
  EX: `vgs_aws_install_cli()` (where aws.sh is the filename)
- If the script exports a variable it should be prefixed with the name of the script, all in capital letters with underscores.
  EX: `VGS_MY_VARIABLE`; KEEP THESE TO A MINIMUM!
- Each function should be documented in this format

```sh
# NAME: name_of_function
# DESCRIPTION: A description of what it does
# USAGE: name_of_function {param1} {param2}
# PARAMETERS:
#   1) describe each parameter (if any)
```

## Examples

```sh
#!/usr/bin/env bash

# Bash strict mode
set -o nounset -o pipefail -o errexit
IFS=$'\n\t'

# Or the shorter version
set -euo pipefail

# Log stdout and stderr to Syslog
exec 1> >(logger -s -t "$(basename "$0")") 2>&1

# DEFAULTS
# The path to the source files
export DUPLICACY_REPOSITORY_PATH="${DUPLICACY_REPOSITORY_PATH:-$HOME}"

# Use sudo if we are not already root
use_sudo(){
  SUDO=sudo
  if [[ "$(id -u)" == 0 ]]; then SUDO= ; fi
  $SUDO chown root:root ${TMP_BIN}
}

# Load .env file
load_dotenv(){
  if [[ -s "$DUPLICACY_ENV_FILE" ]]; then
    # shellcheck disable=1090
    . "$DUPLICACY_ENV_FILE"
  fi
}

# Log
function log {
  local -r level="$1"
  local -r message="$2"
  local -r timestamp=$(date +"%Y-%m-%d %H:%M:%S")
  local -r scriptname="$(basename "$0")"

  >&2 echo -e "${timestamp} [${level}] [$scriptname] ${message}"
}

# Exit
function die {
  >&2 echo 'FATAL' "${@}"
  exit 1
}

# Script
main(){
  # Process command line arguments
  local cmd
  cmd="${1:-help}"; shift
  case "$cmd" in
    help)
      echo 'HELP!'
      ;;
    *)
      # Default
      echo "'${cmd}' is not recognized as a valid command"; exit 1
      ;;
  esac
}

# Run
main "${@:-}"
```
