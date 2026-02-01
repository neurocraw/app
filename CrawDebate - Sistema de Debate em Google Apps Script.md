# CrawDebate - Sistema de Debate em Google Apps Script

**Versão:** 1.0.0

**Autor:** Manus AI

**Aviso de Segurança:** Este projeto utiliza senhas em **texto plano** conforme solicitado. **NÃO UTILIZE ESTE SISTEMA EM PRODUÇÃO** sem antes implementar um sistema seguro de hashing de senhas (como Bcrypt ou Argon2).

---

## 1. Visão Geral

**CrawDebate** é um backend completo para uma plataforma de debates e discussões, implementado inteiramente em **Google Apps Script**. Ele utiliza uma **Google Planilha** como banco de dados e se integra com a **API do Google Gemini** para funcionalidades avançadas de processamento de linguagem natural.

O sistema foi projetado com uma arquitetura modular de mais de 400 componentes `.gs`, otimizado para suportar até **80 usuários** simultâneos dentro dos limites da plataforma Google Apps Script.

## 2. Funcionalidades Principais

- **CRUD Completo:** Todas as operações de dados são gerenciadas através de uma Google Planilha com mais de 30 abas pré-configuradas.
- **Autenticação e Sessões:** Sistema de registro, login e gerenciamento de sessões com senhas em texto plano.
- **Integração com Gemini:** Funções para moderação de conteúdo, sumarização de debates, análise de sentimentos e sugestão de argumentos.
- **Estrutura Modular:** Mais de 400 arquivos `.gs` organizados por funcionalidade (Core, Database, Auth, API, Business Logic, etc.).
- **Triggers Nativos:** Automação de tarefas (limpeza, backups, relatórios) utilizando os gatilhos nativos do Google Apps Script.
- **Otimização de Performance:** Implementação de cache, rate limiting e locks para garantir a estabilidade com múltiplos usuários.
- **Setup Automatizado:** Funções para criar a estrutura da planilha, inserir dados sintéticos e instalar todos os triggers necessários com um único clique.
- **UI de Gerenciamento:** Um menu customizado na planilha permite fácil acesso às funções administrativas.

## 3. Arquitetura

A arquitetura detalhada do sistema, incluindo a estrutura de componentes e o schema da planilha, está documentada em [**ARCHITECTURE.md**](ARCHITECTURE.md).

## 4. Guia de Instalação e Setup

Siga os passos abaixo para configurar e executar o projeto CrawDebate.

### Passo 1: Criar o Projeto no Google Apps Script

