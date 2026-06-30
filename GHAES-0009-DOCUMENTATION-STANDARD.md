# GHAES-0009 - Documentation Standard

## Metadados

- Codigo: GHAES-0009
- Projeto: GHAES / GSI HealthTech
- Versao: 0.1
- Status: Draft
- Data: 2026-06-29
- Responsavel: GSI HealthTech

## 1. Objetivo

Estabelecer o padrao oficial de documentacao para documentos tecnicos, institucionais, operacionais e de engenharia da GSI HealthTech, GSI ONE, Avanca Hospital e GHAES.

Este padrao tem como objetivo garantir consistencia, rastreabilidade, clareza, governanca documental e compatibilidade com os principios do GHAES.

## 2. Escopo

Este documento se aplica a:

- especificacoes GHAES;
- documentacao institucional da GSI HealthTech;
- documentacao tecnica da plataforma GSI ONE;
- documentacao operacional do Avanca Hospital;
- documentacao de integracoes, APIs e dados;
- documentos de seguranca, LGPD e auditoria;
- documentos de design system e identidade visual;
- checklists, roadmaps e decisoes tecnicas.

Este documento nao substitui normas legais, regulatorias, clinicas ou contratuais aplicaveis.

## 3. Principios de documentacao

Toda documentacao deve seguir os seguintes principios:

- Clareza: o conteudo deve ser compreensivel para seu publico-alvo.
- Precisao: afirmacoes tecnicas, operacionais e institucionais devem ser verificaveis.
- Rastreabilidade: decisoes, versoes, responsaveis e alteracoes relevantes devem ser identificaveis.
- Objetividade: o documento deve evitar redundancia, opiniao informal ou linguagem ambigua.
- Compatibilidade: o conteudo deve respeitar os principios e limites do GHAES.
- Responsabilidade humana: documentos devem registrar responsaveis, revisores ou areas proprietarias quando aplicavel.
- Atualizacao controlada: mudancas documentais devem preservar historico e contexto.

## 4. Estrutura minima obrigatoria

Todo documento oficial deve conter, quando aplicavel:

- Titulo
- Codigo
- Projeto
- Versao
- Status
- Data
- Responsavel
- Objetivo
- Escopo
- Contexto
- Conteudo tecnico
- Regras ou requisitos
- Riscos e cuidados
- Proximas acoes
- Historico de versoes

Campos nao aplicaveis devem ser mantidos como "Nao aplicavel" quando sua ausencia puder gerar ambiguidade.

## 5. Metadados obrigatorios

Os metadados devem aparecer no inicio do documento, preferencialmente logo apos o titulo.

Metadados obrigatorios:

- Codigo
- Projeto
- Versao
- Status
- Data
- Responsavel

Metadados recomendados:

- Area proprietaria
- Revisores
- Publico-alvo
- Documento substituido
- Documentos relacionados

## 6. Status documentais oficiais

Os status documentais oficiais sao:

- Draft: documento em elaboracao inicial, ainda nao aprovado para uso formal.
- Em revisao: documento submetido a avaliacao tecnica, institucional ou operacional.
- Aprovado: documento validado pela area responsavel.
- Em uso: documento aprovado e vigente para aplicacao pratica.
- Substituido: documento que perdeu vigencia por ter sido substituido por uma nova versao ou novo documento.
- Arquivado: documento mantido apenas para historico, sem uso operacional vigente.

Um documento nao deve ser considerado vigente sem status claro.

## 7. Padrao de codigos por familia

Os codigos documentais devem seguir uma familia, um numero sequencial e um titulo descritivo.

Familias oficiais sugeridas:

- GHAES-0000: especificacoes GHAES.
- GSI-DOC-000: documentacao geral da GSI HealthTech.
- GSI-ONE-000: documentacao da plataforma GSI ONE.
- AVH-000: documentacao do Avanca Hospital.
- API-000: integracoes e APIs externas.
- DB-000: banco de dados.
- SEC-000: seguranca, LGPD e auditoria.
- DESIGN-000: design system e identidade visual.

Formato recomendado para arquivos:

```text
CODIGO-TITULO-DESCRITIVO.md
```

Exemplo:

```text
GHAES-0009-DOCUMENTATION-STANDARD.md
```

