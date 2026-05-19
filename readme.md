# 🍝 La Bella Trattoria — Cardápio Digital

Bem-vindo ao repositório do site **La Bella Trattoria**, um cardápio digital elegante e responsivo que transporta o verdadeiro sabor da Itália para a web. Desenvolvido com HTML5, CSS3 e JavaScript puro, o projeto oferece uma experiência visual sofisticada, navegação suave e um design pensado para destacar cada prato.

![Preview do Site](assets/fundo.png)  
*(Imagem ilustrativa do banner principal)*

## LINK VERCEL: [La Bella Trattoria](https://projetocardapio-phi.vercel.app/)


---

## 🍷 Sobre o Projeto

Este é um cardápio online completo para uma trattoria italiana fictícia. O objetivo foi criar uma interface moderna, acessível e visualmente impactante, mantendo a atmosfera acolhedora e rústica da culinária italiana.

O site inclui seções para **Entradas, Massas, Pizzas, Drinks e Sobremesas**, cada uma com seu próprio plano de fundo temático, cards com descrições detalhadas, preços em destaque e animações suaves. O cabeçalho fixo se adapta à rolagem e o rodapé exibe informações de contato e localização.

---

## ✨ Funcionalidades Principais

- **Design responsivo** — adapta-se perfeitamente a desktops, tablets e smartphones.
- **Navegação suave (scrollspy)** com links âncora para cada seção do menu.
- **Header inteligente** que encolhe ao rolar a página (efeito *shrink*).
- **Animações de entrada** nos cards dos pratos usando Intersection Observer.
- **Efeitos hover** com elevação, zoom nas imagens e mudanças de cor.
- **Paleta de cores personalizada** com variáveis CSS para fácil manutenção.
- **Tipografia refinada** combinando *Playfair Display* (serifada) e *Poppins* (sans-serif).
- **Seções com fundo parallax** (imagens fixas) para maior profundidade visual.
- **Badges especiais** em alguns pratos (ex: “Clássico”, “Chef”, “Premium”).
- **Código limpo e separado** — HTML, CSS e JS em arquivos distintos.

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Uso |
|------------|-----|
| HTML5 | Estrutura semântica do conteúdo |
| CSS3 | Estilização, variáveis, grid, animações, responsividade |
| JavaScript (Vanilla) | Interações do header, animações de scroll, observer |
| Google Fonts | Tipografia *Playfair Display* e *Poppins* |

---

## 📁 Estrutura de Pastas
la-bella-trattoria/
├── index.html # Página principal do cardápio
├── style.css # Arquivo de estilos externo
├── assets/ # Imagens utilizadas no site
│ ├── logo.png
│ ├── fundo.png
│ ├── entrada.jpg (fundo da seção)
│ ├── massas.jpg
│ ├── pizzas.jpg
│ ├── bebidas.jpg
│ ├── sobremesas.jpg
│ ├── entrada1.jpg … entrada6.jpg
│ ├── prato1.jpg, carbonara.jpg … (massas)
│ ├── pizza1.jpg … pizza6.jpg
│ ├── bebida1.jpg … bebida6.jpg
│ ├── doce1.jpg … doce6.jpg
│ ├── localizacao.png
│ └── insta.png
└── README.md # Este arquivo

text

> ⚠️ Certifique-se de que a pasta `assets` contenha todas as imagens listadas. Caso contrário, substitua os caminhos nos arquivos HTML/CSS pelas suas próprias imagens.

---

## 🚀 Como Utilizar

1. **Clone o repositório** ou faça o download dos arquivos.
   ```bash
   git clone https://github.com/seu-usuario/la-bella-trattoria.git
Abra o arquivo index.html diretamente no navegador.

Não são necessários servidores ou dependências externas.

Para editar, utilize qualquer editor de código (VS Code, Sublime, etc.).

As imagens devem estar na pasta assets/. Se quiser alterar os pratos ou fundos, basta substituir os arquivos mantendo os mesmos nomes ou atualizando os caminhos no HTML/CSS.

🎨 Personalização
O design é altamente customizável através das variáveis CSS definidas no :root do arquivo style.css:

css
:root {
    --rosso: #8B1E1E;        /* Vermelho principal */
    --oro: #C8984B;          /* Dourado */
    --crema: #FDF6EC;        /* Fundo creme */
    --testo: #2C1810;        /* Cor do texto */
    ...
}
Altere esses valores para mudar totalmente a identidade visual do site. As seções de fundo também podem ser trocadas ajustando as classes .section-entradas, .section-massas, etc.

📝 Licença
Este projeto é de uso livre para fins pessoais, educacionais ou comerciais. Sinta-se à vontade para modificar, compartilhar e adaptar como desejar.

🤝 Contribuições
Contribuições são bem-vindas! Caso encontre algum problema ou tenha sugestões de melhoria, abra uma issue ou envie um pull request.

📸 Créditos das Imagens
As imagens utilizadas são meramente ilustrativas. Para um projeto real, recomenda-se utilizar fotografias próprias ou de bancos de imagem gratuitos (Unsplash, Pexels, etc.). As imagens atuais estão localizadas na pasta assets/ e devem ser substituídas pelas suas.

## FEITO POR: João Pedro Stadler Roza Santos

## CONTATOS:
 EMAIL:joaopedrostadlerroza.senai@gmail.com
LINKEDIN:https://www.linkedin.com/in/jo%C3%A3o-pedro-stadler-6ab4583b6/

Feito com ❤️ e muita massa fresca.
La Bella Trattoria — Onde tradição e paixão se encontram em cada prato.