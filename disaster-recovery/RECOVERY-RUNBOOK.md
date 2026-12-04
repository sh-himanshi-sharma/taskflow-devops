# TaskFlow Disaster Recovery Runbook

## Backup contents
- deployment.yaml: Original Kubernetes deployment manifest
- service.yaml: Original Kubernetes service manifest
- live-deployment.yaml: Live deployment configuration
- live-service.yaml: Live service configuration
- taskflow-1.0.tar: TaskFlow Docker image backup

## Recovery objectives
- Target RTO: 5 minutes
- Target RPO: 0 loss of backed-up deployment configuration
- Application replicas: 2
- Application health endpoint: /health

These are target objectives, not measured guarantees.

## Recovery procedure

1. Start Minikube:
   minikube start --driver=docker

2. If the application image is unavailable, restore it:
   minikube image load disaster-recovery/backup/taskflow-1.0.tar

3. Restore the Kubernetes deployment and service:
   kubectl apply -f disaster-recovery/backup/deployment.yaml -f disaster-recovery/backup/service.yaml

4. Wait for deployment recovery:
   kubectl rollout status deployment/taskflow

5. Verify pods and services:
   kubectl get deployments,services,pods

6. Verify application health:
   kubectl port-forward service/taskflow-service 5000:5000

   In another terminal:
   curl http://localhost:5000/health

## Demonstration observations

- Minikube was initially stopped and was successfully restarted.
- Two TaskFlow pods were running before the recovery simulation.
- Kubernetes manifests and the TaskFlow 1.0 image were backed up.
- The TaskFlow deployment and service were deleted for the controlled recovery test.
- Both resources were successfully restored from the original manifests.
- Kubernetes reported a successful rollout.
- Both replacement pods reached Running and Ready status.
- The health endpoint returned {"status":"healthy"} after recovery.

## Limitations

- This demonstration covers application deployment recovery, not a full cluster disaster.
- No persistent database or external user data was included.
- The image archive was created, but the restore test reused the image already available in Minikube.
- The RTO is a target and was not measured with a stopwatch.
