# Llama e suporte a AVX

Esse guia destaca a importância de utilizar CPUs com suporte a **Advanced Vector Extensions (AVX)** — identificadas pelas *flags* `avx*` — para obter o máximo desempenho ao executar modelos com a biblioteca `llama-cpp-python`.

## Visão Geral

A biblioteca `llama-cpp-python` é um wrapper em Python para o projeto [LLaMA.cpp](https://github.com/ggml-org/llama.cpp), que implementa inferência eficiente de modelos de linguagem grandes (LLMs) usando C++ e GGML — uma biblioteca otimizada para execução local em CPU.

O `llama-cpp-python` permite executar modelos como LLaMA, Mistral, Phi, Gemma e outros diretamente em desktops, servidores ou ambientes de container, sem dependência de GPU.

O núcleo da performance vem da execução vetorizada via instruções **AVX**, **AVX2** e **AVX-512**, além do uso de formatos de quantização GGUF para reduzir consumo de memória.

## Aceleração com AVX

AVX são instruções SIMD introduzidas pela Intel e AMD para processar múltiplos dados por ciclo de CPU.
O LLaMA.cpp detecta automaticamente suporte a **AVX**, **AVX2** ou **AVX-512** durante a compilação, ajustando as rotinas da biblioteca GGML para explorar o máximo desempenho possível.

| Extensão suportada | Desempenho estimado            |
| ------------------ | ------------------------------ |
| Sem AVX            | Execução lenta ou incompatível |
| AVX                | Execução básica                |
| AVX2               | 2–4× mais rápido               |
| AVX-512            | 5–8× mais rápido               |

## Verificando suporte AVX no sistema

```bash
lscpu | grep avx
```

Se o resultado exibir `avx`, `avx2` ou `avx512`, sua CPU oferece suporte.
Caso contrário, o desempenho será significativamente inferior.

## Deploy em Kubernetes com suporte AVX

Ao executar o LLaMA.cpp em Kubernetes, é essencial garantir que os pods sejam agendados apenas em nós com suporte a AVX.

### Identificar e rotular nós compatíveis

```bash
kubectl label node <node-name> avx=true
```

### Configurar o Pod ou Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llama-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: llama
  template:
    metadata:
      labels:
        app: llama
    spec:
      nodeSelector:
        avx: "true"
      containers:
        - name: llama
          image: my-llama:latest
          resources:
            requests:
              cpu: "4"
              memory: "8Gi"
```

### Validar suporte no container

```bash
kubectl exec -it llama-deployment-xxxx -- lscpu | grep avx
```

Se não aparecer `avx`, o pod não está rodando em nó compatível.

### Boas práticas

Use node affinity para maior flexibilidade:

  ```yaml
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: avx
            operator: In
            values:
            - "true"
  ```

---

## Referências

1. [ggml-org/llama.cpp – GitHub](https://github.com/ggml-org/llama.cpp)
2. [abetlen/llama-cpp-python – GitHub](https://github.com/abetlen/llama-cpp-python)
3. [Intel – Advanced Vector Extensions (AVX) Overview](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
4. [Wikipedia – Advanced Vector Extensions](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions)
5. [Kubernetes Official Docs – Node Affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
