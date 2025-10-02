# 🎯 Sistema de Avaliação de Tickets - Bling

[![Version](https://img.shields.io/badge/version-1.0.1-green.svg)](https://github.com/isaacmarquetti/treinamento-tickets)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Firebase](https://img.shields.io/badge/Firebase-Firestore-orange.svg)](https://firebase.google.com/)

## 📋 Sobre o Projeto

Sistema completo de avaliação e treinamento para atendimento de tickets, desenvolvido especificamente para a equipe da Bling. A aplicação permite que administradores criem situações de atendimento com imagens e feedback personalizado, enquanto colaboradores realizam avaliações interativas que testam suas habilidades de resolução de problemas.

## ✨ Funcionalidades

### 🔐 Sistema de Autenticação
- **Login seguro** com validação via Firebase Firestore
- **Controle de permissões** (Admin/Colaborador)
- **Sessão persistente** com "Lembrar-me"
- **Logout universal** com confirmação

### 👨‍💼 Painel Administrativo
- **Gerenciamento de usuários** (criar, editar, excluir)
- **Criação de situações** com imagens e feedback
- **Edição de perguntas** existentes
- **Visualização de resultados** das avaliações
- **Controle de pontuação** e feedback personalizado

### 📝 Sistema de Avaliação
- **Interface interativa** com imagens de tickets
- **4 alternativas** por pergunta
- **Feedback imediato** após finalização
- **Sistema de pontuação** com cores indicativas
- **Indicadores visuais** de acerto/erro por pergunta

### 📊 Relatórios e Análise
- **Avaliações recebidas** com detalhes completos
- **Indicadores de performance** (verde/vermelho)
- **Histórico de tentativas** por usuário
- **Estatísticas de pontuação** em tempo real

## 🚀 Tecnologias Utilizadas

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Tailwind CSS
- **Backend**: Firebase Firestore
- **Autenticação**: Sistema customizado com Firestore
- **Ícones**: Emojis nativos + SVG
- **Fontes**: Google Fonts (Inter)

## 🛠️ Instalação e Configuração

### Pré-requisitos
- Navegador web moderno
- Conta no Firebase
- Projeto Firestore configurado

### 1. Clone o repositório
```bash
git clone https://github.com/isaacmarquetti/treinamento-tickets.git
cd treinamento-tickets
```

### 2. Configure o Firebase
1. Acesse o [Firebase Console](https://console.firebase.google.com/)
2. Crie um novo projeto ou use um existente
3. Ative o Firestore Database
4. Configure as regras de segurança:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Coleção de usuários
    match /users/{userId} {
      allow read, create: if true;
      allow update, delete: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == "admin";
    }
    
    // Coleção de perguntas/situações
    match /tickets/{ticketId} {
      allow read: if true;
      allow write: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == "admin";
    }
    
    // Coleção de resultados
    match /results/{resultId} {
      allow create: if true;
      allow read: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == "admin";
      allow delete: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == "admin";
    }
  }
}
```

### 3. Configure as credenciais
1. No Firebase Console, vá em "Configurações do projeto"
2. Copie as credenciais do Firestore
3. Substitua no arquivo `index_with_results.html`:

```javascript
// Substitua estas linhas com suas credenciais
const firebaseConfig = {
  apiKey: "sua-api-key",
  authDomain: "seu-projeto.firebaseapp.com",
  projectId: "seu-projeto-id",
  storageBucket: "seu-projeto.appspot.com",
  messagingSenderId: "123456789",
  appId: "seu-app-id"
};
```

### 4. Execute a aplicação
```bash
# Abra o arquivo index_with_results.html em um navegador
# Ou use um servidor local:
python -m http.server 8000
# Acesse: http://localhost:8000
```

## 📱 Como Usar

### Para Administradores
1. **Login**: Use suas credenciais de admin
2. **Criar usuários**: Acesse "Gerenciar Usuários"
3. **Criar situações**: Acesse "Cadastrar Situações"
4. **Visualizar resultados**: Acesse "Avaliações Recebidas"

### Para Colaboradores
1. **Login**: Use suas credenciais fornecidas pelo admin
2. **Iniciar avaliação**: Clique em "Iniciar Avaliação"
3. **Responder perguntas**: Analise a situação e escolha a melhor resposta
4. **Ver feedback**: Após finalizar, visualize sua pontuação e feedback

## 🎨 Interface e Design

### Cores e Temas
- **Verde principal**: `#16a34a` (Bling brand)
- **Azul secundário**: `#2563eb` (botões de ação)
- **Cinza neutro**: `#6b7280` (textos secundários)
- **Feedback visual**: Verde (acerto), Vermelho (erro), Laranja (médio)

### Responsividade
- **Desktop**: Layout completo com sidebar
- **Tablet**: Adaptação automática
- **Mobile**: Interface otimizada para touch

## 🔒 Segurança

- **Validação de permissões** em todas as operações
- **Sanitização de dados** de entrada
- **Sessões seguras** com expiração automática
- **Regras Firebase** restritivas por role

## 📈 Performance

- **Carregamento otimizado** com lazy loading
- **Cache inteligente** de sessões
- **Imagens responsivas** com fallback
- **JavaScript modular** e eficiente

## 🐛 Solução de Problemas

### Problemas Comuns

**1. Erro de permissão no Firebase**
- Verifique se as regras estão configuradas corretamente
- Confirme se o usuário tem role de "admin"

**2. Imagens não carregam**
- Verifique se as URLs das imagens estão corretas
- Confirme se as imagens estão acessíveis publicamente

**3. Sessão não persiste**
- Verifique se o localStorage está habilitado
- Limpe o cache do navegador

## 🤝 Contribuição

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Changelog

### v1.0.1 (2024-12-19)
- 🔧 **Correções de Bugs**
  - Corrigido problema de ordenação de perguntas (nova pergunta virava primeira)
  - Corrigido botão "Salvar Edição" que travava após primeira edição
  - Corrigido espaço branco quando pergunta não tem imagem
  - Corrigido botão "Ampliar Imagem" aparecendo sem imagem no feedback
- ✨ **Novas Funcionalidades**
  - Sistema de reordenação de perguntas no painel administrativo
  - Interface dinâmica para reordenação (adapta ao número de perguntas)
  - Modal de dicas de formatação Markdown com exemplos visuais
  - Botão "Salvar Edição" e "Cancelar Edição" na interface de edição
- 🎨 **Melhorias de Interface**
  - Cores verdes para barras de navegação (tons da empresa)
  - Duplicação de barras de navegação no final das páginas
  - Tooltip no botão "Finalizar Avaliação" quando desabilitado
  - Layout otimizado sem espaços desnecessários
- 🔧 **Melhorias Técnicas**
  - Ordenação por campo 'order' em vez de 'createdAt'
  - Validação robusta na reordenação de perguntas
  - Sincronização automática entre painel e cadastro
  - Logs de debug para facilitar manutenção

### v1.0.0 (2024-12-19)
- ✨ Lançamento inicial
- 🔐 Sistema de autenticação completo
- 👨‍💼 Painel administrativo funcional
- 📝 Sistema de avaliação interativo
- 📊 Relatórios e análise de resultados
- 🎨 Interface moderna e responsiva
- 🔒 Sistema de permissões robusto

## 👨‍💻 Desenvolvedor

**Isaac Marquetti**
- GitHub: [@isaacmarquetti](https://github.com/isaacmarquetti)
- Email: isaac.marquetti@gmail.com
- LinkedIn: [Isaac Marquetti](https://linkedin.com/in/isaacmarquetti)

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 🙏 Agradecimentos

- Equipe Bling pelo feedback e sugestões
- Comunidade Firebase pela documentação
- Tailwind CSS pela framework de styling
- Todos os colaboradores que testaram o sistema

---

**Desenvolvido com ❤️ para a equipe Bling**

*Sistema de avaliação de tickets - Versão 1.0.1*

