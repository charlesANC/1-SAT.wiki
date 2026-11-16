---
marp: true
theme: default
paginate: true
math: mathjax
---

# 1. Atualização de crenças sob incerteza em agentes BDI

**Da estrutura algébrica dos estados epistêmicos à representação por bitmaps**

Charles A. N. Costa · UnB

**Base formal:** Costa, Souza e Ralha, *An Algebraic Structuring of Epistemic States for BDI Agents in Uncertain Environments*, AAMAS 2026.

**Proposta computacional:** representação de conjunções de literais por dois bitmaps (Costa e Ralha, *Bitwise representation of possible worlds semantics*, manuscrito WPOS 2026).

---

# 2. O paradigma BDI

Um agente BDI segue um ciclo de percepção, revisão de crenças, deliberação e ação:

```mermaid
flowchart LR
    ENV["Ambiente"]

    subgraph AG["Agente BDI"]
        P["Percepções"]
        BRF["Função de revisão
de crenças"]
        B["Crenças
(Beliefs)"]
        O["Geração de opções"]
        D["Desejos
(Desires)"]
        F["Filtragem / deliberação"]
        I["Intenções
(Intentions)"]
        PS["Seleção de plano"]
        EX["Execução de ação"]
    end

    ENV -->|estímulos / mudanças| P
    P --> BRF <--> B
    B --> O --> D
    B --> F
    D --> F --> I
    I --> PS --> EX
    EX -->|ações| ENV
    B -. contexto .-> PS
```

**Crenças** descrevem o que o agente considera possível ($\neq$ verdadeiro!); **desejos** são estados que ele gostaria de alcançar; **intenções** são objetivos aos quais ele se comprometeu após deliberar.

*Diagrama adaptado da figura “A Schematic Model of a BDI agent”, em Hexmoor, Venkata e Hayes, “Modelling social norms in multiagent systems”,* Journal of Experimental & Theoretical Artificial Intelligence *18(1), 2006. DOI: 10.1080/09528130500466783.*

---

# 3. Por que precisamos de uma plataforma para agentes BDI?

O modelo BDI descreve **como um agente delibera** usando crenças, desejos e intenções, mas não determina, por si só, como construir e executar esses agentes em software.

Uma plataforma de programação BDI é importante porque transforma esses conceitos em mecanismos executáveis:

- **Base de crenças** para consultar e atualizar informações;
- **Metas e eventos** para orientar o ciclo de raciocínio;
- **Planos** para associar condições à execução de ações;
- **Interpretador** para selecionar e executar os planos.

**É nesse contexto que surge o Jason:** uma plataforma de implementação de agentes em AgentSpeak, amplamente utilizada em pesquisa e ensino de sistemas multiagentes.

---

# 4. Programando agentes: AgentSpeak e Jason

O agente interage com o ambiente por meio da execução de planos. Um plano tem **evento de disparo**, **contexto** (condição sobre as crenças) e **corpo** (ações).

```text
+!caminhar : ~chuva <-
    .print("Vou caminhar!").
```
ou 

```text
+!caminhar : not chuva <-
    .print("Vou caminhar!").
```

```mermaid
flowchart LR
  E["Evento\n+!caminhar"] --> C{"Contexto\nnot chuva?"}
  C -->|Sim| P["Corpo do plano\nexecutar ações"]
  C -->|Não| N["Plano não aplicável"]
```

*Exemplo didático em sintaxe Jason: `not chuva` testa a ausência dessa crença na base.*

---

# 5. A base de crenças e o problema da ausência de informação

Uma base de crenças armazena literais: átomos proposicionais ou suas negações.

**Situação inicial:** `Q` = “é quarta-feira”; `C` = “está chovendo”.

- Base inicial: $B=\{Q\}$.
- Objetivo: sair para caminhar.
- Plano $P_1$: caminhar quando `not C` for satisfeito.

```mermaid
flowchart LR
 B["Base de crenças\n{Q}"] --> T{"C está presente?"}
 T -->|Não| P["P₁ aplicável em Jason"]
 P --> X["Mas isso significa\nque NÃO chove?"]
```

**Pergunta:** a ausência de `C` justifica concluir que não está chovendo?

