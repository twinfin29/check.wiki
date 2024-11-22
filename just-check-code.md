z

#!/bin/bash

input="abc.pqr.*"
output=$(echo "$input" | sed 's/\.[^.]*$/./')
echo "$output"
