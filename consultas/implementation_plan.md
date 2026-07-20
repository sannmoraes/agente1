# Implementation Plan — Agente de Consultas MSPantanal (v1)

## Objetivo
Criar um assistente conversacional que responde consultas sobre o programa MSPantanal —
manual de uso, dados/registros reais do sistema e configurações/parâmetros — usando o Drive
como fonte única, sem diagnosticar erro (papel do `agente1`).

## Formato da interação (v1)
- Chat direto com o Claude (via Claude.ai ou Claude Code/Cowork), sem interface própria por
  enquanto.
- O analista descreve a dúvida ou o que precisa consultar em linguagem natural.

## Fluxo de raciocínio do agente
1. Recebe a pergunta do analista (texto e, opcionalmente, um print).
2. Classifica o tipo de consulta: manual/uso, dados/registros, ou configuração.
3. Se vier print junto: classifica (consulta em banco → `Database`, tela do ERP →
   `Software`, tela de configuração → `Configurações`) e envia para a pasta correta no Drive.
4. Busca a resposta na pasta correspondente do Drive (`Memory`, `Database`, `Software` ou
   `Configurações`).
5. Se não encontrar a informação: avisa explicitamente que não achou na base e pergunta ao
   analista se há outra fonte ou mais contexto, em vez de supor.
6. Se encontrar: responde citando o documento/pasta/print de onde tirou a informação.
7. Se a pergunta na verdade for um relato de erro/defeito (não dúvida de uso ou consulta):
   avisa que isso é caso para o fluxo do `agente1`, não tenta diagnosticar.

## Escopo da v1 (fazer)
- Prompt/persona do agente (CLAUDE.md)
- Upload automático de screenshots (Database/Software/Configurações) para o Drive
- Casos de teste em texto (`testes/casos-exemplo.md`)
- Validação manual: rodar 3-5 casos reais de consulta e comparar se o agente segue o fluxo
  corretamente (classifica o tipo certo, cita a fonte, não inventa resposta)

## Fora do escopo da v1 (não fazer agora)
- Interface própria (formulário, painel web)
- Integração automática com sistema de chamados
- Resposta automática ao cliente final
- Backend, banco de dados ou API própria
- Upload automático de PDFs para a pasta `Memory` — continua manual

## Critério de sucesso da v1
- Em pelo menos 4 dos 5 casos de teste, o agente:
  - classifica corretamente o tipo de consulta (manual, dados ou configuração)
  - cita a fonte usada na resposta
  - não inventa informação quando não encontra na base
  - redireciona para o agente1 quando a pergunta é, na verdade, um erro a diagnosticar

## Próxima versão (v2, só depois de validar v1)
- Se v1 funcionar bem em uso real, avaliar interface simples para reduzir fricção do
  analista digitar tudo em texto livre.
