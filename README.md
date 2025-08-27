# 🎭 Projeto de Testes com Playwright

Este projeto utiliza o Playwright para automação de testes end-to-end, proporcionando testes rápidos e confiáveis para aplicações web.

## 📋 Pré-requisitos

- Node.js 16 ou superior
- npm ou yarn
- Git

## 🚀 Instalação

1. Clone o repositório:
```bash
git clone <url-do-repositorio>
cd <nome-do-projeto>
```

2. Instale as dependências:
```bash
npm install
```

3. Instale os browsers do Playwright:
```bash
npx playwright install
```

## 📁 Estrutura do Projeto

```
├── tests/              # Diretório principal dos testes
│   ├── specs/         # Testes por funcionalidade
│   ├── pages/         # Page Objects Model
│   └── utils/         # Utilitários e helpers
├── fixtures/          # Dados de teste
├── reports/           # Relatórios de execução
├── playwright.config.js  # Configuração do Playwright
└── package.json       # Dependências e scripts
```

## 🎯 Comandos de Execução

### Executar todos os testes
```bash
npx playwright test
```

### Executar testes em modo headed (com interface gráfica)
```bash
npx playwright test --headed
```

### Executar testes em um browser específico
```bash
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit
```

### Executar testes em modo de depuração
```bash
npx playwright test --debug
```

### Executar testes com grep (filtro por nome)
```bash
npx playwright test -g "nome-do-teste"
```

### Executar testes em modo de linha de comando interativo
```bash
npx playwright test --ui
```

### Executar testes em dispositivos móveis (emulados)
```bash
npx playwright test --project="Mobile Chrome"
npx playwright test --project="Mobile Safari"
```

### Executar testes em paralelo
```bash
npx playwright test --workers=4
```

### Executar testes com retries
```bash
npx playwright test --retries=3
```

### Executar testes com timeout personalizado
```bash
npx playwright test --timeout=60000
```

### Gerar relatório HTML após execução
```bash
npx playwright test --reporter=html
```

### Abrir relatório HTML após execução
```bash
npx playwright show-report
```

## 📊 Comandos de Geração de Código

### Gerar testes a partir de gravações
```bash
npx playwright codegen https://exemplo.com
```

### Gerar testes com autenticação
```bash
npx playwright codegen --save-storage=auth.json https://exemplo.com
```

## 🔧 Comandos de Configuração

### Instalar/atualizar browsers
```bash
npx playwright install
npx playwright install chromium
```

### Verificar instalação
```bash
npx playwright --version
```

## 🧪 Exemplos de Testes

### Executar testes específicos
```bash
# Executar um arquivo específico
npx playwright tests/login.spec.js

# Executar vários arquivos
npx playwright tests/login.spec.js tests/dashboard.spec.js

# Executar testes de um diretório
npx playwright tests/auth/
```

### Executar com variáveis de ambiente
```bash
ENV=staging npx playwright test
BASE_URL=https://staging.exemplo.com npx playwright test
```

## 📈 Comandos de Relatório e Análise

### Gerar relatório Lighthouse
```bash
npx playwright test --reporter=line
```

### Teste de acessibilidade
```bash
npx playwright test --grep "accessibility"
```

### Teste de performance
```bash
npx playwright test --grep "performance"
```

## 🐛 Depuração

### Executar com devtools abertos
```bash
npx playwright test --debug
```

### Executar em modo lento (ver ações)
```bash
npx playwright test --slowmo=1000
```

### Gerar trace para análise
```bash
npx playwright test --trace on
```

## 🔄 Scripts do package.json

Os seguintes scripts estão disponíveis no `package.json`:

```json
{
  "scripts": {
    "test": "playwright test",
    "test:headed": "playwright test --headed",
    "test:chrome": "playwright test --project=chromium",
    "test:firefox": "playwright test --project=firefox",
    "test:safari": "playwright test --project=webkit",
    "test:mobile": "playwright test --project=\"Mobile Chrome\"",
    "test:debug": "playwright test --debug",
    "test:ui": "playwright test --ui",
    "test:report": "playwright test --reporter=html",
    "show:report": "playwright show-report",
    "codegen": "playwright codegen",
    "install:browsers": "playwright install"
  }
}
```

## ⚙️ Configurações Adicionais

Para configurar opções adicionais, edite o arquivo `playwright.config.js`. As principais configurações incluem:

- Timeouts globais e por teste
- Workers (paralelismo)
- Proxies e configurações de rede
- Viewport sizes e dispositivos
- Context options
- Reporters

## 📚 Documentação

Para mais informações, consulte:
- [Documentação oficial do Playwright](https://playwright.dev/docs/intro)
- [API Reference](https://playwright.dev/docs/api/class-playwright)
- [Best Practices](https://playwright.dev/docs/best-practices)

## 🤝 Contribuição

1. Faça o fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.