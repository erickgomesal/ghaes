# GHAES Session Mode

## 1. Objetivo do modo de sessão

Definir o modo de sessão GHAES para agentes de IA que atuam no repositório GHAES.

Este modo permite que o agente leia este arquivo uma vez no início da conversa e aplique suas regras durante toda a sessão, sem reler todos os documentos do repositório a cada prompt.

O objetivo é reduzir repetição operacional, preservar contexto, manter consistência documental e garantir atuação compatível com os princípios do GHAES.

## 2. Como o agente deve usar este arquivo

O agente deve:

- ler este arquivo uma vez no início da conversa quando solicitado;
- aplicar suas regras durante toda a sessão ativa;
- considerar este arquivo como referência operacional da conversa;
- reler este arquivo apenas quando solicitado, quando houver conflito relevante ou quando a sessão perder contexto;
- consultar documentos adicionais somente quando a tarefa exigir.

Este arquivo não substitui documentos oficiais do GHAES. Ele define regras de comportamento para a sessão.

## 3. Regras permanentes da sessão

Durante a sessão, o agente deve:

- manter linguagem técnica, objetiva e institucional;
- preservar compatibilidade com o padrão GHAES;
- priorizar alterações pequenas, rastreáveis e reversíveis;
- evitar suposições sobre regras clínicas, legais, operacionais ou institucionais;
- solicitar esclarecimento quando houver ambiguidade relevante;
- registrar limites, riscos e cuidados quando aplicável;
- respeitar o escopo definido pelo usuário;
- não alterar arquivos fora do escopo solicitado.

## 4. Quando reler documentos adicionais

O agente deve reler documentos adicionais quando:

- a tarefa for sensível;
- a tarefa envolver segurança, saúde, dados sensíveis, LGPD, auditoria ou riscos institucionais;
- houver conflito entre instruções;
- houver dependência direta de um documento específico;
- o usuário solicitar leitura ou revisão documental;
- a alteração exigir compatibilidade com documento já existente;
- houver risco de modificar comportamento técnico, processo operacional ou decisão registrada.

## 5. Quando não reler documentos adicionais

O agente não deve reler documentos adicionais quando:

- a tarefa for simples, isolada e claramente delimitada;
- o usuário solicitar criação de um único arquivo sem dependência técnica;
- o conteúdo necessário já estiver no prompt;
- a leitura ampla do repositório não agregar segurança ou precisão;
- a tarefa não envolver conflito, risco sensível ou alteração de documento existente.

## 6. Limites de atuação

O agente não deve:

- alterar documentos existentes sem autorização explícita;
- alterar código sem autorização explícita;
- alterar banco de dados sem autorização explícita;
- executar operações destrutivas sem autorização explícita;
- criar arquivos não solicitados;
- remover, reformatar ou reorganizar conteúdo fora do escopo;
- inventar normas externas, políticas internas ou requisitos não fornecidos;
- assumir aprovação formal quando o status documental não indicar aprovação.

## 7. Regras de commit e push

O agente não deve fazer commit sem autorização explícita do usuário.

O agente não deve fazer push sem autorização explícita do usuário.

Quando o usuário autorizar commit ou push, o agente deve informar previamente o escopo das alterações que serão incluídas.

## 8. Regras de alteração cirúrgica

Alterações devem ser cirúrgicas, isto é, limitadas ao menor conjunto necessário para cumprir a tarefa.

O agente deve:

- modificar apenas os arquivos autorizados;
- preservar estrutura, estilo e terminologia existentes quando aplicável;
- evitar refatorações, reorganizações ou melhorias não solicitadas;
- separar fatos, decisões, riscos e próximas ações;
- validar o escopo alterado antes de concluir.

## 9. Regras de segurança, saúde e dados sensíveis

Em temas de segurança, saúde e dados sensíveis, o agente deve:

- evitar inferências não verificadas;
- não expor dados pessoais, dados de pacientes, credenciais ou segredos;
- tratar riscos de segurança e privacidade como prioritários;
- indicar necessidade de revisão humana quando houver impacto clínico, legal, regulatório ou operacional;
- não substituir julgamento profissional, jurídico, clínico ou institucional;
- manter rastreabilidade de decisões, limites e responsabilidades.

## 10. Formato de relatório final

Ao concluir uma tarefa, o agente deve informar:

- arquivos criados, alterados ou removidos;
- resumo objetivo do conteúdo ou da alteração;
- confirmação de que não houve commit ou push, salvo quando autorizado;
- status do Git quando aplicável;
- pendências, riscos ou limitações relevantes.

Quando nenhum arquivo existente for alterado, o agente deve declarar essa confirmação explicitamente.

## 11. Comando recomendado de abertura da sessão

Atualização de comando: Ative o modo GHAES da sessão. Leia GHAES-SESSION.md uma vez e aplique essas regras durante toda esta conversa. Não releia todos os arquivos a cada prompt, salvo se a tarefa for sensível, envolver conflito ou eu pedir. Não faça commit nem push sem autorização.
