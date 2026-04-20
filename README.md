# Social Stream Ninja - Custom Theme

Projeto para criar um tema personalizado para o chatbox do Social Stream Ninja.

## Estrutura

```
ssn/
├── index.html      # Tema base (HTML)
├── css/
│   └── custom.css # Estilos customizáveis
└── assets/        # Imagens e recursos
```

## Variáveis CSS Customizáveis

Edite o arquivo `css/custom.css` para personalizar o tema:

| Variável | Descrição |
|---------|-----------|
| `--comment-font-size` | Tamanho do texto da mensagem |
| `--author-font-size` | Tamanho do nome do autor |
| `--font-family` | Fonte do texto |
| `--comment-color` | Cor do texto da mensagem |
| `--author-color` | Cor do nome do autor |
| `--comment-bg-color` | Cor de fundo da mensagem |
| `--author-bg-color` | Cor de fundo do nome |
| `--comment-border-radius` | Borda arredondada da mensagem |
| `--highlight-base` | Cor de destaque base |

## Como Usar

### Opção 1: Via OBS Browser Source

Adicione como Browser Source no OBS com a URL:

```
file:///caminho/para/ssn/index.html?session=SUA_SESSAO
```

### Opção 2: Via URL Online

Faça upload dos arquivos para um servidor e use:

```
https://seudominio.com/index.html?session=SUA_SESSAO
```

### Opção 3: Via Social Stream Ninja Direct

Use o URL parameter `css` para aplicar o CSS:

```
https://socialstream.ninja/dock.html?session=SUA_SESSAO&css=https://seudominio.com/css/custom.css
```

## Parámetros URL Suportados

- `session` - ID da sessão do Social Stream Ninja (obrigatório)
- `scale` - Escala do chat (ex: 0.35)
- `showtime` - Tempo auto-hide em ms (ex: 20000)
- `showsource` - Mostra a plataforma de origem
- `fadein` - Animação fade in
- `swipeleft` - Animação swipe esquerda
- `compact` - Modo compacto
- `noavatar` - Sem avatar
- `notime` - Sem timestamp
- `transparent` - Fundo transparente
- `hidemenu` - Esconde menu
- `hideshadow` - Esconde sombra
- `emoji` - Usa emoji estilizado
- `color` - Cores por plataforma

## Referência

- Site oficial: https://socialstream.ninja
- Documentação: https://socialstream.ninja/docs/
- Temas: https://socialstream.ninja/themes/