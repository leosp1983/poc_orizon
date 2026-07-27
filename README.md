# poc_orizon

## Objetivo

Prova de conceito de EDA (Event-Driven Ansible) integrada ao Zabbix: recebe webhooks de alertas (espaço em disco crítico, serviço parado) e dispara automaticamente uma ação de remediação (reinicia o serviço ou limpa um diretório) no servidor Linux ou Windows correspondente.

## Como funciona

- `rulebooks/rulebook_zabbix.yaml`: escuta webhooks do Zabbix na porta 5000. Para cada tipo de alerta (espaço em disco crítico ou serviço parado, em Linux ou Windows), dispara o job template `poc_orizon` com as variáveis extraídas do evento.
- `poc_orizon.yaml`: valida se o host alarmado é Linux (porta 22) ou Windows (porta 5985) via `roles/inventory`, e roda a role `alertas` (reinicia o serviço ou remove o arquivo/diretório de teste) no host correspondente.

## Requisitos

- EDA com a fonte `ansible.eda.webhook` configurada para receber alertas do Zabbix.
- Credenciais WinRM para os hosts Windows.

## Uso

```bash
ansible-playbook poc_orizon.yaml -e "server=NOME_DO_HOST winrm_user=... winrm_password=..."
```

## Segurança

- Uma credencial WinRM real do laboratório pessoal do usuário (`lcsilva@LCS.LOCAL` / senha real em texto plano) estava hardcoded em `poc_orizon.yaml` — removida e convertida em `{{ winrm_user }}`/`{{ winrm_password }}`.
