# Specification Document: Oelexis - Jogo de Simulação de Vendas

## 1. Visão Geral e Identidade
* **Nome do Projeto:** Oélexis
* **Tema Visual (Modo Escuro Padrão):**
  * **Fundo / Base:** Preto (`#121212`)
  * **Destaques Primários:** Roxo (`#8A2BE2`)
  * **Destaques Secundários / Ações:** Laranja (`#FF6B00`)
* **Tema Visual (Modo Claro - Opcional):**
  * **Fundo / Base:** Cinza Claro (`#F4F4F9`)
  * **Cards e Módulos:** Branco (`#FFFFFF`)
  * **Texto:** Escuro (`#121212`)
* **Estado Inicial do Usuário:** 
  * Saldo inicial: **1.000 moedas**
  * Histórico de vendas inicial: **0 vendas**
  * Configurações: Pop-ups de venda **Ativados** | Modo Escuro **Ativado**.

---

## 2. Layout Global e Navegação
- [ ] **Cabeçalho Fixo (Header):**
  - Esquerda: Logo/Título **Oélexis**.
  - Centro: Menu com as abas de navegação.
  - Direita: Contador de moedas visível em tempo real (`💰 [1000] Moedas`).
- [ ] **Abas Iniciais do Menu:**
  1. `Comprar` (Ativa por padrão ao carregar)
  2. `Vender`
  3. `Inventário`
  4. `Investir`
  5. `Configurações`
- [ ] **Aba Dinâmica:**
  * `Músicas`: Fica oculta até que o jogador adquira o item raro **Caixa de Som**.

---

## 3. Lógica das Áreas / Abas

### 3.1. Aba: Comprar
- [ ] **Geração Procedural de Produtos:**
  - Os produtos são representados por **Emojis** como foto, acompanhados de um nome gerado/associado.
  - **Início do jogo:** Apresentar exatamente **6 produtos** disponíveis.
  - **Progressão do Mercado:** A cada **1 venda concluída**, o mercado gera **+3 novos produtos** na loja.
- [ ] **Algoritmo de Preço do Mercado:**
  - **Mínimo absoluto:** 20 moedas.
  - **Máximo absoluto:** 1000 moedas (Probabilidade Rara: ~2%).
  - **Faixa de Preço Média:**
    - Vendas de 0 a 3: Entre **20 e 100 moedas**.
    - A partir da 4ª venda: O limite da faixa média sobe em **+100 moedas a cada 3 vendas realizadas**.
- [ ] **Seção de Itens Raros (Loja Especial):**
  - **Cartaz (1000 moedas):** Reduz em **20%** o tempo de espera de todos os anúncios de venda ativos. *(Compra única / Efeito Passivo Permanente)*.
  - **Caixa de Som (1000 moedas):** Desbloqueia permanentemente a aba `Músicas` no menu. *(Compra única)*.
  - **Pincel (600 moedas):** Item consumível. Pode ser comprado **múltiplas vezes** e acumula no inventário.
- [ ] **Validação de Compra:** O botão de compra fica desabilitado se o saldo for insuficiente ou se o item único (Cartaz/Caixa) já foi adquirido.

---

### 3.2. Aba: Inventário
- [ ] Exibe os produtos comprados não anunciados e os Pincéis acumulados.
- [ ] Para cada item comum: Exibir Emoji, Nome, Valor Base e o botão `[Anunciar para Venda]`.
- [ ] **Uso do Pincel (Item Consumível):**
  - Se houver `Pincel > 0` no inventário, exibir o botão `[Usar Pincel (x2 Valor)]` nos produtos comuns.
  - Ao usar: O **Valor Base** do produto é multiplicado por **2x**, e a quantidade de Pincéis no inventário diminui em 1.

---

### 3.3. Aba: Vender (Anúncios Ativos)
- [ ] Exibe os produtos que o usuário colocou à venda no mercado.
- [ ] **Definição de Preço:**
  - Ao anunciar, o usuário define o valor desejado.
  - O valor pode ser **editado a qualquer momento** antes da venda ocorrer.
- [ ] **Lógica de Venda e Timer de Clientes Fictícios:**
  - **Preço Base (100%):** Tempo de espera de **30 segundos**.
  - **Aumento Proporcional:** Para cada **+15%** cobrado acima do Preço Base, adicionar **+30 segundos** ao tempo.
  - **Preço Abusivo (≥ 300% do valor base):** O produto **não é vendido** (Exibir: *"Preço muito alto - Sem interessados"*).
  - **Modificador do Cartaz:** Se o jogador possui o Cartaz, aplicar **-20%** sobre o tempo total de espera calculado.
- [ ] **Conclusão da Venda:**
  - Timer zerado $\to$ Produto removido da aba Vender.
  - Valor creditado ao saldo de moedas.
  - Incrementa histórico de vendas (+3 itens na loja Comprar).
  - Exibir Pop-up de confirmação de venda (se ativado nas configurações).

---

### 3.4. Aba: Investir
- [ ] **Módulo 1: Poupança (Rendimento Seguro)**
  - O usuário insere um valor para investir.
  - Rende **15% sobre o valor investido a cada 180 segundos** de jogo aberto.
  - O usuário pode resgatar o valor + rendimento acumulado a qualquer momento.
- [ ] **Módulo 2: Cassino / Roleta (Risco)**
  - O usuário aposta um valor em moedas.
  - Ao girar a roleta, as chances são calculadas:
    - **15% de chance:** Ganha o dobro do valor apostado (Lucro de 100%).
    - **20% de chance:** Recupera 100% do valor apostado (Empate).
    - **65% de chance:** Perde todo o valor apostado.

---

### 3.5. Aba: Músicas (Bloqueada/Oculta Inicialmente)
- [ ] Exibida apenas após a compra da **Caixa de Som**.
- [ ] Apresenta um tocador de mídia simples com opções para alternar trilhas sonoras de fundo.

---

### 3.6. Aba: Configurações
- [ ] **Toggle Switch:** Ativar / Desativar **Modo Escuro** (Alterna entre a paleta escura e clara).
- [ ] **Toggle Switch:** Ativar / Desativar **Pop-ups de Venda**.
