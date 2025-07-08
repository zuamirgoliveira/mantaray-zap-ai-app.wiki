## 1. Introdução

Este Documento de Requisitos de Produto (PRD) descreve o escopo, as funcionalidades e as especificações técnicas para a aplicação **Manta Ray Zap AI**, cujo objetivo é conectar a conta pessoal de WhatsApp do usuário ao ChatGPT, permitindo respostas automáticas e sumarizações de conversas.

## 2. Visão Geral do Produto

* **Nome**: Manta Ray Zap AI
* **Descrição**: Aplicativo desktop nativo (Windows) para integrar WhatsApp e ChatGPT.
* **Público-alvo**: Usuários que desejam automatizar e enriquecer suas conversas privadas e em grupos do WhatsApp usando IA.

## 3. Objetivos

* Autorizar integração com WhatsApp via leitura de QR Code, sem expor interface de leitura de mensagens.
* Permitir personalização de tom e estilo de respostas através de personas.
* Gerar resumos de grupos sob demanda, compilando as principais mensagens quando solicitado.

## 4. Escopo

* **Inclusões**: Integração com WhatsApp via QR Code, cadastro de personas personalizadas, geração de respostas individuais, sumarização de grupos.

## 5. Personas (Usuário)

* **Tipo**: Profissional autônomo, gestor de comunidade, pessoa que participa de vários grupos de WhatsApp.
* **Necessidades**: Respostas rápidas, consistentes e naturais de acordo com a persona cadastrada; acompanhar conversas de grupos sem ler todas as mensagens.

## 6. Requisitos Funcionais

1. **Integração com WhatsApp**

   * Conexão automatizada via **WPPConnect**.
   * Leitura em tempo real de mensagens privadas e de grupos (exclui status).
   * Sessão persistente com QR Code para autenticação sem necessidade de novo emparelhamento a cada inicialização.

2. **Cadastro e Gerenciamento de Personas**

   * Tela para criação, edição e seleção de personas (nome, descrição, traços de personalidade).
   * Associação de persona ativa para geração de respostas pelo ChatGPT.

3. **Buffer de Mensagens**

   * Agrupamento de mensagens enviadas em sequência pelo usuário (ex: múltiplas em até 15 segundos).
   * Envio do conjunto de mensagens agrupadas ao ChatGPT como uma única entrada, garantindo contexto completo.

4. **Geração de Respostas Automáticas**

   * Encaminhamento de mensagens (ou buffer) ao ChatGPT via Assistants API.
   * Fragmentação da resposta da IA em blocos menores para não exceder limites do WhatsApp.
   * Envio das partes da resposta com intervalos curtos para evitar bloqueios ou detecção como spam.

5. **Resumo de Grupos**

   * Listagem de grupos ativos vinculados.
   * Botão para "Gerar Resumo Diário" de cada grupo, compilando as principais mensagens do dia via ChatGPT.

6. **Painel Administrativo (Opcional)**

   * Interface para visualizar chats ativos e últimos acessos.
   * Consulta de logs de mensagens processadas e erros.
   * Estatísticas básicas de uso (volume de mensagens, tempo médio de resposta, etc.).

## 7. Requisitos Técnicos

* **Frontend**: React + TypeScript + TailwindCSS, empacotados com Vite.
* **Empacotamento**: Tauri para gerar executável nativo Windows.
* **Janela Desktop**: Interface única, responsiva, estilo nativo Windows.
* **Banco de Dados**: Armazenamento leve de personas.&#x20;

  * **SQLite**: zero-config, leve, arquivo local único.
* **Integração WhatsApp**: Utilizar **WPPConnect**, pois possui manutenção ativa, documentação abrangente, melhores mecanismos de gerenciamento de sessões e menor risco de bloqueio pelo WhatsApp Web.
* **API ChatGPT**: OpenAI HTTP Client, gerenciamento de chaves no ambiente local.
* **Segurança**: Criptografia local de dados sensíveis (tokens de API) em disco.

## 7.1 APIs WPPConnect Utilizadas

Para suportar as funcionalidades do Manta Ray Zap AI, utilizaremos as seguintes funções do WPPConnect:

* **sendText(chatId, text)**

  * Envia uma mensagem de texto para o chat especificado. Usada para responder automaticamente a mensagens privadas ou de grupo.

* **reply(chatId, text)**

  * Responde diretamente a uma mensagem existente, vinculando a resposta ao ID original. Garante contexto claro em conversas.

* **sendSeen(chatId)**

  * Marca uma conversa como lida. Usada após processar a mensagem para indicar ao remetente que foi visualizada.

* **onMessage(callback)**

  * Registra um listener que dispara sempre que chega uma nova mensagem (privada ou grupo). Ponto de entrada para buffer e encaminhamento ao ChatGPT.

