# 🐞 Relatórios de Bugs – Testes Exploratórios

Portfólio com os bugs que encontrei e documentei durante a minha formação em **Qualidade de Software (QA) pela EBAC**, testando aplicações criadas para a prática de testes.

## 📋 Sobre o projeto

O objetivo foi praticar **testes exploratórios** e a escrita de **relatórios de bugs** claros, que permitam a qualquer pessoa reproduzir o problema.

**Aplicações testadas:**
- **QAZANDO Shop** (https://www.automationpratice.com.br): loja virtual de teste, tela de cadastro de usuário
- **Encontre o Erro** (https://encontreoerro.qazando.com.br): página criada com bugs propositais
- **EBAC-SHOP** (http://lojaebac.ebaconline.art.br): loja virtual de teste. 👉 [Veja o bug report da EBAC-SHOP](ebac-shop.md), com 2 bugs e 2 sugestões de melhoria, classificados por gravidade e prioridade

**Técnicas e conhecimentos aplicados:**
- Testes exploratórios e funcionais
- Partição de equivalência e análise de valor limite
- Classificação de severidade
- Levantamento de causa provável
- Inspeção de elementos com o Chrome DevTools

**Ambiente:** Google Chrome · Windows 11

## 📊 Resumo dos bugs encontrados

| ID | Aplicação | Título | Severidade |
|---|---|---|---|
| BUG-01 | QAZANDO Shop | Campo "Nome" aceita apenas caracteres especiais | 🟡 Média |
| BUG-02 | QAZANDO Shop | Campo "Nome" não possui limite máximo de caracteres | 🟢 Baixa |
| BUG-03 | Encontre o Erro | Botão "BLZ?" não executa nenhuma ação ao ser clicado | 🔴 Alta |
| BUG-04 | Encontre o Erro | Texto do botão "BLZ?" não informa a ação do botão | 🟢 Baixa |
| BUG-05 | Encontre o Erro | Botão "BLZ?" fora do padrão visual esperado | 🟢 Baixa (melhoria) |
| BUG-06 | Encontre o Erro | Erro de ortografia no título "Sobre a nosa empresa" | 🟢 Baixa |
| BUG-07 | Encontre o Erro | Card "Parcerias Estratégicas" exibe os elementos em ordem invertida | 🟢 Baixa |
| BUG-08 | Encontre o Erro | Texto da seção "Sucesso em Vendas" contradiz o título | 🟡 Média |
| BUG-09 | Encontre o Erro | Lista com 7 marcadores sem texto | 🟡 Média |
| BUG-10 | Encontre o Erro | Seção "Como é trabalhar aqui?" com frases inadequadas | 🟡 Média |
| BUG-11 | Encontre o Erro | Seção "Études Newsletter" em francês e inglês | 🟡 Média |

**Critério de severidade usado:**
- 🔴 **Alta:** impede o usuário de usar uma função
- 🟡 **Média:** não impede o uso, mas prejudica a credibilidade da empresa ou permite dados inválidos
- 🟢 **Baixa:** problema visual, de texto ou de padronização

---

## 🛒 QAZANDO Shop – Cadastro de usuário

### BUG-01 – Campo "Nome" aceita apenas caracteres especiais

**Severidade:** 🟡 Média

**Passos para reproduzir:**
1. Acessar a tela de Cadastro de usuário
2. Preencher o campo Nome com `""!@#$%$`
3. Preencher o E-mail com um e-mail válido
4. Preencher a Senha com 6 caracteres ou mais
5. Clicar em Cadastrar

**Resultado esperado:** o sistema deveria recusar o cadastro e exibir uma mensagem de nome inválido.

**Resultado obtido:** o cadastro foi realizado com sucesso e a mensagem exibida foi `Bem-vindo ""!@#$%$`.

**Causa provável:** o campo Nome não possui validação de formato.

**Evidência:**

![BUG-01](evidencias/bug01-nome-caracteres-especiais.png)

---

### BUG-02 – Campo "Nome" não possui limite máximo de caracteres

**Severidade:** 🟢 Baixa

**Passos para reproduzir:**
1. Acessar a tela de Cadastro de usuário
2. Preencher o campo Nome com um texto de aproximadamente 170 caracteres, incluindo vírgulas e pontos
3. Preencher o E-mail e a Senha com dados válidos
4. Clicar em Cadastrar

**Resultado esperado:** o sistema deveria limitar o tamanho do nome ou exibir uma mensagem de erro.

**Resultado obtido:** o cadastro foi realizado e o nome completo foi exibido em várias linhas na mensagem de boas-vindas, quebrando o layout.

**Causa provável:** o campo Nome não possui limite máximo de caracteres.

**Evidência:**

![BUG-02](evidencias/bug02-nome-sem-limite.png)

> 💡 **Observação:** durante os testes, também validei o campo Senha com **valor limite**. Senhas com 5 caracteres foram recusadas e com 6 ou mais foram aceitas, conforme a regra de mínimo de 6 caracteres. Senhas longas (100 caracteres) foram aceitas, o que é um comportamento adequado, já que senhas longas são mais seguras.

---

## 🔎 Encontre o Erro

### BUG-03 – Botão "BLZ?" não executa nenhuma ação ao ser clicado

**Severidade:** 🔴 Alta

**Passos para reproduzir:**
1. Acessar https://encontreoerro.qazando.com.br/
2. Clicar no botão "BLZ?"

**Resultado esperado:** ao clicar no botão, o sistema deveria executar uma ação, como abrir a próxima página.

**Resultado obtido:** nada acontece. A página continua a mesma e apenas o texto "BLZ" fica selecionado (destacado em azul), como se fosse um texto comum.

**Causa provável:** o elemento tem aparência de botão, mas aparentemente não está configurado como um botão funcional, pois não há nenhuma ação associada ao clique. O fato de o texto ser selecionado reforça essa hipótese. Necessário confirmar com o desenvolvedor.

**Evidência:**

![BUG-03, 04 e 05](evidencias/bug03-04-05-botao-blz.png)

---

### BUG-04 – Texto do botão "BLZ?" não informa a ação do botão

**Severidade:** 🟢 Baixa

**Passos para reproduzir:**
1. Acessar https://encontreoerro.qazando.com.br/
2. Verificar o texto do botão abaixo da mensagem "Essa página está lotada de bugs"

**Resultado esperado:** o botão deveria ter um texto claro, que indique a ação (ex.: "Continuar" ou "Começar").

**Resultado obtido:** o botão exibe a gíria abreviada "BLZ?", que não informa ao usuário o que acontece ao clicar.

**Causa provável:** texto definido sem considerar a clareza para o usuário.

**Evidência:** mesma imagem do BUG-03.

---

### BUG-05 – Botão "BLZ?" fora do padrão visual esperado

**Severidade:** 🟢 Baixa (melhoria visual)

**Passos para reproduzir:**
1. Acessar https://encontreoerro.qazando.com.br/
2. Verificar a aparência do botão "BLZ?"

**Resultado esperado:** o botão deveria seguir o padrão visual comum de botões de ação, com cantos arredondados e cor de destaque.

**Resultado obtido:** o botão é preto, com formato quadrado e sem destaque visual em relação ao restante da página.

**Observação:** não há requisito de design definido. Recomenda-se confirmar com a equipe o padrão visual esperado.

**Evidência:** mesma imagem do BUG-03.

---

### BUG-06 – Erro de ortografia no título "Sobre a nosa empresa"

**Severidade:** 🟢 Baixa

**Passos para reproduzir:**
1. Acessar https://encontreoerro.qazando.com.br/
2. Rolar a página até a seção do meio, logo acima do texto "EcoInnovate Solutions"
3. Verificar o título da seção

**Resultado esperado:** o título deveria ser exibido como "Sobre a **nossa** empresa".

**Resultado obtido:** o título é exibido como "Sobre a **nosa** empresa", faltando a letra "s".

**Causa provável:** erro de digitação no texto da página.

**Evidência:**

![BUG-06](evidencias/bug06-ortografia-nosa.png)

---

### BUG-07 – Card "Parcerias Estratégicas" exibe os elementos em ordem invertida

**Severidade:** 🟢 Baixa

**Passos para reproduzir:**
1. Acessar https://encontreoerro.qazando.com.br/
2. Rolar a página até a seção "Sobre a nosa empresa"
3. Observar o último card, no canto inferior direito da seção

**Resultado esperado:** o card deveria seguir o mesmo padrão dos outros 5 cards da seção: ícone ✳, depois o título "Parcerias Estratégicas" e, por último, o texto.

**Resultado obtido:** o card exibe primeiro o texto, depois o ícone ✳ e, por último, o título "Parcerias Estratégicas".

**Causa provável:** os elementos do card foram posicionados em ordem invertida no código da página.

**Evidência:**

![BUG-07](evidencias/bug07-card-parcerias-invertido.png)

---

### BUG-08 – Texto da seção "Sucesso em Vendas" contradiz o título

**Severidade:** 🟡 Média

**Passos para reproduzir:**
1. Acessar https://encontreoerro.qazando.com.br/
2. Rolar a página até a seção "Sucesso em Vendas"
3. Ler o texto abaixo do título

**Resultado esperado:** o texto deveria apresentar informações que confirmem o sucesso em vendas da empresa, de acordo com o título da seção.

**Resultado obtido:** o texto informa "Nossa empresa é um sucesso em vendas, a gente já fez mais de 2 vendas". Duas vendas é um número muito baixo, que contradiz o título. Além disso, a expressão "a gente" é informal para um site institucional.

**Causa provável:** texto provisório ou incorreto inserido na página e não revisado antes da publicação.

**Evidência:**

![BUG-08 a 11](evidencias/bug08-a-11-sucesso-em-vendas.png)

---

### BUG-09 – Lista com 7 marcadores sem texto

**Severidade:** 🟡 Média

**Passos para reproduzir:**
1. Acessar https://encontreoerro.qazando.com.br/
2. Rolar até a seção "Sucesso em Vendas"
3. Observar a lista à direita do bloco "Como é trabalhar aqui?"

**Resultado esperado:** cada item da lista deveria exibir um texto.

**Resultado obtido:** a lista exibe 7 marcadores sem nenhum texto. Os 6 primeiros mostram apenas uma bolinha seguida de um traço (–), e o último mostra apenas a bolinha.

**Causa provável:** o conteúdo da lista não foi preenchido ou não foi carregado corretamente.

**Evidência:** mesma imagem do BUG-08.

---

### BUG-10 – Seção "Como é trabalhar aqui?" com frases inadequadas

**Severidade:** 🟡 Média

**Passos para reproduzir:**
1. Acessar https://encontreoerro.qazando.com.br/
2. Rolar a página até a seção "Como é trabalhar aqui?"
3. Ler o texto abaixo do título

**Resultado esperado:** o texto deveria apresentar informações positivas sobre o ambiente de trabalho da empresa, que passem confiabilidade para o usuário.

**Resultado obtido:** a seção exibe as frases "Todo dia quebramos o site", "Todo dia fazemos war room" e "Sempre mandamos alguém embora por ter bug". Essas frases apresentam a empresa de forma negativa, como instável e com um ambiente de trabalho ruim.

**Causa provável:** texto provisório ou de teste publicado sem revisão.

**Evidência:** mesma imagem do BUG-08.

---

### BUG-11 – Seção "Études Newsletter" em francês e inglês

**Severidade:** 🟡 Média

**Passos para reproduzir:**
1. Acessar https://encontreoerro.qazando.com.br/
2. Rolar até a seção "Études Newsletter"
3. Ler o título e os itens da seção

**Resultado esperado:** o texto da seção deveria estar em português, assim como o restante do site.

**Resultado obtido:** o título da seção está em francês ("Études Newsletter") e os itens estão em inglês ("A world of thought-provoking articles.", "Case studies that celebrate architecture." e "Exclusive access to design insights.").

**Causa provável:** texto de um modelo (template) de site que não foi traduzido nem substituído pelo conteúdo da empresa.

**Evidência:** mesma imagem do BUG-08.

---

## 💡 O que aprendi

- Um bom relatório de bug precisa permitir que **qualquer pessoa reproduza o problema**: título claro, passos objetivos, resultado esperado e obtido, e evidência.
- **Um relatório = um bug.** Misturar problemas faz com que algum deles seja esquecido.
- O resultado esperado precisa ter uma **referência** (requisito, padrão do próprio site ou regra de usabilidade). Quando não há requisito, isso deve ficar claro no relatório.
- A **severidade** deve ser coerente: bugs parecidos recebem severidades parecidas.
- A **causa provável** é uma hipótese do QA e deve ser confirmada com o desenvolvedor.

---

👩‍💻 **Laís Fernanda** · QA em formação pela EBAC
