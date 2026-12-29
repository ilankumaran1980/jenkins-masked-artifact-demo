#!/usr/bin/env bash
set -euo pipefail

: "${API_TOKEN:?API_TOKEN must be set}"

# Simulate a build verification call without echoing the secret
if [[ "${SIMULATE_FAIL:-false}" == "true" ]]; then
  mkdir -p dist
  echo "partial-artifact" > dist/partial.txt
  echo "Simulated build failure" >&2
  exit 1
fi

echo "Verified API token presence (length: ${#API_TOKEN})"
bash src/app.sh