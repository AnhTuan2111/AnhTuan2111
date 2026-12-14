```yaml
apiVersion: v1
kind: Pod
metadata:
  name: anhtuan2111
  labels:
    role: devops-engineer
  annotations:
    pairs-with: claude
spec:
  initContainers:
    - name: java-backend
      image: spring-boot:4
    - name: student
      image: university:final-year
      restartPolicy: Always   # sidecar, runs alongside until 2027
  containers:
    - name: devops
      image: devops:on-prem
      env:
        - name: SHIPS_WITH
          value: "docker compose gitlab-ci harbor nginx postgresql minio"
        - name: RUNS_ON
          value: "linux kubernetes rancher openshift argocd"
    - name: deep-dive
      image: devops-self-learning:latest
      args: ["--topics=linux,kubernetes", "--depth=internals"]
status:
  phase: Running
  conditions:
    - type: Ready
      status: "True"
  initContainerStatuses:
    - name: java-backend
      state:
        terminated:
          reason: Completed
```
