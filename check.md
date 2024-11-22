#!/bin/bash

# Variables
STORAGE_ACCOUNT="your_storage_account_name"
CONTAINER_NAME="your_container_name"
BLOB_NAME="your_blob_name"  # Blob name to download
DESTINATION_DIR="./downloads"  # Directory to save the file locally
DESTINATION_FILE="$DESTINATION_DIR/$BLOB_NAME"

# Ensure destination directory exists
mkdir -p "$DESTINATION_DIR"

# AzCopy download command
azcopy copy "https://$STORAGE_ACCOUNT.blob.core.windows.net/$CONTAINER_NAME/$BLOB_NAME" "$DESTINATION_FILE" --recursive=false

# Validate file size
original_size=$(az storage blob show \
    --account-name "$STORAGE_ACCOUNT" \
    --container-name "$CONTAINER_NAME" \
    --name "$BLOB_NAME" \
    --query "properties.contentLength" \
    -o tsv)
downloaded_size=$(stat --format="%s" "$DESTINATION_FILE")

if [ "$original_size" -eq "$downloaded_size" ]; then
    echo "Size validation passed!"
else
    echo "Size validation failed! Expected $original_size, got $downloaded_size"
    exit 1
fi

# Validate checksum (if available)
original_md5=$(az storage blob show \
    --account-name "$STORAGE_ACCOUNT" \
    --container-name "$CONTAINER_NAME" \
    --name "$BLOB_NAME" \
    --query "properties.contentSettings.contentMd5" \
    -o tsv | base64 -d | xxd -p)
downloaded_md5=$(md5sum "$DESTINATION_FILE" | awk '{print $1}')

if [ "$original_md5" == "$downloaded_md5" ]; then
    echo "Checksum validation passed!"
else
    echo "Checksum validation failed! Expected $original_md5, got $downloaded_md5"
    exit 1
fi

echo "File download and validation completed successfully!"
