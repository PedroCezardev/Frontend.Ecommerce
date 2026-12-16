# Frontend.Ecommerce — Loja virtual

Vitrine de um e-commerce full stack que desenvolvi em **2024**, de junho a agosto, a partir de um tutorial no YouTube. Usei este projeto para praticar componentes React, rotas, estado compartilhado e integração de uma loja com uma API e um painel administrativo independentes.

Nesta aplicação, o visitante explora o catálogo, abre a página de um produto e monta o carrinho. O painel cadastra os produtos e a API entrega esses dados à vitrine.

## Repositórios do projeto

| Repositório | Responsabilidade |
| --- | --- |
| [Frontend.Ecommerce](https://github.com/PedroCezardev/Frontend.Ecommerce) | Loja pública em React e Vite, documentada aqui. |
| [Backend.Ecommerce](https://github.com/PedroCezardev/Backend.Ecommerce) | API Express que fornece catálogo, imagens, cadastro e carrinho. |
| [Admin.Session](https://github.com/PedroCezardev/Admin.Session) | Painel React para cadastrar, listar e remover produtos da API compartilhada. |

Um produto cadastrado no painel aparece na categoria correspondente da loja após uma nova consulta à API. Loja e painel se comunicam com o mesmo backend via HTTP.

## Funcionalidades

- Home com banner, ofertas e seções de produtos populares e novas coleções alimentadas pela API.
- Navegação por categorias masculina, feminina e infantil.
- Detalhe por ID com imagem, preços, descrição demonstrativa e produtos relacionados.
- Carrinho com inclusão, remoção, quantidades e cálculo do total.
- Tela de login e cadastro integrada à API, com token salvo no `localStorage`.

O carrinho do visitante fica em memória durante a sessão da página. Com um token válido, o frontend também tenta sincronizá-lo com a API. O login depende da implementação experimental do backend. O checkout, o cupom e a newsletter são elementos visuais do protótipo.

## Tecnologias e arquitetura

**React 18**, **Vite 5**, **React Router 6**, **CSS Modules**, **PropTypes** e a API nativa `fetch`.

| Arquivo ou diretório | Responsabilidade |
| --- | --- |
| [src/main.jsx](src/main.jsx) | Inicializa o React e envolve a aplicação com o provedor da loja. |
| [src/App.jsx](src/App.jsx) | Define as rotas e o layout compartilhado com cabeçalho e rodapé. |
| [src/Context/ShopContext.jsx](src/Context/ShopContext.jsx) | Carrega o catálogo e centraliza quantidades, totais e sincronização do carrinho. |
| [src/Pages](src/Pages) | Organiza as telas da aplicação. |
| [src/Components](src/Components) | Contém os componentes de interface e seus estilos. |
| [src/assets](src/assets) | Guarda imagens e dados demonstrativos usados em partes da interface. |

### Rotas da loja

| Rota | Tela |
| --- | --- |
| `/` | Vitrine e destaques. |
| `/homens`, `/mulheres`, `/criancas` | Produtos filtrados por categoria. |
| `/product/:productId` | Detalhe do produto. |
| `/cart` | Itens do carrinho e totais. |
| `/login` | Formulários de cadastro e login. |

### Integração com a API

As chamadas do protótipo apontam para `http://localhost:4000`.

| Fluxo | Endpoints usados |
| --- | --- |
| Catálogo | `GET /allproducts` |
| Destaques da home | `GET /popularInWomen` e `GET /newcollections` |
| Conta | `POST /signup` e `POST /login` |
| Carrinho associado ao usuário | `POST /getcart`, `POST /addtocart` e `POST /removeItemCart`, com o cabeçalho `auth-token` |

## Rodar localmente

Tenha Node.js e npm instalados. Em um terminal separado, prepare o MongoDB de teste e inicie a API na porta 4000, seguindo o guia do [Backend.Ecommerce](https://github.com/PedroCezardev/Backend.Ecommerce#rodar-localmente).

```bash
git clone https://github.com/PedroCezardev/Frontend.Ecommerce.git
cd Frontend.Ecommerce
npm ci
npm run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

Abra [http://127.0.0.1:5173](http://127.0.0.1:5173). Se a vitrine estiver vazia, cadastre um produto de exemplo com imagem pelo [Admin.Session](https://github.com/PedroCezardev/Admin.Session#rodar-localmente) e recarregue a loja. Confira o produto na categoria escolhida, abra os detalhes e adicione-o ao carrinho.

| Comando | Finalidade |
| --- | --- |
| `npm run build` | Gera o frontend estático em `dist/`. |
| `npm run preview` | Abre uma prévia local do build. |
| `npm run lint` | Executa as regras do ESLint do projeto. |

## Evolução do projeto

O protótipo serviu de base visual e funcional para um template de E-commerce. Na evolução, a loja usa Next.js com TypeScript e o carrinho encaminha a consulta para o WhatsApp. O exercício de 2024 registra a primeira implementação da vitrine, do estado compartilhado e da integração com a API.