---

# 6. Dois mundos possíveis

Saber apenas que é quarta-feira não informa se chove ou não.

```mermaid
flowchart TD
 S["Estado atual\nB = {Q}"] --> W1["Mundo w₁\nQ ∧ ¬C\nquarta-feira, sem chuva"]
 S --> W2["Mundo w₂\nQ ∧ C\nquarta-feira, com chuva"]
```

Na interpretação modal, aquilo em que o agente acredita deve ser verdadeiro em **todos os mundos acessíveis**. Aqui, apenas $Q$ é verdadeiro nos dois.

---

# 7. De conjuntos de literais a conjunções

Sobre o alfabeto $At=\{Q,C\}$, cada **mundo possível completo** determina o valor de verdade de todos os átomos e pode ser descrito por um conjunto consistente de literais.

| Mundo | Conjunto de literais | Conjunção equivalente |
|---|---|---|
| $w_1$ | $\{Q,\neg C\}$ | $Q\land\neg C$ |
| $w_2$ | $\{Q,C\}$ | $Q\land C$ |

A interpretação é a mesma: os literais do conjunto devem ser verdadeiros **simultaneamente**, por isso os conectamos por $\land$.

$$
w_1\models Q\land\neg C
$$

Já a descrição parcial $\{Q\}$ corresponde à fórmula $Q$ e **não identifica um único mundo completo**: seus modelos incluem tanto $w_1$ quanto $w_2$.

**Assim, uma conjunção de literais pode representar um mundo completo ou um conjunto de mundos compatíveis**, dependendo de quais átomos aparecem nela.

---

# 8. Do estado de crenças ao estado epistêmico

Suponha que, às quartas-feiras, a chance de chover seja de apenas **30%**.

```mermaid
flowchart TD
 E["Estado epistêmico"] --> W1["w₁: Q ∧ ¬C\nPreferível · 70%"]
 E --> W2["w₂: Q ∧ C\nMenos provável · 30%"]
```

O agente passa a representar não apenas **quais mundos são possíveis**, mas também **uma preferência/ordenação entre eles**. Comunicar o estado epistêmico é comunicar ambos.

*As porcentagens ilustram a intuição; uma ordenação de plausibilidade não precisa ser uma distribuição de probabilidades.*

---

# 9. CAN+: estados epistêmicos em agentes BDI

CAN+ permite modelar agentes cujas crenças são organizadas em **estados epistêmicos**, cada um associado a um domínio de conhecimento relevante.

```mermaid
flowchart TD
 A["Agente CAN+"] --> E1["Estado epistêmico:\nclima"]
 A --> E2["Estado epistêmico:\nlocalização"]
 A --> E3["Estado epistêmico:\nrecursos"]
 E1 --> B1["Crenças ponderadas"]
 E2 --> B2["Crenças ponderadas"]
 E3 --> B3["Crenças ponderadas"]
```

Diferentemente de AgentSpeak/Jason, CAN+ é apresentada aqui como uma **linguagem de modelagem**, com ambiente próprio de execução.

---

# 10. Estados epistêmicos e crenças ponderadas

No CAN+, um estado epistêmico associa um grau de plausibilidade a cada mundo possível:

$$\Phi:\Omega\to\mathbb{Z}_{\infty},\qquad \mathbb{Z}_{\infty}=\mathbb{Z}\cup\{-\infty,+\infty\}.$$

Uma base de crenças ponderadas é um conjunto de pares $(\varphi,m)$, com $m\in\mathbb Z$, cujas fórmulas são **mutuamente incompatíveis**: para pares distintos, $\varphi_i\land\varphi_j$ é insatisfatível.

A base induz o estado epistêmico:

$$\Phi_B(\omega)=\begin{cases}m,&\text{se }(\varphi,m)\in B\text{ e }\omega\models\varphi,\\0,&\text{caso contrário.}\end{cases}$$

**Interpretação:** valores maiores representam maior plausibilidade; o zero é o valor padrão fora das fórmulas representadas.

*Fonte: definições 2.1, 2.4 e 2.5 do artigo (AAMAS 2026).*

---

# 11. Por que revisar crenças ponderadas?

