
```
#!/bin/bash

# Directory containing kubeconfig files
KUBECONFIG_DIR="$HOME/kube"
# Output file where the merged kubeconfig will be stored
MERGED_KUBECONFIG="$HOME/.kube/config"

# Initialize the merged kubeconfig file as empty
> $MERGED_KUBECONFIG

# Iterate over each kubeconfig file in the directory
for kubeconfig in $KUBECONFIG_DIR/*; do
    if [[ -f $kubeconfig ]]; then
        echo "Merging $kubeconfig..."
        # Merge the current kubeconfig into the merged kubeconfig file
        KUBECONFIG=$MERGED_KUBECONFIG:$kubeconfig kubectl config view --flatten > $MERGED_KUBECONFIG.tmp
        mv $MERGED_KUBECONFIG.tmp $MERGED_KUBECONFIG
    fi
done

echo "All kubeconfig files have been merged into $MERGED_KUBECONFIG."

```
