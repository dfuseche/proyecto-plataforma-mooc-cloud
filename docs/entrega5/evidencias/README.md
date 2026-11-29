# Evidencias — Entrega 5

Guía completa de ejecución y verificación en [evidencias.md](../evidencias.md).

## Capturas esperadas

### 1. Despliegue y actualización con Terraform
- `01-terraform-init-plan.png`: salida de `terraform init` y `terraform plan` mostrando los recursos a crear.
- `02-terraform-apply-outputs.png`: salida de `terraform apply` hasta `Apply complete!` con los `Outputs` (`frontend_url`, `backend_url`, `worker_url`, topics y función).
- `03-terraform-update-max-instances.png`: evidencia de actualización incremental cambiando `max_instances` (`plan` + `apply` mostrando solo el cambio en el escalamiento).
- `04-gcp-consola-recursos.png`: consola de GCP mostrando los 3 servicios de Cloud Run, los 2 topics, la suscripción push y la Cloud Function de 2.ª generación con su disparador Eventarc.

### 2. Flujo real (Pub/Sub → Cloud Function → Cloud Storage y Worker HLS)
- `05-frontend-subida-y-video-hls.png`: subida de video desde el frontend desplegado con Terraform y reproducción HLS completada.
- `06-logs-function-clean.png`: logs de `mooc-antimalware-scan-tf` mostrando `[SCAN-RESULT] ... scan_status=clean`.
- `07-gcs-metadata-clean.png`: salida de `gcloud storage objects describe` con `scan_status`, `scan_detected`, `scan_at` y `scan_resource_id`.
- `08-logs-rechazo-y-reintento-idempotente.png`: verificación de rechazo (`scan_status=rejected`, `executable-pe`) y reintento idempotente (`[SCAN-IDEMPOTENT]` sin alterar `scan_at`).
- `09-logs-worker-sin-antimalware.png`: logs de `mooc-worker-tf` confirmando la transcodificación HLS sin ejecución de la tarea migrada.

> Esta carpeta contiene únicamente evidencias; no almacenar credenciales, llaves de servicio ni archivos de estado de Terraform.
