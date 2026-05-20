# 🌳 Missão Agrofloresta: Equilíbrio entre Produção e Meio Ambiente

> **Projeto desenvolvido para o Concurso Agrinho**  
> **Tema:** Agro forte, futuro sustentável: equilíbrio entre produção e meio ambiente.  
> **Formato:** Jogo Digital de Estratégia e Simulação (Web)

---

## 🎯 Objetivo do Projeto
O **Missão Agrofloresta** é um jogo educativo focado em tomada de decisões ecológicas e econômicas. O jogador assume o papel de um produtor rural que recebe um terreno com o solo degradado (apenas 10% de fertilidade). O grande desafio é produzir alimentos, gerar lucro e, ao mesmo tempo, recuperar a saúde do solo e a biodiversidade local através de técnicas de **Sistemas Agroflorestais (SAFs)**.

---

## 🔬 Conceitos Científicos Aplicados no Código (A Agroecologia por trás do Jogo)

Para vencer o jogo, o estudante precisa aplicar conceitos reais de sustentabilidade que foram programados na lógica do sistema:

1. **Importância do Sombreamento (Consórcio de Culturas):** No jogo, se o `Café` for plantado sozinho no sol, ele gera pouco lucro e degrada o solo. Porém, se for plantado ao lado de uma `Banana` ou `Árvore Nativa`, a lógica do código detecta a proximidade (`temSombra`) e quadruplica o lucro do café, simulando o microclima real das florestas produtivas.
2. **O Perigo da Monocultura:** Encher a grade apenas com `Milho` gera dinheiro rápido no início, mas esgota os nutrientes da terra rapidamente, levando à penalização e derrota nos turnos finais.
3. **Recuperação de Serviços Ecossistêmicos:** As `Árvores Nativas` não dão lucro imediato em dinheiro, mas são as responsáveis por aumentar drasticamente a barra de **Qualidade do Solo** e atrair polinizadores (eventos aleatórios positivos).
4. **Resiliência Climática:** Quando o jogo roda o evento aleatório de `Onda de Calor`, as fazendas com baixa biodiversidade perdem dinheiro. Já as fazendas com mais de 50% de biodiversidade resistem ao clima extremo sem prejuízos.

---

## 🛠️ Tecnologias Utilizadas
* **HTML5:** Estruturação semântica da grade e interface.
* **CSS3:** Estilização responsiva, identidade visual baseada em tons de terra/natureza e barras de progresso dinâmicas.
* **JavaScript (Vanilla):** Lógica de matrizes (grade 4x4), cálculo de proximidade de vizinhos, gerenciamento de estados (dinheiro, solo, turnos) e algoritmos de eventos aleatórios.
* **GitHub Pages:** Hospedagem gratuita da aplicação para acesso público dos avaliadores.

---

## 🎮 Como Jogar
1. Acesse o link do jogo (Insira aqui o link do seu GitHub Pages).
2. Você começa com R$ 500 e 10 turnos (meses) para salvar a fazenda.
3. Escolha uma cultura no menu inferior (Milho, Banana, Café ou Árvore Nativa) e clique em qualquer bloco da grade para plantar.
4. Clique em **"Avançar Mês"** para processar o crescimento, colheita e eventos climáticos.
5. **Critério de Vitória Perfeita:** Terminar os 10 turnos com mais de 70% de qualidade do solo, mais de 75% de biodiversidade e saldo bancário positivo.
