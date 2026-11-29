# Portfólio Nathália Nishimuta

Meu portfólio de Product Design e Front-end, feito em **React** com **Vite**.
Mostra meu caminho da marca ao código: apresentação, sobre mim, certificados, cursos em andamento,
habilidades, projetos (com carrossel de slides e slide ampliado), fluxo do usuário e contato.

🔗 **Site:** https://natsuyear.github.io/portfolio-nathalia-nishimuta/

## Projetos

| Projeto | O que é |
| --- | --- |
| **Regina Decorações & Celevia by Regina** | Case principal: marca, UX/UI e site para um negócio de decoração de festas de Santo André |
| **Heloísa Nail Designer** | Estudo de caso de marca, site e agendamento pelo WhatsApp para uma nail designer |
| **CardioVita** | Meu primeiro projeto de UX (curso Google UX Design), com protótipo funcional feito com IA no Lovable |
| **MedLembra** | App para controlar remédios (Especialização UI/UX Design CalArts): mapa de interação, wireframes e protótipo clicável |
| **SR Hub** | Plataforma full-stack de vagas e cursos para mulheres (curso Recode), em desenvolvimento |

## Tecnologias

- **React 19**
- **Vite** (servidor de desenvolvimento e build)
- **CSS** puro
- **GitHub Actions** para publicar no GitHub Pages

## Estrutura de arquivos

| Pasta / arquivo | O que tem |
| --- | --- |
| `index.html` | Página base, onde o React é montado |
| `src/main.jsx` | Inicia o React e carrega os estilos |
| `src/App.jsx` | Componente principal: junta todas as seções e controla o slide ampliado |
| `src/components/` | Partes reutilizáveis: `Header`, `Hero`, `Carrossel`, `Lightbox`, `Fluxo`, `Rodape` |
| `src/pages/` | Seções da página: `Sobre`, `Certificados`, `Formacao`, `Habilidades`, `Projetos`, `Contato` |
| `src/utils/dados.js` | Listas com os dados (certificados, cursos, habilidades, slides, tags e links dos projetos) |
| `src/styles/` | Estilos da página |
| `public/` | Imagens, slides, PDFs e protótipos |
| `vite.config.js` | Configuração do Vite (com o `base` do GitHub Pages) |
| `.github/workflows/deploy.yml` | Publica o site automaticamente a cada atualização na `main` |

Para atualizar textos, certificados ou links, quase sempre basta editar o `src/utils/dados.js`.

## Como rodar localmente

```bash
npm install
npm run dev
```

Depois abra o endereço que aparecer no terminal (normalmente `http://localhost:5173/portfolio-nathalia-nishimuta/`).

Para gerar a versão final: `npm run build` (os arquivos vão para a pasta `dist/`).

## Como publicar

O site é publicado sozinho pelo **GitHub Actions** a cada commit na branch `main`.
Em **Settings → Pages**, a opção **Source** precisa estar em **GitHub Actions**.
Dá para acompanhar cada publicação na aba **Actions**: verde é sucesso, vermelho é erro.
