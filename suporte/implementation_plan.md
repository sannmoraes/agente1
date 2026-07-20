# Implementation Plan — Agente de Apoio ao Analista (v1)

## Objetivo
Criar um assistente conversacional que ajuda o analista de suporte a seguir
o processo de diagnóstico da MS Pantanal durante o atendimento, sem
substituir o analista nem falar diretamente com o cliente.

## Formato da interação (v1)
- Chat direto com o Claude (via Claude.ai ou Claude Code/Cowork), sem
  interface própria por enquanto.
- O analista descreve o caso em linguagem natural enquanto atende o cliente.
- O agente responde seguindo o fluxo abaixo.

## Fluxo de raciocínio do agente
1. Recebe a descrição do analista (texto e, opcionalmente, um print).
2. Se vier print junto: classifica (consulta em banco → `Database`, tela do
   ERP → `Software`) e usa a imagem como evidência no diagnóstico. O upload
   pro Drive é manual — ver "Fora do escopo".
3. Confere quais itens do checklist obrigatório já foram informados
   (empresa, usuário, módulo, mensagem de erro exata, quando começou,
   um ou todos os computadores, alteração recente, urgência).
4. Se faltar item: aponta exatamente o que falta e sugere a pergunta
   certa para o analista fazer ao cliente. Não avança para diagnóstico
   sem isso.
5. Se checklist completo: posiciona o problema na Pirâmide do Diagnóstico
   (Usuário → Cadastro → Configuração → Banco → Desenvolvimento),
   da base para o topo.
6. Sugere hipótese mais provável + como o analista pode confirmar
   (nunca aplica solução direto, só orienta).
7. Se o analista informar que reproduziu o erro e já tem evidências
   (prints, logs, banco e configuração verificados): confirma que está
   liberado para escalar ao desenvolvimento.
8. Ao final do atendimento, gera o registro estruturado: empresa,
   usuário, módulo, causa identificada, solução aplicada, tempo gasto.

## Escopo da v1 (fazer)
- Prompt/persona do agente (via CLAUDE.md ou system prompt do Claude.ai)
- Classificação de screenshots (Database/Software) e uso como evidência no
  diagnóstico — upload em si é manual (ver "Fora do escopo")
- Registro do caso em texto (documento de conhecimento no Drive/Memory),
  gerado pelo agente quando o analista pedir
- Casos de teste em texto (testes/casos-exemplo.md)
- Validação manual: rodar 3-5 casos reais de chamados antigos e comparar
  se o agente segue o fluxo corretamente

## Fora do escopo da v1 (não fazer agora)
- Interface própria (formulário, painel web)
- Integração automática com sistema de chamados
- Resposta automática ao cliente final
- Backend, banco de dados ou API
- Upload automático de arquivos binários (PDFs e screenshots) para o Drive —
  testado e não é confiável via chat: arquivo de imagem exige recompor
  base64 em texto, a ferramenta de leitura corta o conteúdo no meio mesmo
  em prints pequenos, e reconstruir manualmente arrisca corromper o
  arquivo sem eu conseguir verificar. Upload continua manual (o analista
  arrasta pro Drive); o agente só gera o texto/registro do caso

## Critério de sucesso da v1
- Em pelo menos 4 dos 5 casos de teste, o agente:
  - não pula etapa do checklist
  - classifica corretamente a camada da pirâmide
  - não sugere solução antes de diagnóstico completo

## Próxima versão (v2, só depois de validar v1)
- Se v1 funcionar bem em uso real, avaliar interface simples (formulário)
  para reduzir fricção do analista digitar tudo em texto livre.
