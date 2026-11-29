# Evidencias — Entrega 5

Guía de verificación y detalle de resultados en [evidencias.md](../evidencias.md).

## Capturas verificadas

### 1. Despliegue y actualización con Terraform
- `01-terraform-apply-update-outputs.jpeg`: salida de `terraform apply` mostrando actualización incremental (`Apply complete! Resources: 0 added, 4 changed, 0 destroyed`) y los `Outputs` (`frontend_url`, `backend_url`, `worker_url`, `scan_function`, `scan_topic`, `tasks_topic`).
- `02-gcp-consola-cloudrun.jpeg`: consola de GCP (Cloud Run) mostrando en estado activo los 3 servicios desplegados con Terraform (`mooc-backend-tf`, `mooc-frontend-tf`, `mooc-worker-tf`) y la Cloud Function de 2.ª generación (`mooc-antimalware-scan-tf`, con autenticación requerida).

### 2. Flujo real desde el frontend (Pub/Sub → Cloud Function → Cloud Storage y Worker HLS)
- `03-frontend-subiendo-video.jpeg`: carga del recurso de video («Video de movimiento») desde la interfaz de docencia.
- `04-frontend-video-procesando.jpeg`: recurso en estado «Procesando» tras completar la subida (`complete-upload`).
- `05-frontend-video-listo.jpeg`: recurso en estado «Listo» al finalizar la transcodificación HLS.
- `06-logs-function-clean.jpeg`: logs de `mooc-antimalware-scan-tf` registrando `[SCAN-RESULT] recurso=59b237a3-1609-418f-82c2-af043397c317 objeto=resources/59b237a3-1609-418f-82c2-af043397c317/raw bytes=3340093 scan_status=clean detectado=mp4-mov-m4a`.
- `07-gcs-objeto-raw.jpeg`: inspección del objeto subido en `gs://mooc-media-equipo-3/resources/59b237a3-1609-418f-82c2-af043397c317/raw` (`size: 3340093`, `metageneration: 2` tras la escritura de metadata por la función).
- `09-logs-worker-hls-sin-antimalware.jpeg`: logs de `mooc-worker-tf` confirmando recepción por Pub/Sub push (`MessageID: 23525473759148152`), transcodificación HLS de `59b237a3-1609-418f-82c2-af043397c317` (`hls/59b237a3-1609-418f-82c2-af043397c317/master.m3u8`), confirmación `ACK` y ausencia de ejecución de antimalware.

### 3. Rechazo de ejecutable e idempotencia ante reintentos
- `08a-pubsub-reintento-publicacion.jpeg`: republicación de mensaje en `mooc-scan-topic-tf` (`messageIds: 23659932974618483`) y arranque automático de instancia de la función.
- `08b-logs-rechazo-y-reintento-idempotente.jpeg`: logs de `mooc-antimalware-scan-tf` mostrando primero el rechazo de `pruebas/falso.mp4` (`[SCAN-RESULT] ... scan_status=rejected detectado=executable-pe`) y luego la omisión idempotente al reintentar (`[SCAN-IDEMPOTENT] ... ya escaneado (scan_status=rejected); sin cambios`).

> Esta carpeta contiene únicamente evidencias; no almacena credenciales, llaves de servicio ni archivos de estado de Terraform.
