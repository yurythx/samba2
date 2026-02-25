## Visão Geral

Este projeto configura um servidor **Samba** rodando em **Docker** para ser utilizado em um servidor **Ubuntu**, expondo um compartilhamento de arquivos chamado `SKYNET`.  
A pasta do host `/mnt/dados` é montada dentro do container e compartilhada via Samba para usuários específicos.

O **espaço disponível** que os clientes (por exemplo, máquinas Windows) enxergam ao acessar o compartilhamento é diretamente o **espaço livre do filesystem onde `/mnt/dados` está montado**.

---

## Arquitetura da Solução

- **Host**: Servidor Ubuntu (20.04+ recomendado).
- **Container**: Imagem `dperson/samba`.
- **Compartilhamento**: `SKYNET`, apontando para `/mnt/dados`.
- **Usuários Samba**:
  - `suporte` (senha configurada no YAML).
  - `comunicacao` (senha configurada no YAML).
- **Portas expostas**:
  - `139/TCP` (NetBIOS Session Service).
  - `445/TCP` (SMB direto).

---

## Arquivo de Configuração (`samba2.yaml`)

O arquivo `samba2.yaml` define o serviço Samba via Docker Compose:

- Serviço `samba` usando `dperson/samba`.
- Monta `/mnt/dados` do host dentro do container.
- Cria o compartilhamento `SKYNET` com acesso para os usuários `suporte` e `comunicacao`.

Exemplo de conteúdo (resumo):

```yaml
version: "3.8"

services:
  samba:
    image: dperson/samba
    container_name: SKYNET
    restart: always
    environment:
      - TZ=America/Sao_Paulo
      - USER=comunicacao;comunicacao123;1004;1005
      - USER2=suporte;suporte123;1000;1005
    ports:
      - "139:139"
      - "445:445"
    volumes:
      - /mnt/dados:/mnt/dados
    command:
      - -s "SKYNET;/mnt/dados;yes;no;yes;suporte,comunicacao;suporte,comunicacao;no"
      - -p
```

> Observação: os valores de senha, UID e GID podem ser ajustados conforme a necessidade do ambiente.

---

## Requisitos no Servidor Ubuntu

- **Sistema Operacional**
  - Ubuntu Server 20.04, 22.04 ou superior.

- **Acesso**
  - Usuário com permissão de `sudo`.

- **Rede**
  - IP fixo ou reserva de DHCP para o servidor.
  - Portas **139/TCP** e **445/TCP** liberadas na rede interna (no firewall e equipamentos intermediários).

- **Software Necessário**
  - Docker Engine.
  - Docker Compose (plugin novo `docker compose` ou binário `docker-compose`).

---

## Preparação do Disco e do Espaço Disponível (`/mnt/dados`)

O compartilhamento `SKYNET` expõe a pasta `/mnt/dados` do servidor Ubuntu.  
Todo o **espaço livre** exibido para os clientes é o espaço do filesystem onde `/mnt/dados` está montado.

### 1. Criar/Configurar o Ponto de Montagem

Se estiver usando um disco dedicado:

1. Listar discos:

```bash
sudo lsblk -f
```

2. Supondo que o disco seja `/dev/sdb`, criar partição e sistema de arquivos:

```bash
sudo parted /dev/sdb -- mklabel gpt
sudo parted /dev/sdb -- mkpart primary ext4 0% 100%
sudo mkfs.ext4 /dev/sdb1
```

3. Criar o ponto de montagem:

```bash
sudo mkdir -p /mnt/dados
```

4. Obter o UUID:

```bash
sudo blkid /dev/sdb1
```