A chegada de novas informações modifica os **graus de plausibilidade dos mundos possíveis**, sem exigir que todos recebam a mesma alteração.

```mermaid
flowchart LR
 A["Base ponderada A"] --> R["Revisão de crenças"]
 B["Base ponderada B"] --> R
 R --> N["Nova base ponderada"]
```

Na revisão proposta, os mundos que satisfazem **A e B** têm seus pesos somados. Mundos representados por apenas uma das bases preservam seus pesos.

**Importante:** a consistência exigida é interna a cada base ponderada: fórmulas distintas da mesma base não compartilham modelos.

*Fonte: definição 4.2 e explicação da figura 1 do artigo.*

---

# 12. Nosso operador de revisão: $\oplus_s$

Sejam $A,B\in G$ duas bases de crenças ponderadas. A **definição 4.2** do artigo estabelece:

$$A\oplus_s B=A_B^+\cup A_B^-\cup B_A^-$$

$$A_B^+=\{(\alpha\land\beta,m+n)\mid(\alpha,m)\in A,\ (\beta,n)\in B\}$$

$$A_B^-=\{(\alpha\land\neg\bigvee B^*,m)\mid(\alpha,m)\in A\}$$

$$B_A^-=\{(\beta\land\neg\bigvee A^*,n)\mid(\beta,n)\in B\}$$

Aqui, $C^*=\{\varphi\mid(\varphi,k)\in C\}$: as fórmulas de $C$ sem seus pesos. Pares com fórmulas insatisfatíveis são descartados.

**Interpretação:** somar os pesos na interseção e manter os valores nas regiões exclusivas.

---

# 13. Propriedades algébricas: grupo abeliano

O operador $\oplus_s$ é fechado no conjunto de bases ponderadas e induz um **grupo abeliano sobre classes de equivalência semântica**:

$$\mathrm{G}=\langle G/{\equiv},\oplus_s\rangle$$

| Propriedade | Resultado (sobre equivalência $\equiv$) |
|---|---|
| Associatividade | $(A\oplus_s B)\oplus_s C\equiv A\oplus_s(B\oplus_s C)$ |
| Comutatividade | $A\oplus_s B\equiv B\oplus_s A$ |
| Neutro | $A\oplus_s\varnothing\equiv A$ |
| Inverso | $-A=\{(\alpha,-m)\mid(\alpha,m)\in A\}$ e $A\oplus_s(-A)\equiv\varnothing$ |

**A distinção é essencial:** bases diferentes na sintaxe podem induzir o mesmo estado epistêmico. O teorema 4.14 prova a estrutura de grupo no quociente $G/{\equiv}$, não a igualdade literal de todas as bases.

*Fonte: proposições 4.5, 4.9, 4.11–4.13 e teorema 4.14.*

---

# 14. Como funciona a revisão? Diagrama de Venn

![w:680 Diagrama de Venn dos modelos de A e B](figura_venn_operador.png)

**Região comum:** $A_B^+$ recebe $m+n$. **Regiões exclusivas:** $A_B^-$ mantém $m$ e $B_A^-$ mantém $n$.

*Diagrama redesenhado a partir da figura 1 e da definição 4.2 do artigo AAMAS 2026.*

---

# 15. O custo da satisfatibilidade

O operador $\oplus_s$, **em sua forma geral**, envolve testes de satisfatibilidade proposicional; o problema SAT é NP-completo.

Para uma **conjunção de literais**, entretanto, basta detectar se um átomo aparece tanto positivamente quanto negado:

$$F=a\land b\land\neg c\land\neg a\quad\Rightarrow\quad\mathrm{SAT}(F)=\mathrm{falso}.$$

```mermaid
flowchart LR
 F["Conjunção de literais"] --> T{"Existe p e ¬p?"}
 T -->|Sim| N["Insatisfatível"]
 T -->|Não| S["Satisfatível"]
```

A verificação estrutural tem custo linear no número de literais lidos, antes da otimização com bitmaps.

*Fonte do enquadramento sobre SAT: seção 4.1 do artigo. A otimização por bitmaps é proposta computacional adicional.*

---

# 16. Restringir fórmulas a conjunções

