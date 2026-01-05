apiVersion: tekton.dev/v1beta1
kind: Task
metadata:
  name: cleanup-task
spec:
  description: Cleans up temporary files and caches from the workspace
  steps:
    - name: cleanup
      image: python:3.10
      script: |
        #!/bin/bash
        echo "Starting cleanup..."
        rm -rf __pycache__ .pytest_cache .coverage
        echo "Cleanup completed."
---
apiVersion: tekton.dev/v1beta1
kind: Task
metadata:
  name: test-task
spec:
  description: Runs Python unit tests using nose
  steps:
    - name: install-dependencies
      im
