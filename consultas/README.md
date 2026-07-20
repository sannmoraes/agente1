# Agente de Consultas ERP MS Pantanal

## O que é
Agente de consulta para o ERP MS Pantanal, construído com Claude Code. Responde dúvidas de
uso do sistema, consulta dados/registros reais e consulta configurações/parâmetros do ERP.

Não diagnostica erros — para isso existe o agente de suporte, na pasta [`../suporte`](../suporte).

O comportamento e as regras de resposta do agente estão definidos em [CLAUDE.md](CLAUDE.md).

## Como rodar
Requer o [Claude Code](https://claude.ai/code) instalado e o conector MCP do Google Drive
configurado (fonte única de dados do agente, compartilhada com o agente de suporte — ver seção 5
do [CLAUDE.md](CLAUDE.md)).

```
claude
```

## Manutenção
Mantido por Sandro.