O artigo apresenta regras de simplificação para reescrever fórmulas e reduzir o uso de disjunções; isso pode facilitar verificações de satisfatibilidade (seção 4.2).

Com um alfabeto finito de $n$ átomos, há:

$$|\Omega|=2^n$$

mundos possíveis completos.

**Limite importante:** o fato de um teste de conjunção ser linear **não torna automaticamente linear** a revisão completa. Negar a disjunção de fórmulas e construir regiões exclusivas pode exigir fórmulas mais complexas ou uma decomposição em várias conjunções.

O objetivo seguinte é acelerar **testes e composições elementares** sobre conjunções, sem confundir isso com resolver toda a complexidade do operador.

---

# 17. Próximo desafio: representação eficiente

Para executar o operador da definição 4.2, é útil verificar rapidamente se duas conjunções podem compartilhar algum mundo possível.

```mermaid
flowchart LR
 A["Fórmulas como conjunções"] --> B["Verificar compatibilidade"]
 B --> C["Calcular interseções"]
 C --> D["Representar literais em bits"]
```

**Ideia computacional:** associar cada átomo a um índice fixo e codificar uma conjunção por **dois bitmaps**, um para ocorrências positivas e outro para negativas.

*Esta representação é a proposta de implementação discutida nesta apresentação; não faz parte da definição 4.2 publicada no artigo.*

---

# 18. Um alfabeto finito e uma função de ranking

Seja um **alfabeto proposicional finito** $\mathcal A=\{a_1,\dots,a_n\}$, com $|\mathcal A|=n$.

A proposta estabelece uma **bijeção** (função de ranking):

$$r:\mathcal A\xrightarrow{\sim}\{1,2,\ldots,n\}.$$

Para $\mathcal A=\{a,b,c,d\}$, podemos adotar $r(a)=1$, $r(b)=2$, $r(c)=3$ e $r(d)=4$.

| Átomo | $a$ | $b$ | $c$ | $d$ |
|---|:---:|:---:|:---:|:---:|
| Ranking $r$ | 1 | 2 | 3 | 4 |

**Por que isso importa?** O mesmo átomo ocupa sempre a mesma posição em qualquer fórmula, permitindo comparar bitmaps diretamente.

*Fonte: seção 3 do manuscrito WPOS 2026. Na implementação Java, a posição física do bit pode ser `r(a)-1`.*

---

# 19. Definição formal: um par de bitmaps

Para cada conjunção de literais $F$, usamos dois bitmaps de comprimento $n$:

$$F\longleftrightarrow(P_F^+,P_F^-).$$

$$P_F^+[i]=1\iff a_i\in\mathrm{Lit}(F)$$

$$P_F^-[i]=1\iff\neg a_i\in\mathrm{Lit}(F)$$

**Exemplo:** $F=a\land b\land\neg c\land d$.

| Átomo / posição | $a$ (1) | $b$ (2) | $c$ (3) | $d$ (4) |
|---|:---:|:---:|:---:|:---:|
| Positivos $P_F^+$ | **1** | **1** | 0 | **1** |
| Negativos $P_F^-$ | 0 | 0 | **1** | 0 |

**Representação visual:** $(1101,0010)$ — bits exibidos na ordem crescente do ranking.

*Um átomo ausente tem ambos os bits iguais a zero. Fonte: seção 3 do manuscrito WPOS 2026.*

---

# 20. Definição 1 — satisfatibilidade

Uma conjunção $F$ é satisfatível se, e somente se, nenhum átomo ocorrer **simultaneamente nas formas positiva e negativa**:

$$\mathrm{SAT}(F)\iff(P_F^+\land P_F^-)=0.$$

| Conjunção | $P^+$ | $P^-$ | AND bit a bit | Resultado |
|---|:---:|:---:|:---:|---|
| $a\land b\land\neg c\land d$ | `1101` | `0010` | `0000` | Satisfatível |
| $a\land\neg a\land c$ | `1010` | `1000` | `1000` | Insatisfatível |

**Uma operação AND e uma comparação com zero**, quando os bitmaps cabem em uma palavra de máquina.

*Fonte: definição 1 do manuscrito WPOS 2026; `\land` é usado nas fórmulas para simbolizar o AND bit a bit.*

---