## 8. Padrao de linguagem

A linguagem documental deve ser:

- tecnica;
- institucional;
- objetiva;
- impessoal quando o documento representar regra, padrao ou decisao formal;
- direta quanto a riscos, limites e responsabilidades.

Deve-se evitar:

- linguagem informal;
- termos promocionais sem funcao tecnica;
- afirmacoes nao verificadas;
- siglas sem definicao previa;
- referencias a processos, ferramentas ou normas externas nao adotadas oficialmente.

## 9. Regras para documentos publicos

Documentos publicos devem:

- conter apenas informacoes aprovadas para divulgacao externa;
- evitar dados sensiveis, credenciais, identificadores internos ou informacoes de pacientes;
- apresentar escopo e limites de uso;
- indicar status, versao e responsavel institucional;
- evitar compromissos tecnicos, legais ou comerciais nao aprovados.

Documentos publicos nao devem expor arquitetura interna sensivel, controles de seguranca detalhados ou informacoes operacionais restritas.

## 10. Regras para documentos internos

Documentos internos devem:

- indicar area responsavel e publico-alvo;
- registrar contexto suficiente para execucao, revisao ou auditoria;
- separar fatos, decisoes, riscos e proximas acoes;
- proteger informacoes sensiveis conforme sua natureza;
- manter historico de versoes.

Documentos internos podem conter detalhes operacionais, desde que o acesso e o compartilhamento sejam compativeis com sua finalidade.

## 11. Regras para documentos tecnicos

Documentos tecnicos devem:

- descrever objetivo, escopo e contexto antes da solucao;
- explicitar requisitos, premissas, dependencias e restricoes;
- registrar riscos, impactos e cuidados;
- indicar criterios de validacao quando aplicavel;
- evitar alterar comportamento de sistemas por inferencia documental nao aprovada.

Quando houver relacao com software, banco de dados, seguranca, integracoes ou operacoes clinicas, o documento deve identificar limites de responsabilidade e pontos que exigem revisao humana.

## 12. Regras para checklists

Checklists devem:

- ter objetivo claro;
- conter itens verificaveis;
- usar marcadores consistentes;
- separar itens obrigatorios de itens recomendados quando necessario;
- indicar responsavel ou area executora;
- incluir criterio de conclusao.

Itens de checklist devem ser formulados como acoes ou verificacoes objetivas.

## 13. Regras para roadmaps

Roadmaps devem:

- apresentar objetivo e horizonte temporal;
- organizar entregas por fase, marco ou periodo;
- diferenciar itens planejados, em andamento, concluidos e bloqueados;
- registrar dependencias, riscos e premissas;
- evitar promessas externas sem aprovacao formal;
- ser atualizados quando houver mudanca material de prioridade, prazo ou escopo.

Roadmaps devem representar planejamento controlado, nao compromisso irrevogavel.

## 14. Regras para decisoes tecnicas

Decisoes tecnicas devem:

- registrar contexto e problema;
- apresentar alternativas consideradas;
- declarar a decisao aprovada;
- justificar a decisao;
- registrar impactos, riscos e criterios de revisao;
- identificar responsavel e data.

Decisoes tecnicas devem ser rastreaveis e revisaveis quando novas informacoes alterarem premissas relevantes.

## 15. Regras de versionamento

O versionamento documental deve seguir formato numerico simples:

- 0.x: versoes iniciais, rascunhos ou documentos em estruturacao.
- 1.0: primeira versao aprovada para uso formal.
- 1.x: ajustes incrementais, revisoes menores ou complementos.
- 2.0: revisao maior, reestruturacao relevante ou mudanca de escopo.

Toda alteracao relevante deve ser registrada no historico de versoes.

Documentos substituidos devem indicar o novo documento ou a nova versao vigente quando aplicavel.

## 16. Historico de versoes

| Versao | Data | Responsavel | Alteracoes |
| --- | --- | --- | --- |
| 0.1 | 2026-06-29 | GSI HealthTech | Criacao inicial do padrao oficial de documentacao. |

## 17. Proximas acoes

- Revisar este padrao com as areas responsaveis.
- Definir responsaveis formais por familias documentais.
- Aplicar este padrao aos novos documentos oficiais.
- Avaliar documentos existentes antes de qualquer migracao futura.
