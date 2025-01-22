```
#!/bin/bash

# Usage: ./switch-kube.sh <context-name> <namespace>
CONTEXT=$1
NAMESPACE=$2

# Validate that context exists
if kubectl config get-contexts | grep -q "$CONTEXT"; then
    kubectl config use-context $CONTEXT
else
    echo "Error: Context '$CONTEXT' does not exist."
    exit 1
fi

# Validate that namespace exists in the current context
if kubectl get namespace "$NAMESPACE" > /dev/null 2>&1; then
    kubectl config set-context --current --namespace="$NAMESPACE"
else
    echo "Error: Namespace '$NAMESPACE' does not exist in the current context."
    exit 1
fi

echo "Switched to context: $CONTEXT and namespace: $NAMESPACE"
```