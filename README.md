# Kubernetes na Prática — FIAP Pós-Tech

Laboratório prático da live de Kubernetes cobrindo Pods, Deployments, Services, Taints/Tolerations, LocalStack e PersistentVolumes.

---

## Pré-requisitos

| Ferramenta | Versão mínima | Instalação |
|---|---|---|
| Docker | 24+ | https://docs.docker.com/get-docker/ |
| kind | 0.23+ | `brew install kind` |
| kubectl | 1.29+ | `brew install kubectl` |

Verifique antes de começar:

```bash
docker version
kind version
kubectl version --client
```

---

## Estrutura do repositório

```
fiap-live-k8s-pratica/
├── kind/
│   └── cluster-config.yaml       # Configuração do cluster kind
└── manifests/
    ├── 01-pod.yaml                # Pod avulso (demo)
    ├── 02-deployment.yaml         # Deployment com RollingUpdate
    ├── 03-service-nodeport.yaml   # Service NodePort
    ├── 04-deployment-tolerations.yaml  # Taints & Tolerations
    ├── 05-localstack.yaml         # LocalStack (S3, SQS, DynamoDB)
    ├── 06-app-aws-job.yaml        # Job de integração AWS CLI
    └── 07-persistent-volume.yaml  # PersistentVolume, PVC e Deployment com volume
```

---

## Passo a passo da aula

### 1. Criar o cluster kind

```bash
kind create cluster --config kind/cluster-config.yaml
```

Verifique os nós:

```bash
kubectl get nodes
```

Saída esperada: 1 control-plane + 2 workers com status `Ready`.

---

### 2. Pod avulso vs. Deployment — auto-healing

**Aplicar o Pod avulso:**

```bash
kubectl apply -f manifests/01-pod.yaml
kubectl get pod pod-demo -w
```

**Delete o Pod e observe que ele NÃO volta** (sem controlador):

```bash
kubectl delete pod pod-demo
kubectl get pods  # pod-demo sumiu para sempre
```

**Aplicar o Deployment:**

```bash
kubectl apply -f manifests/02-deployment.yaml
kubectl get pods -l app=web-app -w
```

**Delete um Pod do Deployment e observe o auto-healing:**

```bash
kubectl delete pod -l app=web-app --field-selector=status.phase=Running | head -1
# ou pegue o nome de um pod e delete:
kubectl get pods -l app=web-app
kubectl delete pod <nome-do-pod>
kubectl get pods -l app=web-app -w  # novo pod sobe automaticamente
```

---

### 3. Expor via Service NodePort

```bash
kubectl apply -f manifests/03-service-nodeport.yaml
kubectl get svc web-app-service
```

Acesse no navegador ou via curl:

```bash
curl -I http://localhost:30080
# Esperado: HTTP/1.1 200 OK
```

---

### 4. Taints, Tolerations e NodeSelector

**Aplicar Taint no worker2** (nó isolado para workloads dedicados):

```bash
kubectl taint nodes fiap-k8s-lab-worker2 workload=dedicado:NoSchedule
kubectl label nodes fiap-k8s-lab-worker2 workload-type=dedicado
```

**Escalar o web-app para 5 réplicas** e verificar que nenhum Pod vai para o worker2:

```bash
kubectl scale deployment web-app --replicas=5
kubectl get pods -l app=web-app -o wide
# Todos os pods devem estar em control-plane ou worker (não worker2)
```

**Subir o worker-dedicado** (único que tolera o Taint):

```bash
kubectl apply -f manifests/04-deployment-tolerations.yaml
kubectl get pods -l app=worker-dedicado -o wide
# Pods devem estar exclusivamente no fiap-k8s-lab-worker2
```

---

### 5. LocalStack — simulando AWS no cluster

> Dica para os Tech Challenges da FIAP: use o LocalStack para testar integrações com S3, SQS e DynamoDB sem custo e sem precisar de conta AWS.

**Subir o LocalStack:**

```bash
kubectl apply -f manifests/05-localstack.yaml
kubectl rollout status deployment/localstack
```

Aguarde o Pod ficar `Ready` (pode levar ~30s):

```bash
kubectl get pods -l app=localstack -w
```

**Rodar o Job de integração AWS CLI:**

```bash
kubectl apply -f manifests/06-app-aws-job.yaml
kubectl wait --for=condition=complete job/aws-localstack-demo --timeout=120s
```

**Ver os logs comprovando a criação dos recursos:**

```bash
kubectl logs job/aws-localstack-demo
```

Saída esperada:
```
==> Criando bucket S3...
make_bucket: fiap-tech-challenge-bucket
==> Criando fila SQS...
{
    "QueueUrl": "http://localstack.../fiap-pedidos-queue"
}
==> Listando buckets S3:
... fiap-tech-challenge-bucket
==> Listando filas SQS:
{
    "QueueUrls": ["http://localstack.../fiap-pedidos-queue"]
}
```

---

### 6. PersistentVolume — armazenamento que sobrevive ao Pod

> Demonstra como dados persistem mesmo após o Pod ser deletado e recriado.

**Aplicar o PV, PVC e Deployment:**

```bash
kubectl apply -f manifests/07-persistent-volume.yaml
kubectl get pv web-pv
kubectl get pvc web-pvc
```

Verifique o status do PVC — deve estar `Bound`:

```bash
kubectl get pvc web-pvc
# NAME      STATUS   VOLUME   CAPACITY   ACCESS MODES
# web-pvc   Bound    web-pv   256Mi      RWO
```

Acesse o conteúdo servido pelo nginx (escrito pelo initContainer no volume):

```bash
curl http://localhost:30081
# Esperado: <h1>Conteudo persistido no PersistentVolume!</h1>
```

**Delete o Pod e observe que o conteúdo persiste:**

```bash
kubectl delete pod -l app=web-app-pv
kubectl get pods -l app=web-app-pv -w  # novo pod sobe automaticamente
curl http://localhost:30081             # conteúdo ainda está lá
```

> O initContainer só escreve o arquivo na primeira vez que o volume é montado. Nas reinicializações, o arquivo já existe no PV e o nginx o serve normalmente.

**Inspecionar o volume montado dentro do Pod:**

```bash
kubectl exec -it deploy/web-app-pv -- ls /usr/share/nginx/html
# index.html
```

---

### 7. Limpeza — destruir o cluster

```bash
kind delete cluster --name fiap-k8s-lab
```

---

## Conceitos abordados

- **Pod**: menor unidade do Kubernetes, sem auto-healing
- **Deployment**: gerencia ReplicaSet, garante auto-healing e RollingUpdate
- **Service NodePort**: expõe o Deployment para acesso externo via porta do nó
- **Taint/Toleration**: isola nós para workloads específicos (NoSchedule)
- **NodeSelector**: garante que o Pod só suba no nó correto
- **LocalStack**: emulador local de serviços AWS (S3, SQS, DynamoDB)
- **Job**: executa uma tarefa até a conclusão (ideal para scripts de integração)
- **PersistentVolume (PV)**: recurso de armazenamento provisionado no cluster
- **PersistentVolumeClaim (PVC)**: solicitação de armazenamento feita pelo Pod
- **initContainer**: container que executa antes do principal (ideal para setup de volumes)
