# 🛍️ Bug Report – EBAC-SHOP

Relatórios de bugs e sugestões de melhoria da loja virtual de teste **EBAC-SHOP** (http://lojaebac.ebaconline.art.br/), seguindo o modelo tradicional de bug report, com **gravidade** e **prioridade**.

**Ambiente:** Google Chrome · Windows 11
**Criado por:** Laís Fernanda

## 📊 Resumo

| ID | Tipo | Título | Gravidade | Prioridade |
|---|---|---|---|---|
| BUG-001 | Bug | Produtos exibidos sem imagem, sem nome específico e sem preço | Média | Média |
| BUG-002 | Bug | Categorias "Microphone" e "Speaker" não direcionam para suas páginas | Média | Média |
| MEL-001 | Melhoria | Simplificação do layout para destacar os produtos | Baixa | Média |
| MEL-002 | Melhoria | Padronização do idioma da loja | Baixa | Média |

> 💡 **Gravidade** mede o impacto do problema no sistema. **Prioridade** mede a urgência da correção para o negócio.

---

## BUG-001 – Produtos exibidos sem imagem, sem nome específico e sem preço

| Campo | Descrição |
|---|---|
| **URL** | http://lojaebac.ebaconline.art.br/produtos/ |
| **Gravidade** | Média |
| **Prioridade** | Média |
| **Data** | 09/11/2026 |

**Etapas para reproduzir:**
1. Acessar a página inicial da loja
2. Localizar um produto com o nome "Produto Ebac"
3. Selecionar o produto para abrir a página de detalhes
4. Verificar a imagem, o nome, o preço e a descrição do produto

**Resultado esperado:** o produto deve apresentar imagem, nome específico, preço, categoria e descrição.

**Resultado obtido:** os produtos são exibidos com uma imagem genérica (ícone cinza de "imagem indisponível") e com o nome genérico "Produto Ebac", sem preço. Outros produtos aparecem com códigos internos no nome, como "[66665692] Produto Lgc2".

**Evidências:**

![Vitrine da página inicial](evidencias/ebacshop-bug001-vitrine.png)

![Página de produtos](evidencias/ebacshop-bug001-pagina-produtos.png)

---

## BUG-002 – Categorias "Microphone" e "Speaker" não direcionam para suas páginas

| Campo | Descrição |
|---|---|
| **URL** | http://lojaebac.ebaconline.art.br/produtos/?swoof=1&post_type=product |
| **Gravidade** | Média |
| **Prioridade** | Média |
| **Data** | 09/11/2026 |

**Etapas para reproduzir:**
1. Acessar a página inicial da loja
2. Abrir o menu "All Categories"
3. Clicar na categoria "Microphone"
4. Verificar se a página da categoria é carregada
5. Repetir os passos 2 a 4 com a categoria "Speaker"

**Resultado esperado:** o sistema deve direcionar o usuário para a página da categoria selecionada, exibindo apenas os produtos dessa categoria.

**Resultado obtido:** ao clicar em "Microphone" ou em "Speaker", o usuário não é levado para a página da categoria. A página exibida continua sendo a lista geral de "Produtos", com itens que não pertencem à categoria escolhida.

**Observação:** as duas categorias foram reunidas em um só relatório porque apresentam o mesmo comportamento, no mesmo menu, e provavelmente têm a mesma causa.

**Evidência:**

![Menu de categorias](evidencias/ebacshop-bug002-categorias.png)

---

## MEL-001 – Simplificação do layout para destacar os produtos

| Campo | Descrição |
|---|---|
| **URL** | http://lojaebac.ebaconline.art.br/ |
| **Gravidade** | Baixa |
| **Prioridade** | Média |
| **Data** | 10/11/2026 |

**Etapas para reproduzir:**
1. Acessar a página inicial da loja
2. Observar a organização dos elementos e das informações
3. Navegar pelas diferentes seções do site
4. Verificar a quantidade de anúncios, textos e imagens exibidos

**Situação atual:** a página inicial tem muitos banners de produtos que não são vendidos na loja (Galaxy Note7, iPhone, fone AKG, MacBook), uma seção "Produtos Sugeridos" vazia e uma seção de blog com conteúdo de exemplo. Esses elementos tiram o destaque dos produtos que realmente estão à venda.

**Melhoria sugerida:**
- Dar mais destaque aos produtos à venda, com imagens reais de cada um
- Remover ou preencher a seção "Produtos Sugeridos", que está vazia
- Substituir os banners por promoções de produtos da própria loja
- Remover a seção de blog ou substituí-la por conteúdo real, já que hoje ela não contribui para a compra

**Evidência:**

![Página inicial](evidencias/ebacshop-mel001-layout.png)

---

## MEL-002 – Padronização do idioma da loja

| Campo | Descrição |
|---|---|
| **URL** | http://lojaebac.ebaconline.art.br/ |
| **Gravidade** | Baixa |
| **Prioridade** | Média |
| **Data** | 10/11/2026 |

**Etapas para reproduzir:**
1. Acessar a página inicial da loja
2. Navegar pelos menus e categorias
3. Acessar diferentes páginas e funcionalidades do site
4. Observar os textos apresentados em cada seção

**Situação atual:** o site está em português, mas vários textos aparecem em inglês, como "All Categories", "Microphone", "Speaker", "Best Selling", "Recommended", "Featured in Categories", "Shop Now", "Cart" e "Enter your search".

**Melhoria sugerida:** exibir todos os menus, botões e mensagens em português, mantendo o mesmo idioma em todas as páginas.

**Evidência:**

![Textos em inglês](evidencias/ebacshop-mel002-idioma.png)

---

[⬅️ Voltar para o início](README.md)
