O MarkAPI utiliza um modelo hospedado no Hugging Face para realizar a marcação de referências em PDFs. Siga os passos abaixo para autenticar, baixar o modelo e deixar tudo pronto no container do Django.

Pré‑requisitos
* Conta no Hugging Face
* Projeto MarkAPI em execução com Docker (container do Django ativo)
* Python/Django acessíveis dentro do container

### Passo 1 — Criar um Access Token no Hugging Face
1. Acesse: https://huggingface.co/
1. Faça login e vá em Settings > Access Tokens.
1. Crie um novo token com permissão READ.
1. Copie o valor do token.

### Passo 2 — Configurar a variável de ambiente HF_TOKEN
No Arquivo `./.envs/.local/.django`, defina a variável HF_TOKEN com o token criado.


### Passo 3 — Baixar o modelo dentro do container do Django

Acesse o bash do container do Django e rode o comando de download do modelo:
Acessar bash:
```
make django_bash
```

Comando de download do modelo:
```bash
python manage.py download_model
```
Isso fará o download do modelo padrão.

* Repositório padrão do modelo:
`
hugging-quants/Llama-3.2-3B-Instruct-Q4_K_M-GGUF
`
* Para usar outro modelo do llama, informe o argumento --repo:
```
python manage.py download_model --repo <owner>/<repo-name>
```
Exemplo:
```
python manage.py download_model --repo hugging-quants/Llama-3.2-1B-Instruct-Q4_K_M-GGUF
```

Consulte os modelos disponíveis e atualizações em [huggingface/hugging-quants](https://huggingface.co/hugging-quants).

### Exemplo de como deve ficar a configuração na aplicação do modelo do llama:

<img width="1288" height="829" alt="Screenshot 2025-11-30 at 10 18 17" src="https://github.com/user-attachments/assets/968b8211-4872-445d-9fd4-e292b15765c8" />


 