# 21. Definição 2 — consequência lógica

Se $F$ e $G$ são **conjunções satisfatíveis**, então $F\models G$ se, e somente se, cada literal de $G$ também ocorre em $F$:

$$F\models G\iff\mathrm{Lit}(G)\subseteq\mathrm{Lit}(F).$$

Na representação por bitmaps:

$$F\models G\iff
\begin{cases}
P_F^+\land P_G^+=P_G^+\\
P_F^-\land P_G^-=P_G^-
\end{cases}$$

**Exemplo:** $F=a\land\neg b\land c$, $G=\neg b\land c$.

| Fórmula | $P^+$ | $P^-$ |
|---|:---:|:---:|
| $F$ | `1010` | `0100` |
| $G$ | `0010` | `0100` |

Ambos os testes de inclusão são verdadeiros; logo, **$F\models G$**.

*Fonte: definição 2 do manuscrito WPOS 2026.*

---

# 22. Definição 3 — conjunção por OR bit a bit

A conjunção $H=F\land G$ é representada pela **união** das posições marcadas em cada bitmap:

$$H=(P_F^+\lor P_G^+,\ P_F^-\lor P_G^-).$$

**Exemplo:** $F=a\land\neg b\land c$ e $G=a\land d$.

| Fórmula | $P^+$ | $P^-$ |
|---|:---:|:---:|
| $F$ | `1010` | `0100` |
| $G$ | `1001` | `0000` |
| **$H=F\land G$** | **`1011`** | **`0100`** |

Portanto, $H=a\land\neg b\land c\land d$.

**Observação:** a representação também expressa conjunções inconsistentes; depois da composição, a satisfatibilidade pode ser testada com a definição 1.

*Fonte: definição 3 do manuscrito WPOS 2026.*

---

# 23. Aplicação: interseção de modelos no operador $\oplus_s$

Para decidir se duas conjunções **já satisfatíveis** $F$ e $G$ compartilham algum modelo, basta verificar conflitos cruzados:

$$\mathrm{SAT}(F\land G)\iff
\big[(P_F^+\land P_G^-)\lor(P_F^-\land P_G^+)\big]=0.$$

**Exemplo:** $F=a\land\neg b$ e $G=\neg a\land c$.

| Verificação | Resultado (ordem $a,b,c,d$) |
|---|:---:|
| $P_F^+\land P_G^-$ | `1000` |
| $P_F^-\land P_G^+$ | `0000` |
| União dos conflitos | **`1000`** |

Como há conflito, $F\land G$ é insatisfatível — essas duas conjunções não contribuem para a região compartilhada $A_B^+$ da revisão.

**Escopo:** acelera verificações elementares; não resolve, sozinho, a construção das regiões exclusivas ou toda a complexidade de $\oplus_s$.

---

# 24. Alternativas para manipular conjunções em Java

| Abordagem | Como representa ou verifica fórmulas |
|---|---|
| **Bitwise (nossa proposta)** | Um par de bitmaps por conjunção; operações bit a bit para satisfatibilidade, consequência e composição |
| **HashSet** | Conjuntos de literais; consultas de pertinência para detectar contradições e verificar inclusão |
| **LogicNG — MiniSat** | Solver SAT de propósito geral integrado à biblioteca de lógica proposicional Java |
| **LogicNG — Glucose** | Outra implementação de solver SAT disponível no ecossistema LogicNG |

**Motivação da comparação:** confrontar uma representação especializada para conjunções com uma estrutura de dados convencional e com solvers gerais.

*Nota: o custo de representar e preparar as fórmulas deve ser distinguido do custo de verificá-las.*

---

# 25. Síntese e próximos passos

**Duas contribuições complementares:**

- **Algébrica:** o operador $\oplus_s$ estrutura classes de equivalência de bases de crenças como um grupo abeliano, permitindo raciocínio equacional e inversos.
- **Computacional:** representar conjunções de literais com $(P^+,P^-)$ para realizar verificações lógicas com operações bitwise.

Para um alfabeto que caiba em uma palavra de máquina, as operações primitivas sobre os bitmaps têm custo $O(1)$; para $n$ átomos em palavras de $w$ bits, o custo cresce com $O(\lceil n/w\rceil)$.

