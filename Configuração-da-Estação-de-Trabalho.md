# 🛠️ 1.2 - Configuração da Estação de Trabalho (Formatação e Usuários Padrão)

Este é o guia para deixar sua máquina de trabalho (PC físico) pronta para o uso diário, seguindo os padrões de segurança e acesso da Tips Tech.

## 1. 🖥️ Formatação do Computador (Windows)

Use o pendrive bootável padrão da empresa para este processo.

1.  **Boot:** Reinicie o computador e pressione a tecla para acessar o menu de Boot (geralmente **F12**, **F10** ou **DEL/ESC**).
2.  **Selecionar Mídia:** Escolha o seu **Pendrive de Instalação** na lista.
3.  **Início:** Siga o assistente de instalação do Windows: Idioma > Instalar Agora > Aceitar Termos.
4.  **Tipo de Instalação:** Selecione **Personalizada: Instalar apenas o Windows (avançado)**.
5.  **Particionamento:**
    * **Apague** todas as partições existentes no disco principal.
    * **Crie** uma nova partição (o Windows criará as partições de sistema automaticamente).
    * Selecione a partição principal recém-criada e clique em **Avançar**.
6.  **Aguarde:** Aguarde a instalação dos arquivos e a primeira reinicialização.
7.  **Configuração Inicial:** Siga as telas de configuração: Região, Layout de Teclado, etc. (Defina conforme o padrão Brasil).

## 2. 👥 Criação de Usuários Padrão (Crítico!)

Após a instalação, você deve criar **dois (2) usuários** com permissões de administrador:

### A. Usuário de Uso Diário (Seu Usuário)

Este será o seu usuário principal, com sua senha pessoal.

1.  **Criação:** Na tela de criação de conta do Windows, use seu **nome de usuário** padrão (ex: `joao.silva`).
2.  **Senha:** Use uma **senha forte** de sua escolha.

### B. Usuário Padrão da Tips Tech (tips)

Este usuário é crucial para o acesso da equipe de suporte e manutenção, e deve seguir um padrão rígido.

1.  **Abrir Gerenciamento de Usuários:**
    * Pressione **Windows + R** para abrir a janela "Executar".
    * Digite `lusrmgr.msc` e pressione **Enter**.
2.  **Novo Usuário:**
    * No painel esquerdo, clique em **Usuários**.
    * Clique com o botão direito no espaço em branco e selecione **Novo Usuário...**
3.  **Detalhes do Usuário:**
    * **Nome de usuário:** `tips`
    * **Nome Completo:** `Usuário Tips Tech`
    * **Descrição:** `Acesso de Suporte`
    * **Senha:** `t5r4e3`
    * **Marque:** `A senha nunca expira`
    * **Desmarque:** `O usuário deve alterar a senha no próximo logon`
4.  **Confirmar:** Clique em **Criar** e depois **Fechar**.
5.  **Adicionar ao Grupo de Administradores:**
    * Clique duas vezes no novo usuário **tips**.
    * Vá para a aba **Membro de**.
    * Clique em **Adicionar...**
    * Digite `Administradores` no campo de texto e clique em **Verificar Nomes** (ou **OK**).
    * Clique em **OK** para fechar todas as janelas.

> **VERIFICAÇÃO:** O usuário **tips** agora deve ter a senha **`t5r4e3`** e permissão total (administrador).

---

### **PRÓXIMO PASSO:** [[1.3 - Ativação (Windows/Office)]]