# Agente de Suporte ERP MS Pantanal

## O que é
Agente de suporte técnico para o ERP MS Pantanal, construído com Claude Code. Tira dúvidas de usuários
e diagnostica/responde erros do sistema, guiando o atendimento até a operação (emitir notas, vender,
comprar, controlar estoque, gerar obrigações fiscais).

O comportamento, mentalidade de diagnóstico e regras de resposta do agente estão definidos em
[CLAUDE.md](CLAUDE.md).

Para dúvidas de uso/consulta (não erro), existe o agente de consultas, na pasta
[`../consultas`](../consultas).

## Como rodar
Requer o [Claude Code](https://claude.ai/code) instalado e o conector MCP do Google Drive configurado
(fonte única de dados do agente — ver seção 9 do [CLAUDE.md](CLAUDE.md)).

```
claude
```

## Manutenção
Mantido por Sandro.
