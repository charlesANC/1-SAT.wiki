---
marp: true
theme: default
paginate: true
math: mathjax
---

# Atualização de crenças sob incerteza em agentes BDI

**Da representação de estados epistêmicos à computação com bitmaps**

Charles A. N. Costa · Pesquisa de doutorado · UnB

**Ideia central:** propor um operador algébrico de atualização de crenças para agentes BDI e uma representação computacional eficiente para conjunções de literais.

---

# 2. O paradigma BDI

Um agente BDI segue o modelo de raciocínio prático de Bratman:

```mermaid
flowchart LR
    B["Crenças (Beliefs)\nO que o agente considera verdadeiro"]
    D["Desejos (Desires)\nEstados que gostaria de alcançar"]
    S{"Seleção\nde objetivos e planos"}
    I["Intenções (Intentions)\nCompromissos assumidos"]
    A["Execução de ações"]
    B --> S
    D --> S
    S --> I --> A
    A -. "Percepções" .-> B
```

**Crenças** descrevem o agente e o ambiente; **desejos** são objetivos potencialmente conflitantes; **intenções** são objetivos que o agente decidiu perseguir.

---

# 3. Programando agentes: AgentSpeak e Jason

O agente interage com o ambiente por meio da execução de planos. Um plano tem **evento de disparo**, **contexto** (condição sobre as crenças) e **corpo** (ações).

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

# 4. A base de crenças e o problema da ausência de informação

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

# 5. Dois mundos possíveis

Saber apenas que é quarta-feira não informa se chove ou não.

```mermaid
flowchart TD
 S["Estado atual\nB = {Q}"] --> W1["Mundo w₁\nQ ∧ ¬C\nquarta-feira, sem chuva"]
 S --> W2["Mundo w₂\nQ ∧ C\nquarta-feira, com chuva"]
```

Na interpretação modal, aquilo em que o agente acredita deve ser verdadeiro em **todos os mundos acessíveis**. Aqui, apenas $Q$ é verdadeiro nos dois.

---

# 6. Do estado de crenças ao estado epistêmico

Suponha que, às quartas-feiras, a chance de chover seja de apenas **30%**.

```mermaid
flowchart TD
 E["Estado epistêmico"] --> W1["w₁: Q ∧ ¬C\nPreferível · 70%"]
 E --> W2["w₂: Q ∧ C\nMenos provável · 30%"]
```

O agente passa a representar não apenas **quais mundos são possíveis**, mas também **uma preferência/ordenação entre eles**. Comunicar o estado epistêmico é comunicar ambos.

*As porcentagens ilustram a intuição; uma ordenação de plausibilidade não precisa ser uma distribuição de probabilidades.*

---

# 7. CAN+: estados epistêmicos em agentes BDI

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

# 8. Crenças ponderadas

No modelo discutido, uma crença ponderada associa uma fórmula proposicional a um peso inteiro:

$$ (\varphi, k),\qquad k\in\mathbb Z. $$

| Peso | Interpretação intuitiva |
|:---:|---|
| $k>0$ | Grau de possibilidade / plausibilidade |
| $k=0$ | Ignorância |
| $k<0$ | Grau de impossibilidade |

Quanto maior o peso, mais preferível a crença no ordenamento adotado.

**Figura conceitual:** `impossibilidade  ←  −3  −2  −1  0  +1  +2  +3  →  possibilidade`

---

# 9. Por que atualizar crenças?

Novas informações podem modificar a base e exigir tratamento de conflitos.

```mermaid
flowchart LR
 B["Crenças atuais"] --> U["Operador de\natualização"]
 N["Nova informação"] --> U
 U --> R["Base resultante\ncom tratamento de conflitos"]
```

No exemplo do clima, $C$ e $\neg C$ não podem ser simultaneamente verdadeiros no mesmo mundo. A ordenação epistêmica contribui para escolher como tratar informações conflitantes.

---

# 10. Nossa proposta: uma estrutura de grupo

A motivação da pesquisa é substituir a estrutura algébrica do operador de atualização de CAN+ por um operador com propriedades de **grupo**.

```mermaid
flowchart LR
 M["Estrutura de CAN+\nmonóide, conforme a proposta discutida"] --> G["Novo operador\ncom estrutura de grupo"]
 G --> S["Manipulação simbólica\npor soma e inversos"]
 S --> P["Planejamento reverso\ne agendamento de intenções"]
```

A disponibilidade de elementos inversos permite raciocinar algebricamente sobre alterações nas crenças.

---

# 11. Propriedades do operador proposto

Seja $\oplus$ a operação que combina duas bases ponderadas e $e$ o elemento neutro.

| Propriedade | Expressão |
|---|---|
| Fechamento | $B_1\oplus B_2\in\mathcal B$ |
| Associatividade | $(B_1\oplus B_2)\oplus B_3=B_1\oplus(B_2\oplus B_3)$ |
| Comutatividade | $B_1\oplus B_2=B_2\oplus B_1$ |
| Neutro | $B\oplus e=B$ |
| Inverso | $B\oplus(-B)=e$ |

**Intuição do inverso:** trocar o sinal dos pesos associados às crenças ponderadas.

---

# 12. O custo da satisfatibilidade

A verificação de satisfatibilidade de **fórmulas proposicionais gerais** (SAT) é NP-completa.

Mas, para uma **conjunção de literais**, basta verificar se algum átomo aparece nas duas polaridades:

$$ F=a\land b\land\neg c\land\neg a\quad\Rightarrow\quad\text{insatisfatível}. $$

```mermaid
flowchart LR
 F["Conjunção de literais"] --> T{"Há um átomo p\ne também ¬p?"}
 T -->|Sim| N["Insatisfatível"]
 T -->|Não| S["Satisfatível"]
```

