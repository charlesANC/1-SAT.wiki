---
marp: true
theme: default
paginate: true
math: mathjax
---

# Atualização de crenças sob incerteza em agentes BDI

**Da estrutura algébrica dos estados epistêmicos à representação por bitmaps**

Charles A. N. Costa · UnB

**Base formal:** Costa, Souza e Ralha, *An Algebraic Structuring of Epistemic States for BDI Agents in Uncertain Environments*, AAMAS 2026.

**Proposta computacional em investigação:** representação de conjunções de literais por dois bitmaps.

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

# 8. Estados epistêmicos e crenças ponderadas

No CAN+, um estado epistêmico associa um grau de plausibilidade a cada mundo possível:

$$\Phi:\Omega\to\mathbb{Z}_{\infty},\qquad \mathbb{Z}_{\infty}=\mathbb{Z}\cup\{-\infty,+\infty\}.$$

Uma base de crenças ponderadas é um conjunto de pares $(\varphi,m)$, com $m\in\mathbb Z$, cujas fórmulas são **mutuamente incompatíveis**: para pares distintos, $\varphi_i\land\varphi_j$ é insatisfatível.

A base induz o estado epistêmico:

$$\Phi_B(\omega)=\begin{cases}m,&\text{se }(\varphi,m)\in B\text{ e }\omega\models\varphi,\\0,&\text{caso contrário.}\end{cases}$$

**Interpretação:** valores maiores representam maior plausibilidade; o zero é o valor padrão fora das fórmulas representadas.

*Fonte: definições 2.1, 2.4 e 2.5 do artigo (AAMAS 2026).*

---

# 9. Por que revisar crenças ponderadas?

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

# 10. Nosso operador de revisão: $\oplus_s$

Sejam $A,B\in G$ duas bases de crenças ponderadas. A **definição 4.2** do artigo estabelece:

$$A\oplus_s B=A_B^+\cup A_B^-\cup B_A^-$$

$$A_B^+=\{(\alpha\land\beta,m+n)\mid(\alpha,m)\in A,\ (\beta,n)\in B\}$$

$$A_B^-=\{(\alpha\land\neg\bigvee B^*,m)\mid(\alpha,m)\in A\}$$

$$B_A^-=\{(\beta\land\neg\bigvee A^*,n)\mid(\beta,n)\in B\}$$

Aqui, $C^*=\{\varphi\mid(\varphi,k)\in C\}$: as fórmulas de $C$ sem seus pesos. Pares com fórmulas insatisfatíveis são descartados.

**Interpretação:** somar os pesos na interseção e manter os valores nas regiões exclusivas.

---

# 11. Propriedades algébricas: grupo abeliano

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

# 12. Como funciona a revisão? Diagrama de Venn

![w:680 Diagrama de Venn dos modelos de A e B](figura_venn_operador.png)

**Região comum:** $A_B^+$ recebe $m+n$. **Regiões exclusivas:** $A_B^-$ mantém $m$ e $B_A^-$ mantém $n$.

*Diagrama redesenhado a partir da figura 1 e da definição 4.2 do artigo AAMAS 2026.*

---

# 13. O custo da satisfatibilidade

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

# 14. Restringir fórmulas a conjunções

O artigo apresenta regras de simplificação para reescrever fórmulas e reduzir o uso de disjunções; isso pode facilitar verificações de satisfatibilidade (seção 4.2).

Com um alfabeto finito de $n$ átomos, há:

$$|\Omega|=2^n$$

mundos possíveis completos.

**Limite importante:** o fato de um teste de conjunção ser linear **não torna automaticamente linear** a revisão completa. Negar a disjunção de fórmulas e construir regiões exclusivas pode exigir fórmulas mais complexas ou uma decomposição em várias conjunções.

O objetivo seguinte é acelerar **testes e composições elementares** sobre conjunções, sem confundir isso com resolver toda a complexidade do operador.

---

# 15. Próximo desafio: representação eficiente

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

# 16. Proposta: uma conjunção = dois bitmaps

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

# 17. Satisfatibilidade por uma operação bitwise

Uma conjunção é satisfatível **se, e somente se**, nenhum átomo está nos dois bitmaps:

$$\mathrm{SAT}(F)\iff (P_F^+\land P_F^-)=0.$$

| Exemplo | $P^+$ | $P^-$ | $P^+\ \land\ P^-$ | Resultado |
|---|:---:|:---:|:---:|---|
| $a\land\neg b\land d$ | `1001` | `0010` | `0000` | Satisfatível |
| $a\land\neg a\land c$ | `0101` | `0001` | `0001` | Insatisfatível |

**Para até 64 átomos**, se cada bitmap for um `long` em Java, a checagem usa um `AND` bit a bit e uma comparação com zero: custo constante no modelo de palavras de máquina.

---

# 18. Conjunção de fórmulas = OR entre bitmaps

Dadas duas conjunções $F$ e $G$, o resultado de $F\land G$ é:

$$P_{F\land G}^+=P_F^+\lor P_G^+,\qquad P_{F\land G}^-=P_F^-\lor P_G^-.$$

**Exemplo:** $F=a\land\neg b$ e $G=c\land d$.

| Fórmula | $P^+$ | $P^-$ |
|---|:---:|:---:|
| $F$ | `0001` | `0010` |
| $G$ | `1100` | `0000` |
| **$F\land G$** | **`1101`** | **`0010`** |

O resultado codifica $a\land\neg b\land c\land d$, sem precisar construir ou percorrer uma árvore sintática.

---

# 19. Satisfatibilidade de $F\land G$ sem construir a fórmula

Se $F$ e $G$ **já são satisfatíveis**, só precisamos detectar conflitos *entre* as fórmulas:

$$\mathrm{SAT}(F\land G)\iff
\Big[(P_F^+\land P_G^-)\lor(P_F^-\land P_G^+)\Big]=0.$$

**Exemplo:** $F=a\land\neg b$ e $G=\neg a\land c$.

| Teste de conflito | Valor |
|---|:---:|
| $P_F^+\ \land\ P_G^-$ | `0001` |
| $P_F^-\ \land\ P_G^+$ | `0000` |
| **OR dos conflitos** | **`0001`** |

**Conclusão:** $F\land G$ é insatisfatível porque $a$ e $\neg a$ aparecem juntos. Se a satisfatibilidade individual não for conhecida, também é necessário testar conflitos internos de $F$ e $G$.

---

# 20. Implementação e contribuição esperada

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