**Próximos passos:** estudar a integração com bases de crenças BDI e avaliar desempenho, consumo de memória e as demais operações lógicas.

*Fontes: artigo AAMAS 2026; manuscrito WPOS 2026.*

---

# 26. Obrigado!

**Charles A. N. Costa**

**Contato:** [charles.costa@camara.leg.br](mailto:charles.costa@camara.leg.br)

*Perguntas e comentários são bem-vindos.*

---

# 27. FIM

**A apresentação principal termina aqui.**

---

<!-- _class: compact -->
# 28. Material complementar — Experimento JMH: conjunções satisfatíveis

**Tempo médio por invocação de benchmark (ms/op)**, JMH `AverageTime`, `Cnt = 25`. Cada célula apresenta **Score ± Error**.

| Algoritmo | 1.000 | 5.000 | 10.000 |
|---|---:|---:|---:|
| **Bitwise** | 9,035 ± 0,175 | 8,976 ± 0,166 | 9,330 ± 0,293 |
| **HashSet** | **4,156 ± 0,090** | **4,084 ± 0,035** | **4,148 ± 0,069** |
| MiniSat | 13,750 ± 0,098 | 13,687 ± 0,238 | 16,661 ± 1,953 |
| Glucose | 17,601 ± 0,333 | 17,559 ± 0,125 | 17,890 ± 1,105 |

Os valores de 1.000, 5.000 e 10.000 são o **parâmetro `iterations` do benchmark**, não a quantidade de observações estatísticas JMH (`Cnt`).

**Menor tempo é melhor.** Nesta versão revisada, o HashSet foi o mais rápido nas três configurações.

*Fonte: `Benchmark_Revised_Output_All.txt`, resultados JMH anteriormente discutidos. Não são as tabelas do manuscrito WPOS.*

---

<!-- _class: compact -->
# 29. Material complementar — Experimento JMH: conjunções insatisfatíveis

**Tempo médio por invocação de benchmark (ms/op)**, JMH `AverageTime`, `Cnt = 25`. Cada célula apresenta **Score ± Error**.

| Algoritmo | 1.000 | 5.000 | 10.000 |
|---|---:|---:|---:|
| **Bitwise** | 9,889 ± 0,281 | 9,592 ± 0,181 | 9,460 ± 0,111 |
| **HashSet** | **4,145 ± 0,026** | **4,143 ± 0,036** | **4,117 ± 0,021** |
| MiniSat | 7,412 ± 0,142 | 7,388 ± 0,183 | 7,367 ± 0,207 |
| Glucose | 9,673 ± 0,588 | 9,414 ± 0,400 | 9,981 ± 0,471 |

**Neste ensaio**, a ordem de desempenho foi: HashSet, MiniSat e, depois, Bitwise/Glucose com resultados próximos dependendo do parâmetro.

*Fonte: `Benchmark_Revised_Output_All.txt`. Resultados de satisfatibilidade em JMH; valores não devem ser confundidos com tempos de inicialização e operação do PDF WPOS.*

---

# 30. Material complementar — Interpretação dos resultados JMH

**O resultado experimental não confirmou, até aqui, a superioridade global de desempenho da implementação bitwise.**

- O **HashSet** foi o mais rápido nos dois cenários: aproximadamente **4,1 ms/op**, contra cerca de **9–10 ms/op** da implementação bitwise.
- O desempenho de **MiniSat e Glucose** variou entre entradas satisfatíveis e insatisfatíveis; diferenças de caminho de execução e preparação dos solvers podem influenciar a comparação.
- Tempos quase constantes entre os parâmetros 1.000, 5.000 e 10.000 sugerem **examinar exatamente o trabalho executado por invocação**, antes de interpretar a escala do problema.

**Interpretação:** a complexidade $O(1)$ de uma operação bitwise sobre uma palavra não garante que o *benchmark completo* seja mais rápido. Há custos de estrutura de dados, iteração, chamadas e preparo dos dados que precisam ser isolados.

**Próximo experimento:** medir separadamente conversão/carregamento, teste individual de satisfatibilidade e processamento de lotes idênticos, verificando equivalência do trabalho entre os algoritmos.