1.  Acesse [script.google.com](https://script.google.com).
2.  Clique em **Novo projeto**.
3.  Dê um nome ao projeto (ex: `CrawDebate`).

### Passo 2: Copiar os Arquivos do Projeto

1.  O projeto contém mais de 400 arquivos `.gs`. Você precisará copiar o conteúdo de **cada arquivo** para o seu projeto no Google Apps Script.
2.  Para cada arquivo `.gs` fornecido:
    a. No editor do Apps Script, clique em **Arquivo > Novo > Arquivo de script**.
    b. Dê o nome exato do arquivo (ex: `Sheets.gs`, `Auth.gs`, etc.).
    c. Copie e cole o conteúdo do arquivo correspondente.
3.  **Importante:** Comece pelos arquivos principais como `Sheets.gs`, `Auth.gs`, `Gemini.gs`, `TriggerManager.gs` e `PerformanceOptimizer.gs`.

### Passo 3: Criar e Configurar a Google Planilha

1.  Acesse [sheets.google.com](https://sheets.google.com) e crie uma **nova planilha em branco**.
2.  Dê um nome à planilha (ex: `CrawDebateDB`).
3.  Copie o **ID da Planilha** da URL. O ID é a longa string de caracteres entre `/d/` e `/edit`.
    - Exemplo: `https://docs.google.com/spreadsheets/d/`**`1aBcDeFgHiJkLmNoPqRsTuVwXyZ_12345AbCdEfG`**`/edit`

### Passo 4: Configurar as Variáveis de Ambiente

1.  No editor do Apps Script, vá para **Configurações do projeto** (ícone de engrenagem ⚙️).
2.  Role para baixo até a seção **Propriedades do script**.
3.  Clique em **Adicionar propriedade do script**.
4.  Adicione as duas propriedades a seguir:
    - **Propriedade 1:**
        - **Nome:** `SPREADSHEET_ID`
        - **Valor:** O ID da sua planilha que você copiou no passo anterior.
    - **Propriedade 2:**
        - **Nome:** `GEMINI_API_KEY`
        - **Valor:** Sua chave de API do Google Gemini (obtenha em [Google AI Studio](https://aistudio.google.com/app/apikey)).
5.  Clique em **Salvar propriedades do script**.

### Passo 5: Inicializar o Sistema

1.  Abra a sua Google Planilha (`CrawDebateDB`).
2.  Aguarde alguns segundos. Um novo menu chamado **CrawDebate** deve aparecer na barra de menus.
    - *Se não aparecer, recarregue a página.*
3.  Clique em **CrawDebate > Inicializar Sistema**.
4.  O script irá executar as seguintes ações:
    - Criar todas as abas necessárias (Users, Debates, Comments, etc.).
    - Formatar os cabeçalhos.
    - Inserir dados sintéticos para teste.
    - Validar a integridade da estrutura.
5.  Uma mensagem de confirmação aparecerá quando o processo for concluído.

### Passo 6: Instalar os Triggers

1.  Ainda na planilha, clique em **CrawDebate > Instalar Triggers**.
2.  O Google solicitará **autorização** para que o script possa ser executado em seu nome. Siga as instruções para permitir.
    - *Você pode receber um aviso de "App não verificado". Clique em "Avançado" e depois em "Acessar (nome do seu projeto)".*
3.  O script instalará todos os gatilhos de tempo (diários, semanais) e de eventos (onEdit, onOpen).
4.  Uma mensagem de confirmação indicará que os triggers foram instalados.

**Pronto! Seu sistema CrawDebate está configurado e operacional.**

## 5. Como Usar

### Menu de Administração

O menu **CrawDebate** na planilha oferece acesso rápido às principais funções administrativas:

- **Inicializar Sistema:** Executa o setup inicial (usado apenas uma vez).
- **Validar Integridade:** Verifica se a estrutura das abas está correta.
- **Instalar/Remover/Listar Triggers:** Gerencia os gatilhos de automação.
- **Limpar Cache:** Limpa o cache de dados e do Gemini.
- **Gerar Relatório:** Exibe um relatório simples com a contagem de registros em cada aba.

### Funções Principais (Exemplos de Uso no Código)

Você pode chamar as funções dos componentes diretamente em seu código `.gs`.

**Autenticação:**
```javascript
function testLogin() {
  // Tenta fazer login com um usuário sintético
  var result = Auth.login('admin', 'admin123');
  
  if (result.success) {
    Logger.log('Login bem-sucedido! Token: ' + result.session.token);
    
    // Valida o token
    var validation = Auth.validateToken(result.session.token);
    Logger.log('Validação de token: ' + JSON.stringify(validation));
  } else {
    Logger.log('Falha no login: ' + result.error);
  }
}
```

**Integração com Gemini:**
```javascript
function testGemini() {
  var prompt = 'Qual é a importância da modularidade em desenvolvimento de software?';
  
  // Gera conteúdo usando a API do Gemini
  var result = Gemini.generateContent(prompt);
  
  if (result.success) {
    Logger.log('Resposta do Gemini: ' + result.text);
  } else {
    Logger.log('Erro no Gemini: ' + result.error);
  }
}
```

**Operações de Banco de Dados:**
```javascript
function testDatabase() {
  // Busca todos os usuários
  var users = Sheets.findAll('Users');
  Logger.log('Total de usuários: ' + users.length);
  
  // Busca um debate específico
  var debate = Sheets.findById('Debates', 'D001');
  Logger.log('Debate encontrado: ' + debate.title);
  
  // Insere um novo log
  Sheets.insert('Logs', [['LOG_TEST', new Date(), 'debug', 'test', 'Teste de inserção', 'system', '{}']]);
}
```

## 6. Estrutura de Arquivos

O projeto está organizado em diretórios lógicos, representados pelos prefixos dos arquivos `.gs`. A estrutura completa pode ser vista no arquivo `ARCHITECTURE.md`.

- **`Auth*.gs`**: Autenticação e autorização.
- **`API*.gs`**: Camada de API (simulada).
- **`Business*.gs`**: Lógica de negócio (Debates, Comentários, Votos).
- **`Core*.gs`**: Funções centrais do sistema.
- **`Database*.gs`**: Camada de acesso ao banco de dados (planilha).
- **`Gemini*.gs`**: Integração com a API do Gemini.
- **`Trigger*.gs`**: Gerenciamento e execução de triggers.
- **`UI*.gs`**: Componentes de interface (menus, diálogos).
- **`Utils*.gs`**: Funções utilitárias.
- **`Test*.gs`**: Componentes de teste e monitoramento.

## 7. Otimização de Carga

Para suportar até 80 usuários, o sistema implementa várias estratégias de otimização, detalhadas no componente `PerformanceOptimizer.gs`:

- **Cache Agressivo:** `CacheService` é usado para armazenar leituras frequentes.
- **Rate Limiting:** Limita o número de ações por usuário em um determinado período.
- **Lock Service:** Garante que operações críticas (como escrita em lote) não entrem em conflito.
- **Lazy Loading:** Paginação de dados para evitar carregar grandes volumes de uma só vez.
- **Processamento Assíncrono:** Triggers são usados para executar tarefas pesadas em segundo plano.

---
*
