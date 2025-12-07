
# Blueprint: Aplicativo Educacional Interativo

## Visão Geral

Este documento descreve o plano e o progresso do desenvolvimento de um aplicativo educacional interativo usando Flutter e Firebase. O objetivo é criar uma experiência de aprendizado envolvente, didática e acessível.

## Recursos Implementados

### v0.1: Configuração Inicial e Autenticação

*   **Estilo e Design:**
    *   Tema Material 3.
    *   Paleta de cores baseada em um tom de roxo (`Colors.deepPurple`).
    *   Tipografia configurada com `google_fonts` (Oswald, Roboto, Open Sans).
    *   Componentes estilizados (AppBar, ElevatedButton) para consistência visual.
    *   Suporte para modo claro (Light) e escuro (Dark) com um botão para alternar.
*   **Funcionalidades:**
    *   Configuração do Firebase (Core, Auth).
    *   Estrutura de autenticação com telas de Login e Cadastro.
    *   Navegação inicial entre a tela de autenticação e a tela principal.
    *   Gerenciamento de estado básico para o tema com `provider`.

## Plano Atual: Telas de Login e Cadastro

O próximo passo é criar as telas de `Login` e `Cadastro` e integrá-las com o Firebase Authentication.

**Passos:**

1.  **Adicionar Dependências:** Adicionar `firebase_core` e `firebase_auth` ao `pubspec.yaml`. (Concluído)
2.  **Configurar Firebase:** Executar `flutterfire configure` para gerar `firebase_options.dart`. (Concluído)
3.  **Atualizar `main.dart`:**
    *   Inicializar o Firebase.
    *   Criar a estrutura principal do aplicativo (`MyApp`).
    *   Implementar um `AuthWrapper` que decide qual tela mostrar (Login ou Home) com base no estado de autenticação do Firebase.
4.  **Criar a Tela de Login (`login_screen.dart`):**
    *   Desenvolver a interface com campos para email e senha.
    *   Adicionar um botão de "Entrar" e um link para a tela de cadastro.
5.  **Criar a Tela de Cadastro (`signup_screen.dart`):**
    *   Desenvolver a interface com campos para email e senha.
    *   Adicionar um botão de "Cadastrar" e um link para a tela de login.
6.  **Criar Serviço de Autenticação (`auth_service.dart`):**
    *   Abstrair a lógica de comunicação com o Firebase Auth (login, cadastro, logout).
7.  **Conectar a Lógica à UI:**
    *   Integrar o `AuthService` com os botões das telas de Login e Cadastro.
    *   Mostrar feedback ao usuário (mensagens de erro, indicadores de carregamento).

