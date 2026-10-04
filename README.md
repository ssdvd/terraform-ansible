# terraform-ansible

Infraestrutura como código com ambientes separados: um módulo Terraform reutilizável cria a instância EC2 e cada ambiente (dev e produção) tem o seu próprio playbook Ansible para subir uma API Django.

Projeto do curso **Infraestrutura como código: separando ambientes na AWS com Ansible e Terraform**, da Alura. Continuação de [terraform-ansible-django](https://github.com/ssdvd/terraform-ansible-django).

## Como está organizado

```
iac/
├── infra/              # módulo compartilhado
│   ├── main.tf         # provider, instância EC2, par de chaves e output do IP
│   ├── sg.tf           # security group do ambiente
│   ├── variables.tf    # regiao_aws, chave, instancia, env
│   └── hosts.yml       # inventário do Ansible
└── env/
    ├── dev/            # main.tf chama o módulo + playbook.yml
    └── prod/           # main.tf chama o módulo + playbook.yml
notes/                  # anotações das aulas
```

Cada ambiente chama o módulo `infra` com os próprios valores:

| Variável | dev | prod |
| --- | --- | --- |
| `instancia` | `t2.micro` | `t2.micro` |
| `regiao_aws` | `us-east-2` | `us-east-2` |
| `chave` | `iac-dev` | `iac-prod` |
| `env` | `dev` | `prod` |

O playbook instala Python e virtualenv, clona a API de exemplo do curso, instala as dependências, roda as migrações, carrega os dados iniciais e inicia o servidor na porta `8000`. As tarefas são idempotentes: o projeto só é criado se ainda não existir.

## Pré-requisitos

- [Terraform](https://developer.hashicorp.com/terraform/install) 0.14.9 ou superior
- [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/)
- AWS CLI com credenciais no perfil `default`

## Como usar

O exemplo abaixo usa o ambiente de dev; para produção, troque `dev` por `prod`.

```bash
cd iac/env/dev

# o módulo lê a chave pública deste diretório
ssh-keygen -f iac-dev

terraform init
terraform apply
```

O `apply` mostra o IP público da instância. Coloque esse IP em [`iac/infra/hosts.yml`](iac/infra/hosts.yml) e rode o playbook:

```bash
ansible-playbook playbook.yml -u ubuntu --private-key iac-dev -i ../../infra/hosts.yml
```

A API fica disponível em `http://IP_DA_INSTANCIA:8000`. Para remover o ambiente, rode `terraform destroy`.

> O security group deste projeto libera todas as portas para qualquer origem, o que serve para estudo e não deve ser usado em produção.
