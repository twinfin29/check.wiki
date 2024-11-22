z

$(echo "$input" | awk -F'.' 'BEGIN {OFS="."} {$NF=""; print $0"."}')