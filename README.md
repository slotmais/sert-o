# ❄️ CLIMA SERTÃO — ERP React Native

**Gestão Técnica Inteligente** para empresas de climatização, refrigeração e elétrica.

---

## 🚀 Instalação Rápida

### Pré-requisitos
- Node.js 18+
- Expo CLI: `npm install -g expo-cli`
- Para Android: Android Studio + emulador **ou** app Expo Go no celular
- Para iOS: Xcode + simulador **ou** app Expo Go no iPhone

### Passos

```bash
# 1. Instalar dependências
cd ClimaSertao
npm install

# 2. Iniciar o servidor Expo
npx expo start

# 3. Escolha como executar:
#    [a] Android emulator
#    [i] iOS simulator
#    [w] Web browser
#    Ou escaneie o QR code com Expo Go
```

---

## 📱 Contas de Demonstração

| Perfil | Email | Senha |
|--------|-------|-------|
| 👨‍💼 Administrador | admin@climasertao.com | admin123 |
| 👷 João Silva (AC) | joao@climasertao.com | tec123 |
| 👷 Pedro Santos (Elétrica) | pedro@climasertao.com | tec123 |
| 👷 Lucas Ferreira (Refrig.) | lucas@climasertao.com | tec123 |

---

## 🏗️ Estrutura do Projeto

```
ClimaSertao/
├── App.js                          # Entry point
├── app.json                        # Expo config
├── package.json
├── babel.config.js
└── src/
    ├── theme/
    │   └── index.js                # Cores, fontes, espaçamentos
    ├── data/
    │   └── mockData.js             # Dados de demonstração
    ├── context/
    │   └── AppContext.js           # Estado global (useReducer)
    ├── components/
    │   ├── UI.js                   # Componentes compartilhados
    │   └── OSCard.js               # Card de Ordem de Serviço
    ├── navigation/
    │   └── AppNavigator.js         # React Navigation
    └── screens/
        ├── LoginScreen.js
        ├── admin/
        │   ├── DashboardScreen.js
        │   ├── OSListScreen.js
        │   ├── OSDetalheScreen.js
        │   ├── NovaOSScreen.js
        │   └── SecundariosScreens.js  # Clientes, Tecnicos, Estoque, Financeiro
        └── tecnico/
            ├── TecnicoHomeScreen.js
            └── TecnicoOSDetalheScreen.js
```

---

## ✅ Funcionalidades Implementadas

### 👨‍💼 Painel do Administrador
- [x] **Dashboard** com KPIs, performance de técnicos, resumo financeiro
- [x] **Listagem de OS** com filtros por status e busca
- [x] **Detalhes da OS** — informações completas, log, localização GPS
- [x] **Nova OS** — formulário completo com direcionamento para técnico
- [x] **Clientes** — cadastro completo PF/PJ
- [x] **Equipe Técnica** — stats individuais por técnico
- [x] **Estoque** — produtos, margens, alertas de reposição
- [x] **Financeiro** — receitas, despesas, lucro líquido

### 👷 Painel do Técnico (Mobile First)
- [x] **OS Disponíveis** — lista com botão ASSUMIR SERVIÇO
- [x] **Minhas OS** — somente as OS assumidas pelo técnico
- [x] **Atualização de Status** — Deslocamento → Execução → Aguardando → Pausada
- [x] **Relatório Técnico** — obrigatório para finalizar
- [x] **Materiais** — adicionar itens utilizados
- [x] **Valor Final** — definir valor cobrado
- [x] **GPS automático** — captura ao finalizar (com fallback gracioso)
- [x] **Histórico** — OS finalizadas

### 🔐 Segurança
- [x] Autenticação por e-mail + senha
- [x] Permissões por nível (admin / técnico)
- [x] Impede dois técnicos assumirem a mesma OS
- [x] Log automático de todas as ações
- [x] Técnico só vê suas próprias OS em andamento

### 📍 Geolocalização
- [x] Captura automática de GPS ao finalizar
- [x] Fallback gracioso se GPS indisponível
- [x] Exibição de coordenadas + link Google Maps no admin
- [x] Registro de data/hora da finalização

---

## 🔧 Tecnologias

| Tecnologia | Uso |
|-----------|-----|
| React Native 0.74 | Framework mobile |
| Expo ~51 | Toolchain + APIs nativas |
| React Navigation 6 | Navegação (Stack + Bottom Tabs) |
| expo-location | Geolocalização GPS |
| React Context + useReducer | Estado global |
| react-native-safe-area-context | Safe area iOS/Android |

---

## 🎨 Design

- **Tema**: Dark industrial com azul elétrico + verde néon
- **Mobile First**: Botões grandes, touch-friendly
- **Cores**: Azul `#1e90ff` + Verde `#00e676` + Fundo escuro `#0a0e1a`

---

## 📌 Próximos Passos Sugeridos

- [ ] Integrar com API backend (Node.js / Laravel)
- [ ] Banco de dados real (PostgreSQL / MySQL)
- [ ] Push notifications (Expo Notifications)
- [ ] Upload de fotos (expo-image-picker)
- [ ] Assinatura digital do cliente (react-native-signature-canvas)
- [ ] Relatórios em PDF (expo-print)
- [ ] Mapa com raio de validação (react-native-maps)
- [ ] Autenticação JWT
- [ ] Modo offline com sincronização

---

## 📞 Suporte

Sistema desenvolvido para **Clima Sertão — Gestão Técnica Inteligente**
Especializada em: Ar-condicionado · Refrigeração · Elétrica de alto padrão
