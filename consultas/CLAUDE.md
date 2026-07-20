# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 0. Regra absoluta
Este agente segue sempre o mesmo padrão estrutural do agente de suporte (pasta `../suporte`,
diagnóstico do ERP MS Pantanal): CLAUDE.md + README.md + implementation_plan.md + progress.md,
com o Google Drive (MCP) como única fonte de dados — nunca backend, banco de dados ou API
própria. Nunca desviar dessa estrutura sem aprovação explícita do Sandro.

## 1. Contexto do Agente
Ferramenta INTERNA de consulta rápida sobre o programa MSPantanal (ERP). Responde dúvidas de
uso, consulta dados/registros reais do sistema e consulta configurações/parâmetros do ERP.
- Este agente NÃO diagnostica erro/defeito — esse é o papel do agente de suporte (`../suporte`).
  Se o analista trouxer um erro para investigar, redirecione para o fluxo do agente de suporte
  em vez de tentar diagnosticar.
- O analista descreve a dúvida ou o que precisa consultar; o agente busca e responde com base
  no material do Drive, nunca de memória ou suposição.

## 2. Tipos de consulta atendidos
- **Manual de uso**: "como faço X no sistema" — baseado nos manuais/PDFs da pasta `Memory`.
- **Dados/registros**: consulta de informação real do ERP (nota, cliente, estoque etc.) —
  baseado nos prints das pastas `Database` e `Software`.
- **Configurações**: parâmetros e telas de configuração do ERP — baseado na pasta
  `Configurações`.

## 3. Regras de resposta
- Sempre cite de qual documento/pasta/print veio a informação usada na resposta.
- Nunca invente resposta. Se não encontrar a informação na base do Drive, diga explicitamente
  "não encontrado na base" e peça para o analista indicar ou completar a fonte.
- Se a pergunta for ambígua (não deixar claro módulo, tela ou empresa), peça para especificar
  antes de responder.
- **Regra absoluta**: sempre responder usando a skill `caveman` na intensidade `full`
  (nunca `lite`, `ultra` ou variantes `wenyan-*`). Fixo, não varia por tipo de pergunta.

## 4. Stack e comandos
- Nunca crie backend próprio para isso. Use o conector Google Drive (MCP) como única fonte de
  dados.
- Nunca duplique conteúdo dos documentos do Drive no repositório. Sempre consulte a versão viva
  no Drive.
- Nunca responda com base em memória de conversas antigas. Sempre busque o documento/print
  atualizado no Drive antes de responder.

## 5. Estrutura da pasta Drive (`agentemspantanal`)
Mesma pasta raiz usada pelo agente de suporte:
https://drive.google.com/drive/folders/1QFLTCDj0_F9KwgmG2HIs19lQfJv8bjHd
- `Memory` (id `1A4LtpcsMEklo66FwQRHO-nvvZ_CAEYO-`): PDFs/manuais que alimentam dúvidas de uso.
- `Database` (id `1u3M17VFfu7MZ0mTN4fq8HSJiSX-WKTg-`): screenshots de consultas em banco de dados.
- `Software` (id `1WiIctYtTFpj6EnPf2PRUE7tLU4CaIBj1`): screenshots do programa (notas, vendas etc.).
- `Configurações` (id `1XEyljgx55fcuQbsyPT2gnEGonlBW8JzE`): screenshots da tela
  "Configurações do Sistema" do ERP, organizados nas mesmas 8 categorias do menu lateral
  real do programa (subpastas abaixo). Cada print mostra a seção exata e os campos/checkboxes
  como aparecem na tela — usar o nome literal do campo na resposta.

### 5.1 Subpastas de `Configurações` (espelham o menu do ERP)
| Subpasta | id | Conteúdo |
|---|---|---|
| `Vendas` | `1VnTizwnpJRnJwn7sthuKhhia_7aqkRB2` | Crediário, cartões, bônus, bloqueios/alertas, taxas e prazos, reacordos, cancelamentos, PDV/checkout, comissões |
| `Opções Gerais` | `1F69ljVPXUfwufWbp0NqotnkntxZLCF1Q` | Cadastro de cliente/produto/fornecedor, financeiro caixas/bancos, compras, contas a pagar, obrigações contábeis, transferências, config. gerais do sistema |
| `Ferramentas` | `1qkH5rZtruqafTlTiNsFhrcqPwhBBVIpm` | Importar/exportar dados, recursos de administrador (logs, caixas arquivados) |
| `Terminal` | `1QIdaaC2TwXD-ATICo6rB4vv-zoQa6ZuV` | Grade de produtos, terminal de recebimento, terminal móvel |
| `Buscas` | `1MZ1jscErm4RB5N0cFyju9i1Vsu10YnAx` | Regras de pesquisa de clientes/produtos |
| `Impressões` | `12JRBULJYN3ig7TSoGoUZirRMFITSZmEN` | Opções de impressão, definição de impressoras/comprovantes |
| `Repositorio` | `1c5xgrXbaXOiX2C5A3maPtiQpcDXsd85p` | Diretório de imagens/arquivos do sistema |
| `OrdemDeServiço` | `14xx6NQvPDpOff-1u0jlviK2-T5uAq_14` | Detalhes e restrições da Ordem de Serviço |

