# 📱 Manual do Comodato - Gás & Água

## 🎯 O que é este app?

Um sistema offline completo para controlar empréstimo de botijões de gás e garrafões de água, com assinatura digital em tela touch!

## ✨ Principais Funcionalidades

### 📋 Menu Lateral (Sidebar)

**🔤 Botões de Idioma (PT/EN/IT)**
- Clique para mudar o idioma do app
- Suporta Português, Inglês e Italiano

**💾 Botão de Banco de Dados (ícone)**
- Adiciona 10 clientes de exemplo para testar
- Útil para ver como o sistema funciona

**⬇️ Botão de Download**
- Faz backup de todos os dados em JSON
- Salva clientes e histórico completo

**🔍 Buscar Cliente**
- Digite o nome para filtrar
- Busca em tempo real

**➕ Adicionar Cliente (botão +)**
- Cria novo cliente rapidamente
- Abre formulário completo

**🏷️ Filtros (Todos/Gás/Água)**
- **Todos**: Mostra todos os clientes
- **Gás**: Apenas clientes com botijões
- **Água**: Apenas clientes com garrafões

**📁 Cartão do Cliente**
- Clique no botão de pasta para abrir os dados completos
- Mostra saldo total de itens emprestados

### 📂 Área Principal (Detalhes do Cliente)

Quando você clica em um cliente, abre a "pasta" dele com:

**📊 Resumo do Saldo**
- Total de itens emprestados
- Separado por Gás e Água
- Detalhes por capacidade (13kg, 20L, etc.)

**💬 Botão WhatsApp**
- Envia mensagem automática com o saldo
- Formato: "Olá [Nome]! Seu saldo atual: X itens"
- Abre WhatsApp Web ou app automaticamente

**🖨️ Botão Imprimir**
- Gera comprovante com histórico

**⬇️ Botão Exportar**
- Exporta dados só deste cliente

**➕ Botão ENTREGA (Verde)**
- Registra quando você empresta um item
- Abre tela de assinatura

**➖ Botão DEVOLUÇÃO (Vermelho)**
- Registra quando cliente devolve
- Também com assinatura

**✏️ Botão Editar**
- Altera dados do cliente
- Pode mudar foto, telefone, endereço

### ✍️ Tela de Assinatura (Touch Screen)

Quando você registra entrega ou devolução:

1. **Observação**: Escreva detalhes (opcional)
2. **Quantidade**: Quantos itens (padrão: 1)
3. **Capacidade**: Escolha o tipo (13kg, 20L, etc.)
4. **Assinatura**: 
   - ✨ **IMPORTANTE**: Assine com o dedo na tela!
   - Funciona perfeitamente em celular touch
   - Use mouse no computador
   - Botão "Limpar" para recomeçar

## 🔄 Atualização Automática

✅ **Tudo atualiza automaticamente!**
- Quando registra entrega: saldo aumenta
- Quando registra devolução: saldo diminui
- Histórico aparece na hora
- Não precisa recarregar a página

## 💾 Armazenamento

- **100% Offline**: Funciona sem internet
- **IndexedDB**: Dados salvos no navegador
- **Backup Manual**: Use o botão de download
- **Dados Locais**: Fica no seu dispositivo

## 📱 Uso no Celular

### Para melhor experiência:

1. **Abra no navegador** (Chrome, Safari, etc.)
2. **Menu do navegador** → "Adicionar à tela inicial"
3. **Ícone criado**: Abre como app nativo
4. **Touch funciona perfeitamente** para assinatura

### Dicas Touch Screen:

- Assine devagar para melhor qualidade
- Use o dedo inteiro, não só a ponta
- Se errar, clique em "Limpar"
- A assinatura fica salva no histórico

## 📊 Histórico

Cada operação registra:
- ➕/➖ Quantidade
- 📅 Data e hora exata
- 📝 Observação (se escreveu)
- ✍️ Assinatura digital
- 🏷️ Tipo e capacidade

**Clique na assinatura** para ver em tamanho maior!

## 🔐 Segurança

- Dados locais no seu dispositivo
- Sem envio para servidor
- Você controla os backups
- Assinatura comprovada em cada operação

## 💡 Dicas de Uso

1. **Faça backup regularmente** usando o botão de download
2. **Cadastre o telefone** dos clientes para usar WhatsApp
3. **Use fotos** para identificar clientes mais rápido
4. **Filtros** ajudam em rotas específicas (só gás, só água)
5. **Sempre peça assinatura** nas operações

## 📞 Integração WhatsApp

O botão WhatsApp:
- Pega o telefone do cliente cadastrado
- Monta mensagem com nome e saldo
- Abre WhatsApp automaticamente
- Você pode editar a mensagem antes de enviar

## 🎨 Interface

- **Tema escuro** moderno
- **Cores**: Ciano para gás, azul para água
- **Ícones claros** em cada botão
- **Tooltips** ao passar o mouse (explicações)
- **Responsivo**: funciona em qualquer tamanho

---

**Pronto para usar!** 🚀 
Comece cadastrando seus clientes e registrando as operações com assinatura digital.