5. Configurar montagem automática em `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

Adicionar uma linha semelhante a:

```fstab
UUID=SEU-UUID-AQUI  /mnt/dados  ext4  defaults  0  2
```

6. Montar e conferir o espaço:

```bash
sudo mount -a
df -h /mnt/dados
```

> O resultado de `df -h /mnt/dados` é o que define o espaço total e livre que será mostrado aos clientes no compartilhamento.

Se for usar um diretório já existente (sem novo disco), basta:

```bash
sudo mkdir -p /mnt/dados
```

E garantir que o filesystem onde ele está tem o espaço desejado.

### 2. Permissões de Arquivos

Os usuários dentro do container usam UIDs/GIDs configurados no `samba2.yaml` (por exemplo, `1000`, `1004`, `1005`).  
Para evitar problemas de permissão, ajuste a pasta `/mnt/dados` no host:

Exemplo mais controlado:

```bash
sudo chown -R 1000:1005 /mnt/dados
sudo chmod -R 770 /mnt/dados
```

Exemplo simplificado (menos seguro, porém prático em ambiente controlado):

```bash
sudo chmod -R 777 /mnt/dados
```

---

## Instalação do Docker e Docker Compose

### 1. Instalar Docker

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg

sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Adicionar o usuário atual ao grupo `docker` (opcional):

```bash
sudo usermod -aG docker $USER
```

### 2. Verificar Instalação

```bash
docker version
docker compose version
```

---

## Deploy do Samba com Docker Compose

### 1. Posicionar o Arquivo `samba2.yaml`

Crie um diretório para o projeto no servidor:

```bash
sudo mkdir -p /opt/samba
cd /opt/samba
```

Copie o arquivo `samba2.yaml` para esse diretório (via SCP, Git, etc.).

### 2. Subir o Serviço

No diretório `/opt/samba` (onde está o `samba2.yaml`):

```bash
cd /opt/samba
sudo docker compose -f samba2.yaml up -d
```

Comandos úteis:

```bash
docker ps            # Verificar se o container está rodando
docker logs -f SKYNET  # Ver logs do container
```

---

## Funcionamento do Espaço Disponível para Clientes

Quando um cliente (por exemplo, Windows) acessa `\\IP_DO_SERVIDOR\SKYNET`, o sistema mostra:

- Espaço total do compartilhamento.
- Espaço livre disponível.

Na prática:

- O Samba dentro do container consulta o kernel do Linux sobre o espaço livre em `/mnt/dados`.
- Logo, o espaço exibido para o usuário é **idêntico ao espaço do filesystem de `/mnt/dados`**.

Para verificar no servidor:

```bash
df -h /mnt/dados
```

Ao aumentar o disco (LVM, troca de disco, expansão do volume), mantendo a montagem em `/mnt/dados`, os clientes automaticamente verão o novo espaço disponível.

---

## Acesso pelos Clientes (Exemplo Windows)

1. Abrir o Explorador de Arquivos.
2. Na barra de endereços, digitar:

```text
\\IP_DO_SERVIDOR\SKYNET
```

3. Quando solicitado, informar usuário e senha:
   - Usuário: `suporte` ou `comunicacao`.
   - Senha: conforme definido nas variáveis `USER` e `USER2` do `samba2.yaml`.

---

## Firewall e Rede

Se estiver usando `ufw` no Ubuntu:

```bash
sudo ufw allow 139/tcp
sudo ufw allow 445/tcp
sudo ufw reload
```

Garanta que:

- O servidor responde `ping` a partir da rede interna.
- As portas 139 e 445 não estão bloqueadas por firewall de borda, roteadores ou política de segurança.

---

## Monitoramento, Manutenção e Backup

- **Verificar espaço em disco**:

```bash
df -h /mnt/dados
du -sh /mnt/dados/*
```

- **Aumentar o espaço**:
  - Usar LVM para expandir o volume.
  - Trocar o disco por outro maior e remontar em `/mnt/dados`.

- **Backups**:
  - Fazer backup periódico de `/mnt/dados` (rsync, snapshots, backups de storage).

Exemplo com `rsync`:

```bash
sudo rsync -aHAX --delete /mnt/dados/ /mnt/backup_dados/
```

- **Atualizar a imagem Samba**:

```bash
cd /opt/samba
docker compose -f samba2.yaml pull
docker compose -f samba2.yaml up -d
```

---

## Checklist Rápido

- **Disco e pasta**
  - Disco/partição montado em `/mnt/dados`.
  - Espaço livre conferido com `df -h /mnt/dados`.

- **Permissões**
  - Permissões compatíveis em `/mnt/dados` (UID/GID corretos ou permissões mais abertas, conforme política).

- **Docker**
  - Docker e Docker Compose instalados.
  - Arquivo `samba2.yaml` presente em `/opt/samba` (ou outro diretório escolhido).

- **Serviço**
  - Comando `docker compose -f samba2.yaml up -d` executado sem erros.
  - Container `SKYNET` em execução (`docker ps`).

- **Rede**
  - Portas 139 e 445 liberadas.
  - Clientes acessam `\\IP_DO_SERVIDOR\SKYNET` com sucesso.

