# Despliegue Resiliente y Escalable de Procesamiento de Datos en Kubernetes

Este proyecto implementa el despliegue de una aplicación de procesamiento de datos en Kubernetes utilizando sus recursos fundamentales para garantizar alta disponibilidad, desacoplamiento de configuración, gestión de recursos y autorrecuperación ante fallos.

## 📁 Estructura del Proyecto

```text
├── k8s/
│   ├── configmap.yaml   # Variables de entorno externas (LOG_LEVEL, DB_ENDPOINT, etc.)
│   ├── deployment.yaml  # Despliegue con 3 réplicas, Liveness/Readiness probes y límites QoS
│   └── service.yaml     # Exposición interna mediante ClusterIP y DNS del clúster
└── README.md
```

## 🚀 Despliegue de los Manifiestos

Para crear todos los recursos en el clúster de Kubernetes, ejecutar desde la raíz del repositorio:

```bash
# 1. Aplicar la configuración (ConfigMap)
kubectl apply -f k8s/configmap.yaml

# 2. Aplicar el despliegue principal (Deployment)
kubectl apply -f k8s/deployment.yaml

# 3. Exponer el servicio internamente (Service ClusterIP)
kubectl apply -f k8s/service.yaml
```

*(Alternativamente, se pueden aplicar todos los manifiestos juntos ejecutando `kubectl apply -f k8s/`).*

## ✅ Verificación del Estado del Despliegue

### 1. Verificar que los Pods estén en estado `Running`
Para comprobar que las 3 réplicas se levantaron correctamente y pasaron sus sondas de preparación (`READY 1/1`):

```bash
kubectl get pods -l app=data-processor
```

Salida esperada:
```text
NAME                                         READY   STATUS    RESTARTS   AGE
data-processor-deployment-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
data-processor-deployment-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
data-processor-deployment-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
```

### 2. Verificar el Service y sus Endpoints internos
Para confirmar que el `Service` de tipo `ClusterIP` detectó las 3 réplicas:

```bash
kubectl get svc data-processor-service
kubectl get endpoints data-processor-service
```

### 3. Verificar la inyección del ConfigMap
Para validar que las variables de entorno críticas están cargadas dentro de los contenedores:

```bash
kubectl exec deploy/data-processor-deployment -- env | grep -E "LOG_LEVEL|DB_ENDPOINT"
```

### 4. Prueba de Resiliencia (Alta Disponibilidad)
Si se elimina manualmente uno de los Pods, el controlador del `Deployment` detecta la caída y crea una nueva réplica automáticamente para mantener el estado deseado (`replicas: 3`):

```bash
kubectl delete pod <nombre-del-pod>
kubectl get pods -l app=data-processor -w
```