Esse teste é linear no tamanho da conjunção usando uma estrutura adequada para registrar ocorrências.

---

# 13. Preservar conjunções na atualização

A proposta considera a propriedade de que **combinar bases formadas por conjunções devolva crenças também expressas como conjunções**, sob as hipóteses estabelecidas para o operador.

Um alfabeto proposicional finito $\mathcal A$, com $n=|\mathcal A|$ átomos, admite:

$$ |W|=2^n $$

valorações completas (mundos possíveis).

**Distinção importante:** verificar *uma conjunção* pode levar $O(n)$, mas **enumerar explicitamente os $2^n$ mundos** tem custo exponencial em $n$. Qualquer afirmação de linearidade do operador completo precisa explicitar quais grandezas são consideradas entrada.

---

# 14. Próximo desafio: representação eficiente

Já sabemos explorar a estrutura especial das conjunções de literais para testar satisfatibilidade sem recorrer ao SAT geral.

```mermaid
flowchart LR
 A["Conjunções de literais"] --> B["Verificação estrutural\nde inconsistências"]
 B --> C["Como representar e\ncomparar mais rapidamente?"]
 C --> D["Dois bitmaps\npor fórmula"]
```

**Transição:** transformar presença e polaridade dos literais em operações nativas sobre bits.

---

# 15. Proposta: uma conjunção = dois bitmaps

Fixamos um alfabeto finito e um índice para cada átomo:

$$\mathcal A=\{a,b,c,d\},\quad \rho(a)=0,\ \rho(b)=1,\ \rho(c)=2,\ \rho(d)=3.$$

Representamos $F=a\land\neg b\land d$ pelo par $(P_F^+,P_F^-)$:

| Bit/átomo | $d$ (3) | $c$ (2) | $b$ (1) | $a$ (0) |
|---|:---:|:---:|:---:|:---:|
| **$P_F^+$** | **1** | 0 | 0 | **1** |
| **$P_F^-$** | 0 | 0 | **1** | 0 |

**Resultado:** $P_F^+=1001_2$ e $P_F^-=0010_2$.

Um bit 1 em $P^+$ indica ocorrência positiva; um bit 1 em $P^-$ indica ocorrência negativa. Dois bits 0 significam ausência do átomo.

---

# 16. Satisfatibilidade por uma operação bitwise

Uma conjunção é satisfatível **se, e somente se**, nenhum átomo está nos dois bitmaps:

$$\mathrm{SAT}(F)\iff (P_F^+\mathbin{\land}P_F^-)=0.$$

| Exemplo | $P^+$ | $P^-$ | $P^+\mathbin{\land}P^-$ | Resultado |
|---|:---:|:---:|:---:|---|
| $a\land\neg b\land d$ | `1001` | `0010` | `0000` | Satisfatível |
| $a\land\neg a\land c$ | `0101` | `0001` | `0001` | Insatisfatível |

**Para até 64 átomos**, se cada bitmap for um `long` em Java, a checagem usa um `AND` bit a bit e uma comparação com zero: custo constante no modelo de palavras de máquina.

---

# 17. Conjunção de fórmulas = OR entre bitmaps

Dadas duas conjunções $F$ e $G$, o resultado de $F\land G$ é:

$$P_{F\land G}^+=P_F^+\mathbin{|}P_G^+,\qquad P_{F\land G}^-=P_F^-\mathbin{|}P_G^-.$$

**Exemplo:** $F=a\land\neg b$ e $G=c\land d$.

| Fórmula | $P^+$ | $P^-$ |
|---|:---:|:---:|
| $F$ | `0001` | `0010` |
| $G$ | `1100` | `0000` |
| **$F\land G$** | **`1101`** | **`0010`** |

O resultado codifica $a\land\neg b\land c\land d$, sem precisar construir ou percorrer uma árvore sintática.

---

# 18. Satisfatibilidade de $F\land G$ sem construir a fórmula

Se $F$ e $G$ **já são satisfatíveis**, só precisamos detectar conflitos *entre* as fórmulas:

$$\mathrm{SAT}(F\land G)\iff
\Big[(P_F^+\mathbin{\land}P_G^-)\mathbin{|}(P_F^-\mathbin{\land}P_G^+)\Big]=0.$$

**Exemplo:** $F=a\land\neg b$ e $G=\neg a\land c$.

| Teste de conflito | Valor |
|---|:---:|
| $P_F^+\ \land\ P_G^-$ | `0001` |
| $P_F^-\ \land\ P_G^+$ | `0000` |
| **OR dos conflitos** | **`0001`** |

**Conclusão:** $F\land G$ é insatisfatível porque $a$ e $\neg a$ aparecem juntos. Se a satisfatibilidade individual não for conhecida, também é necessário testar conflitos internos de $F$ e $G$.

---

# 19. Implementação e contribuição esperada

```java
record Conjunction(long positive, long negative) {
    boolean isSatisfiable() {
        return (positive & negative) == 0L;
    }
    boolean isCompatibleWith(Conjunction other) {
        return ((positive & other.negative)
              | (negative & other.positive)) == 0L;
    }
    Conjunction and(Conjunction other) {
        return new Conjunction(
            positive | other.positive,
            negative | other.negative);
    }
}
```

**Contribuição computacional:** uma representação compacta, com operações de satisfatibilidade e composição executadas por instruções bitwise quando o alfabeto cabe em uma palavra.

**Escalabilidade:** para mais de 64 átomos, usar vetores de palavras ou `BitSet`; o custo cresce com o número de palavras, $O(\lceil n/w\rceil)$. A representação por bitmaps acelera as operações elementares, mas **não elimina automaticamente o custo exponencial de enumerar mundos possíveis**.

