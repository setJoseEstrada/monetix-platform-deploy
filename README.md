# monetix-platform-deploy

Repositorio de **despliegue (GitOps)** de los servicios de pagos de Monetix. Aquí vive **cómo y dónde** corre cada servicio; el código vive en su propio repo:

| Servicio | Código | Despliegue (aquí) |
|---|---|---|
| API de links y cobros | [monetix-ms-payment-links](https://github.com/setJoseEstrada/monetix-ms-payment-links) | `apps/payment-links/` |
| Worker de settlement | [monetix-worker-settlement](https://github.com/setJoseEstrada/monetix-worker-settlement) | `apps/worker-settlement/` |

> **Borrador.** Cuentas, ARNs, dominios y endpoints son **ficticios** (`123456789012`, `<...>`, `*.example`). No hay un clúster real conectado.

## Cómo funciona (GitOps)

```
repo del servicio                         este repo                              clúster EKS
PR -> main -> CI: pruebas, imagen, Trivy     
             +- sube imagen a ECR (tag = commit)
             +- abre PR aquí: newTag = <commit> -> CI: kustomize + kubeconform
                                                   aprobación y merge a main -> Argo CD detecta el cambio
                                                                                y sincroniza (initContainer: migraciones)
```

- **El estado deseado es git.** Argo CD compara el clúster con `main` y aplica la diferencia. Si alguien cambia algo a mano, lo revierte (`selfHeal`).
- **Desplegar = merge de un PR.** El historial de este repo es la bitácora: qué versión, en qué ambiente, quién aprobó.
- **Rollback = `git revert`** del commit que cambió la etiqueta.
- **Permisos separados:** quien programa no necesita acceso al clúster. El pipeline de los servicios solo puede subir imágenes a ECR y abrir PRs aquí.

## Estructura

```
platform/                     namespace payments con Pod Security "restricted"
apps/
  payment-links/
    base/                     Deployment (initContainer migrate), Service, Ingress (ALB+WAF+TLS), HPA, PDB, ConfigMap, ServiceAccounts
    overlays/production/      3–12 réplicas (HPA), dominio de producción
    optional/job-migrate.yaml migración como Job aparte (alternativa al initContainer)
  worker-settlement/
    base/                     Deployment (initContainer migrate, ≤ particiones), Service, Ingress /v1/merchants/me, PDB
    overlays/production/      imagen de producción
    optional/job-migrate.yaml migración como Job aparte (alternativa al initContainer)
argocd/                       AppProject y una Application por servicio y ambiente
aws/<servicio>/               política IAM del pod, trust de Pod Identity y de GitHub OIDC, forma del secreto
db/<servicio>/                roles de PostgreSQL (los ejecuta infraestructura una vez)
```

Hoy hay **un ambiente: producción**. La estructura **base + overlay** de Kustomize ya deja el lugar para agregar otro (por ejemplo `overlays/qa/`) declarando solo lo que cambia: imagen, réplicas, dominio, endpoints y secreto.

**Migraciones:** los dos servicios migran igual, con un **initContainer** `migrate` que corre antes que la app en cada pod (con advisory lock). Si falla, el pod no arranca y las réplicas anteriores siguen activas.

## Comandos

```bash
kubectl kustomize apps/payment-links/overlays/production     # ver lo que se aplicaría
kubectl apply -k platform                                    # sin Argo CD, a mano
kubectl apply -k apps/payment-links/overlays/production
kubectl apply -f argocd/project.yaml -f argocd/applications.yaml   # con Argo CD instalado
```

**Cambiar la versión desplegada** (lo hace el CD de cada servicio con un PR):

```bash
cd apps/payment-links/overlays/production
kustomize edit set image ms-payment-links=123456789012.dkr.ecr.us-east-1.amazonaws.com/ms-payment-links:<commit>
```

## CI de este repo

`.github/workflows/validate.yml`, en cada PR hacia `main`:
1. `kubectl kustomize` de cada servicio y **kubeconform** contra los esquemas de Kubernetes 1.30.
2. Las Applications de Argo CD contra el catálogo de esquemas de CRDs.
3. JSON de IAM bien formado.
4. **Gitleaks** sobre todo el historial.

Ramas: `main` (lo que Argo CD despliega) y `develop`. El CI corre solo en PRs hacia `main` y en `main`.

## Qué hace falta para usarlo de verdad

| # | Recurso | Dónde |
|---|---|---|
| 1 | Clúster EKS con *Pod Identity Agent*, *AWS Load Balancer Controller*, *metrics-server* y **Argo CD** | Infraestructura (Terraform) |
| 2 | ECR por servicio, RDS (una base por servicio) con RDS Proxy, MSK, ElastiCache, KMS, Secrets Manager, ACM, WAF, Route 53 | Infraestructura |
| 3 | Roles IAM de cada pod con `aws/<servicio>/` y sus *Pod Identity associations* | Infraestructura |
| 4 | Roles de PostgreSQL con `db/<servicio>/create-roles.sql` | DBA, una vez |
| 5 | Reemplazar valores ficticios: cuenta, endpoints, dominios, certificados | Este repo |
| 6 | Dar a Argo CD acceso de lectura a este repo (deploy key de solo lectura) | Argo CD |

**En Azure** el mismo modelo funciona igual: AKS + Argo CD (o Flux, que viene integrado en AKS como extensión GitOps), ACR, Key Vault y Workload Identity.

## Seguridad

- Este repo **no tiene secretos**: los pods los leen de AWS Secrets Manager con Pod Identity. Gitleaks lo verifica en cada PR.
- Nunca subir kubeconfigs ni manifiestos `Secret` renderizados (están en `.gitignore`).
