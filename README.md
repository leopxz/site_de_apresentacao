# Leonardo Paixão · Portfólio

**Automação inteligente, dados e inteligência artificial.**

Site pessoal onde reúno minha trajetória, projetos, certificações e contatos. O visual segue uma estética de terminal com neon: fundo escuro em grade, verde fluorescente, títulos com efeito glitch e tipografia monoespaçada.

[![Site no ar](https://img.shields.io/badge/site-no%20ar-7bfb4e?style=for-the-badge&logo=vercel&logoColor=black&labelColor=0a0a0a)](https://leonardopaixao.vercel.app)
![HTML5](https://img.shields.io/badge/HTML5-0a0a0a?style=for-the-badge&logo=html5&logoColor=E34F26)
![CSS3](https://img.shields.io/badge/CSS3-0a0a0a?style=for-the-badge&logo=css&logoColor=1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-0a0a0a?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Bootstrap](https://img.shields.io/badge/Bootstrap%205-0a0a0a?style=for-the-badge&logo=bootstrap&logoColor=7952B3)

<!-- Dica: salve um print da página inicial em assets/img/preview.png e descomente a linha abaixo -->
<!-- ![Prévia do site](assets/img/preview.png) -->

---

## Sobre o site

| Seção | Conteúdo |
|---|---|
| **Início** | Vídeo de fundo, título com efeito glitch, subtítulo digitado em tempo real e caixa de status |
| **Sobre** | Quem sou, atuação profissional e stack atual, apresentados numa janela de terminal |
| **Ferramentas** | Linguagens e ferramentas organizadas em Automação & RPA, Backend & Infra e IA & Dados |
| **Trajetória** | Linha do tempo do suporte técnico até a próxima certificação |
| **Projetos** | 9 projetos com descrição, categoria e link para o repositório |
| **Certificados** | Galeria com link para cada certificado no Google Drive |
| **Dúvidas** | 11 perguntas frequentes para quem está começando em TI e automação |
| **Contatos** | GitHub, LinkedIn e e-mail |

## Projetos em destaque

| Projeto | Área | Stack |
|---|---|---|
| [Torre de Controle](https://github.com/leopxz/torre-de-controle) | Automação & Backend | Python, FastAPI, PostgreSQL, Jinja2, HTMX |
| [Banco Jangada](https://github.com/leopxz/banco-jangada) | Agente de IA | MCP, open finance (sandbox), Lovable |
| [Detecção de Fraude](https://github.com/leopxz/Detec-o_fraude) | Machine Learning | Python, Google Colab |

Os demais projetos estão na seção **Projetos** do site e no meu [GitHub](https://github.com/leopxz).

## Tecnologias do site

- **HTML5, CSS3 e JavaScript** puros, sem etapa de build
- **Bootstrap 5** para grid e layout responsivo
- **Bootstrap Icons** para os ícones
- **AOS** para as animações ao rolar a página
- **Google Fonts**: Poppins (títulos) e IBM Plex Mono (textos)
- **Vercel** para hospedagem, com deploy automático a cada push na `main`

### Detalhes de implementação

- Tema todo definido por variáveis CSS em `assets/css/main.css`, o que facilita trocar a paleta.
- Efeito glitch, faixa rolante, grade animada e brilhos feitos só com CSS.
- Efeito de digitação e menu mobile em JavaScript puro, em `assets/js/main.js`.
- Respeita a configuração de **movimento reduzido** do sistema (`prefers-reduced-motion`): animações e digitação são desligadas para quem prefere.
- Textos alternativos descritivos em todas as imagens e `lang="pt-BR"` na página.

## Estrutura

```
site_de_apresentacao/
├── index.html            # página única com todas as seções
├── package.json          # só define a versão do Node.js usada pela Vercel
└── assets/
    ├── css/main.css      # tema, cores e estilos de todas as seções
    ├── js/main.js        # menu, scroll, FAQ, animações e digitação
    ├── img/              # logo, foto, vídeo do topo e certificados
    ├── vendor/           # Bootstrap, Bootstrap Icons e AOS
    ├── scss/
    └── audio/
```

## Rodando localmente

Por ser um site estático, basta abrir o `index.html` no navegador. Para testar com um servidor local, rode no terminal do seu computador, dentro da pasta do projeto:

```bash
git clone https://github.com/leopxz/site_de_apresentacao.git
cd site_de_apresentacao
python -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Deploy

O site está na **Vercel**, ligado a este repositório. Cada push na branch `main` gera um novo deploy de produção.

- **Framework Preset:** Other
- **Build Command / Output Directory:** vazios
- **Node.js Version:** 26.x (definida também no `package.json`)

## Contato

- **LinkedIn:** [Leonardo Paixão](https://www.linkedin.com/in/leonardo-paix%C3%A3o-4b9582133/)
- **GitHub:** [@leopxz](https://github.com/leopxz)
- **E-mail:** pxleonarddo@gmail.com

---

<sub>Layout baseado no template OnePage da [BootstrapMade](https://bootstrapmade.com/license/), redesenhado e personalizado por Leonardo Paixão.</sub>
