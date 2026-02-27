# Corredor Maluco

Jogo desenvolvido em Unity (WebGL) para a unidade curricular de Sistemas Multimédia.

## Autores

- Alberto Có
- Luzayadio Vila

## Tecnologias

- **Motor de jogo:** Unity
- **Build:** WebGL (WebAssembly)
- **Resolução:** 960x600px (desktop) / responsivo (mobile)
- **Versão:** 0.1

## Estrutura do Projecto

```
corredor.maluco/
├── Build/
│   ├── webBuild.data           # Dados do jogo
│   ├── webBuild.framework.js   # Framework Unity
│   ├── webBuild.loader.js      # Loader WebGL
│   └── webBuild.wasm           # WebAssembly binary
├── TemplateData/
│   ├── favicon.ico             # Ícone do site
│   ├── style.css               # Estilos do template
│   └── *.png                   # Imagens do template
├── index.html                  # Página principal do jogo
├── .gitignore                  # Ficheiros ignorados pelo Git
└── README.md                   # Este ficheiro
```

## Como Jogar

### Requisitos

- Browser moderno com suporte a WebAssembly (Chrome, Firefox, Edge, Safari)

### Executar Localmente

1. Clonar o repositório:
   ```bash
   git clone https://github.com/luzayadio/corredor.maluco.git
   cd corredor.maluco
   ```

2. Iniciar um servidor HTTP local:
   ```bash
   python -m http.server 3000
   ```

3. Abrir no browser:
   ```
   http://localhost:3000
   ```

### Controlos

- O jogo suporta modo fullscreen (botão no canto inferior direito)
- Compatível com dispositivos móveis

## Licença

Projecto académico - Sistemas Multimédia
