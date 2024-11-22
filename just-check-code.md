#!/bin/bash

# Variables
STORAGE_ACCOUNT="your_storage_account_name"
CONTAINER_NAME="your_container_name"
PATTERN="your_pattern"  # E.g., "*.txt" for all text files
DESTINATION_DIR="./downloads"  # Local directory for downloads

# Ensure destination directory exists
mkdir -p "$DESTINATION_DIR"

# Get the list of blobs matching the pattern
BLOBS=$(az storage blob list \
    --account-name "$STORAGE_ACCOUNT" \
    --container-name "$CONTAINER_NAME" \
    --query "[?contains(name, '$PATTERN')].name" \
    -o tsv)

# Download each matching blob
for BLOB in $BLOBS; do
    echo "Downloading blob: $BLOB"
    az storage blob download \
        --account-name "$STORAGE_ACCOUNT" \
        --container-name "$CONTAINER_NAME" \
        --name "$BLOB" \
        --file "$DESTINATION_DIR/$BLOB"
done

echo "Download completed!"