* **getAllChats()**

  * Retorna a lista de todos os chats ativos (privados e grupos). Usada para popular a UI e permitir seleção de grupos para resumo.

* **getAllGroups()**

  * Retorna apenas as conversas de grupo. Facilita a listagem de grupos disponíveis para geração de resumo diário.

* **startSession()** / **openSession()**

  * Inicia ou restaura uma sessão autenticada do WhatsApp Web usando as credenciais persistidas. Garante sessão persistente entre reinícios.

* **getSessionQRCode()** (método exposto pelo servidor REST ou CLI)

  * Obtém o QR Code em formato de string ou imagem para exibir no cliente e permitir o emparelhamento inicial.

* **onStateChange(callback)**

  * Listener para mudanças de status da conexão (conectado, desconectado, autenticando). Usado para exibir feedback na UI sobre o estado da sessão.

* **startTyping(chatId)**

  * Indica que o usuário (ou a IA) está digitando no chat especificado. Usado para simular status de "digitando" enquanto o ChatGPT gera uma resposta.

* **stopTyping(chatId)**

  * Envia o status de fim de digitação no chat. Usado para remover o indicador de "digitando" assim que a resposta estiver pronta.

## 7.2 APIs OpenAI Utilizadas

Para as interações com o ChatGPT, usaremos as seguintes chamadas da OpenAI:

* **POST /v1/chat/completions**
  Endpoint principal para gerar respostas de chat. Recebe um array de mensagens ({role: system/user/assistant, content}) e parâmetros (modelo, temperatura, máximo de tokens) e retorna a resposta gerada pelo modelo. ([platform.openai.com](https://platform.openai.com/docs/api-reference/chat?utm_source=chatgpt.com))

* **GET /v1/models**
  Lista todos os modelos disponíveis na conta, permitindo ao usuário escolher via .env (ex: "gpt-4o-mini", "gpt-3.5-turbo"). Útil para validar que o modelo configurado está ativo. ([platform.openai.com](https://platform.openai.com/docs/api-reference/chat?utm_source=chatgpt.com))

* **GET /v1/models/{model}**
  Recupera detalhes de um modelo específico (nome, tamanho, limites de tokens). Usado para ajustar fragmentação de respostas e controles de custo.

* **POST /v1/assistants/{assistant\_id}/chat**
  (Assistants API) Envia mensagens para um Assistente pré-configurado (persona) e recebe a resposta, simplificando a gestão de contexto e configurações de prompt. ([platform.openai.com](https://platform.openai.com/docs/api-reference/assistants?utm_source=chatgpt.com))

* **GET /v1/assistants**
  Lista os Assistentes (personas) já criados via Assistants API, caso optemos por armazená-los e gerenciá-los diretamente na plataforma OpenAI.

* **POST /v1/assistants**
  Cria um novo assistente (persona) customizado com configurações iniciais (nome, sistema de mensagens). Retorna um `assistant_id` para uso em chamadas subsequentes.

* **GET /v1/assistants/{assistant\_id}**
  Recupera detalhes de um Assistente específico, incluindo nome, descrição e configurações de sistema.

* **DELETE /v1/assistants/{assistant\_id}**
  Remove um Assistente existente, garantindo limpeza de recursos e atualização da lista de personas.

## 8. Requisitos Não Funcionais

* **Desempenho**: Latência de ida e volta ao ChatGPT inferior a 2s (dependendo da rede).
* **Usabilidade**: Fluxo de emparelhamento e envio de mensagem intuitivo em até 3 cliques.
* **Confiabilidade**: Reconexão automática ao WhatsApp em caso de queda de conexão.

## 9. Dependências e Sugestões de Infraestrutura

* **SQLite**: gerência de personas sem configuração de servidor.
* **Node.js**: runtime para módulos de integração WhatsApp.

## 10. Cronograma Estimado

| Fase                     | Atividades principais                                 | Duração   |
| ------------------------ | ----------------------------------------------------- | --------- |
| 1. Prototipação          | UI de emparelhamento QR + ambiente Tauri              | 1 semana  |
| 2. Integração WhatsApp   | Setup de biblioteca, leitura mensagens                | 2 semanas |
| 3. Cadastro de Personas  | Tela CRUD, persistência SQLite                        | 1 semana  |
| 4. ChatGPT Integration   | Envio/recebimento de mensagens, associação de persona | 2 semanas |
| 5. Sumarização de Grupos | Implementação e testes de resumo diário               | 1 semana  |
| 6. QA & Ajustes Finais   | Testes manuais, performance, documentação             | 1 semana  |

## 11. Critérios de Aceitação

* Emparelhamento via QR Code funciona sem erros.
* Persona salva e carregada corretamente.
* Respostas privadas e resumos de grupos são gerados e exibidos conforme esperado.

## 12. Glossário

* **Persona**: Perfil de personalidade configurado pelo usuário.
* **Grupo**: Conversa coletiva no WhatsApp.