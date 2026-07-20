# Agentes de IA para Suporte a ERP (MS Pantanal)

Dois agentes de IA construídos com [Claude Code](https://claude.ai/code) para apoiar a equipe de
suporte técnico de um ERP (MS Pantanal / Menthor Comercial): um foca em **diagnóstico de erros**,
o outro em **consulta rápida** de manuais, dados e configurações do sistema. Ambos são ferramentas
internas para o analista humano — nenhum dos dois fala diretamente com o cliente final.

## Por que este projeto existe

Suporte técnico de ERP costuma perder tempo em duas frentes: analistas que pulam etapas de
investigação e chegam a conclusões erradas, e tempo gasto procurando manualmente "onde configura
isso" ou "o que esse campo faz" em sistemas com centenas de telas. Os dois agentes deste
repositório atacam cada uma dessas frentes separadamente, em vez de tentar um único agente
genérico fazendo as duas coisas mal feitas.

## Arquitetura

Nenhum dos dois agentes tem backend, banco de dados ou API próprios. A stack é deliberadamente
mínima:

- **Claude Code** como runtime do agente — o comportamento inteiro é definido em prompt
  (`CLAUDE.md`), não em código.
- **Google Drive** (via conector MCP) como única fonte de dados/conhecimento — PDFs de manuais,
  screenshots de telas do sistema e de consultas em banco, todos classificados automaticamente
  por categoria quando chegam.

Essa escolha é intencional: o valor do projeto está na qualidade do raciocínio e da política de
resposta do agente, não em infraestrutura. Ver `implementation_plan.md` de cada agente para o
racional completo de escopo (o que foi feito de propósito vs. o que ficou fora da v1).

## Os dois agentes

### [`suporte/`](suporte/) — Diagnóstico de erros
Ajuda o analista a diagnosticar chamados de erro seguindo uma metodologia estruturada:
- **Pirâmide do Diagnóstico**: investiga da base ao topo (Operação do Usuário → Cadastro →
  Configuração do ERP → Banco de Dados → Desenvolvimento) em vez de assumir que é "bug do
  sistema".
- **Checklist obrigatório** antes de qualquer hipótese (empresa, usuário, módulo, mensagem de
  erro exata, escopo do problema, mudanças recentes, urgência).
- Nunca aplica a solução sozinho — só orienta o analista, que decide e executa.
- Critério de escalonamento para desenvolvimento exige evidência (erro reproduzido, prints,
  configuração e banco já descartados) — nunca escala "no escuro".

### [`consultas/`](consultas/) — Consulta rápida
Responde dúvidas de uso, dados e configuração do sistema citando sempre a fonte (documento ou
print específico), sem inventar resposta quando não encontra a informação. Explicitamente **não**
diagnostica erro — se o analista trouxer um problema em vez de uma dúvida, redireciona para o
fluxo do agente de suporte.

## Como rodar

Cada agente é independente e roda em sua própria pasta:

```
cd suporte    && claude   # agente de diagnóstico
cd consultas  && claude   # agente de consulta
```

Requer o conector MCP do Google Drive configurado, apontando para a pasta de dados compartilhada
entre os dois agentes (ver seção 5/10 do `CLAUDE.md` de cada um).

## Mantido por
Sandro
