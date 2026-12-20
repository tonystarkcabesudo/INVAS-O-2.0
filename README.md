# Invasão na Cidade

Jogo de combate 2D de rolagem lateral. Um lutador com 100 de vida enfrenta aliens que vêm dos dois lados da cidade, ganha luvas de ferro, encara um chefe sob chuva forte e assiste à chegada de uma nave alienígena.

Jogo em HTML5 Canvas puro: sem dependências, sem build. É um app instalável (PWA) e funciona offline.

## Controles

| Ação | Teclado | Celular |
|---|---|---|
| Andar | Setas ou A/D | Botões ◀ ▶ |
| Socar | Espaço ou J | Botão Soco |
| Rajada (com a luva) | K ou E | Botão Rajada |
| Pular (liberado na onda 15) | Seta para cima ou W | Botão Pulo |
| Impulso/dash no ar | Rajada durante o pulo (com direção = dash) | igual |

## Rodar localmente

Abra `index.html` no navegador. Para testar o modo app/offline, use um servidor local (o service worker não roda em `file://`):

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

## Publicar no GitHub Pages

1. Crie um repositório vazio no GitHub (por exemplo `invasao-na-cidade`).
2. No terminal, dentro desta pasta:

```bash
git init -b main
git add .
git commit -m "Primeira versão do jogo"
git remote add origin https://github.com/SEU-USUARIO/invasao-na-cidade.git
git push -u origin main
```

3. No GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. O workflow `.github/workflows/pages.yml` publica o jogo a cada push na `main`. O endereço será `https://SEU-USUARIO.github.io/invasao-na-cidade/`.

## Instalar como app

- **Android (Chrome):** abra o endereço do jogo, menu ⋮ → *Instalar app* / *Adicionar à tela inicial*.
- **iPhone (Safari):** botão compartilhar → *Adicionar à Tela de Início*.
- **Computador (Chrome/Edge):** ícone de instalar na barra de endereço.

O jogo abre em tela cheia, em modo paisagem.

## Atualizar uma nova versão

Edite `index.html`, troque o número em `const CACHE = 'invasao-v1'` no arquivo `sw.js` (por exemplo `invasao-v2`) para que os celulares baixem a versão nova, e faça `git push`.

## Gerar APK / app nativo (opcional)

Para publicar nas lojas, empacote a pasta com o [Capacitor](https://capacitorjs.com/):

```bash
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init "Invasão na Cidade" com.exemplo.invasao --web-dir=.
npx cap add android
npx cap sync
npx cap open android   # abre o Android Studio para gerar o APK
```

## Estrutura

```
index.html              jogo completo (HTML + CSS + JS)
manifest.webmanifest    configuração do app instalável
sw.js                   cache para funcionar offline
icons/                  ícones do app (192, 512 e maskable)
.github/workflows/      publicação automática no GitHub Pages
```
