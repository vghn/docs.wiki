# BASH

```sh
#!/usr/bin/env bash

# Bash strict mode
set -euo pipefail
IFS=$'\n\t'

# DEFAULTS
# The path to the source files
export DUPLICACY_REPOSITORY_PATH="${DUPLICACY_REPOSITORY_PATH:-$HOME}"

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