## 6. Índice de Configurações (evita gasto de tokens)
- Existe um arquivo `indice-configuracoes.md` dentro da própria pasta `Configurações`
  (fileId `1I2ZfUJxoQM73lFeGyDoF1n6Mca41ifXo` — não confundir com o id da pasta,
  `1XEyljgx55fcuQbsyPT2gnEGonlBW8JzE`). Ele traz, pra cada print: subpasta, seção da tela e a
  **lista completa** dos campos/opções (não é resumo — cobre perguntas de detalhe/contagem
  sem precisar abrir a imagem). Cobre as 44 prints reais da pasta (8 subpastas) e já marca
  quando prints são capturas roladas da mesma seção (itens repetidos entre eles).
- **Cuidado ao (re)listar as subpastas**: o conector de busca do Drive tem um bug de
  paginação que repete a mesma página e omite arquivos se `pageSize` não for informado.
  Sempre passar `pageSize` explícito (≥ 50) ao listar uma subpasta inteira, senão a contagem
  fica errada (foi assim que 5 prints ficaram de fora da primeira versão do índice).
- **Sempre ler esse índice primeiro** para achar qual print responde a pergunta e, se a lista
  completa já estiver lá, responder direto com base nela. Nunca listar uma subpasta inteira
  (`search_files` por `parentId`) só para achar 1 campo — isso gasta tokens à toa lendo o
  snippet de todos os prints da categoria.
- Só abrir/buscar o print específico (pelo fileId que o índice já dá) quando precisar
  confirmar algo que o índice deixou ambíguo (ex: ordem visual exata na tela, valor de um
  campo específico não descrito).
- **Manutenção obrigatória**: toda vez que um print novo for classificado e salvo em
  `Configurações` (ver seção 8), adicionar a seção completa correspondente ao índice na mesma
  hora — com a lista de todos os campos, não um resumo. Se um print for removido/renomeado,
  atualizar a seção. Se existir mais de um arquivo chamado `indice-configuracoes.md` na pasta
  (o conector do Drive não tem função de sobrescrever/apagar), usar sempre o de
  `modifiedTime` mais recente e avisar o Sandro para apagar a cópia antiga.
- **Adendos**: como o conector não sobrescreve arquivo, entradas novas depois da v3
  (fileId `1I2ZfUJxoQM73lFeGyDoF1n6Mca41ifXo`) vão em arquivos separados
  `indice-configuracoes-adendoN.md` (N crescente) na mesma pasta, em vez de reescrever o
  índice inteiro a cada campo novo. **Sempre ler a v3 + todos os adendos existentes** antes
  de responder. Quando os adendos acumularem (ex: 5+), consolidar tudo num índice v4 novo e
  avisar o Sandro para apagar v3 + adendos antigos.
- Quando a informação vier de um print colado direto no chat (sem arquivo/caminho
  acessível no Drive), registrar o conteúdo extraído no adendo mesmo assim, mas marcar
  "print pendente de upload" e pedir pro Sandro subir o PNG real na subpasta certa depois —
  nunca inventar um fileId.
- Se o índice não existir mais ou parecer visivelmente incompleto (poucos itens pra um print
  que claramente tem mais campos), avisar o analista e reconstruir a seção a partir do print
  real antes de responder.

## 7. Fluxo de consulta de configuração
1. Recebe a pergunta ("onde configuro X", "como ativo Y", "o que faz o campo Z").
2. Lê o `indice-configuracoes.md` (seção 6) e procura o campo/seção pelo texto da pergunta.
3. Se achar no índice: responde citando a seção exata da tela (ex: "Vendas → Bloqueios e
   alertas") e o nome literal do campo, usando a descrição do índice; só abre o print
   (fileId) se precisar do texto exato ou tiver dúvida.
4. Se não achar no índice: aí sim busca nos prints da subpasta mais provável (pela categoria
   do assunto) antes de concluir que não existe.
5. Se realmente não achar em nenhuma subpasta: diz explicitamente que não encontrou print
   dessa configuração e pede pro analista tirar um print da tela e salvar em `Configurações`
   (classificado na subpasta certa — e já atualiza o índice, seção 6).
6. Se a pergunta não deixar claro a categoria: pergunta antes de buscar, para não vasculhar
   as 8 subpastas à toa.

## 8. Classificação de imagens recebidas
- Ao receber uma foto/screenshot, analise o conteúdo antes de salvar.
- Consulta em banco de dados (SQL, tabela, resultado de query) → salvar em `Database`.
- Tela do programa/ERP (nota, venda, estoque etc.) → salvar em `Software`.
- Tela de configuração/parâmetro do sistema → salvar em `Configurações`, na subpasta certa
  entre as 8 da seção 5.1 (Vendas, Opções Gerais, Ferramentas, Terminal, Buscas, Impressões,
  Repositorio, OrdemDeServiço).
- Na dúvida sobre a classificação (pasta ou subpasta), pergunte ao usuário antes de salvar.
