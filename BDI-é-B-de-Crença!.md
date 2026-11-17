---
marp: true
theme: default
paginate: true
math: mathjax
---

# 1. BDI é B de crença!

**Das bases de crença para os operadores de revisão**

Charles A. N. Costa · Doutorado · PPGI/CIC · UnB

Orientadora: Prof. Dr. Célia Ghedini Ralha

**Base formal:** Agentes BDI, Lógica Proposicional, Lógica Modal

**Ferramenta:** AgentSpeak/Jason

---

# 2. Plano

**Objetivo**: Explicar o que é revisão de crenças e porque ela é necessária.

**Pré-requisitos**: 
* O que é um agente BDI
* noções de lógica proposicional
* noções de programação com AgentSpeak/Jason.

**Take-outs**:
* Saber diferenciar crença de conhecimento;
* Saber o que é uma base de crenças;
* Saber o que é um operador de revisão de crenças.

---

# 3. O paradigma dos Agentes BDI

* BDI vem de *B*elief, *D*esire e *I*ntention.
* Baseado na proposta de Bratman de raciocínio prático.
* **Crenças** descrevem o que o agente considera possível ($\neq$ verdadeiro!); 
* **desejos** são estados que ele gostaria de alcançar; 
* **intenções** são objetivos aos quais ele se comprometeu após deliberar.
* Paradigma: Programação Orientada a Agentes (AOP).
* Execução baseada em um ciclo de deliberação que coordena a interação entre o agente e seu ambiente.

---

# 4. O ciclo de deliberação de um agente BDI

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
    P --> BRF --> B
    B --> O --> D
    B --> F
    B --> BRF
    D --> F --> I
    I --> PS --> EX
    EX -->|ações| ENV
    B -. contexto .-> PS
```
*Diagrama adaptado da figura “A Schematic Model of a BDI agent”, em Hexmoor, Venkata e Hayes, “Modelling social norms in multiagent systems”,* Journal of Experimental & Theoretical Artificial Intelligence *18(1), 2006. DOI: 10.1080/09528130500466783.*

---

# 5. Por que precisamos de uma plataforma para agentes BDI?

O modelo BDI descreve **como um agente delibera** usando crenças, desejos e intenções, mas não determina, por si só, como construir e executar esses agentes em software.

Uma plataforma de programação BDI é importante porque transforma esses conceitos em mecanismos executáveis:

- **Base de crenças** para consultar e atualizar informações;
- **Metas e eventos** para orientar o ciclo de raciocínio;
- **Planos** para associar condições à execução de ações;
- **Interpretador** para selecionar e executar os planos.

**É nesse contexto que surge o Jason:** uma plataforma de implementação de agentes em AgentSpeak, amplamente utilizada em pesquisa e ensino de sistemas multiagentes.

---

# 6. Programando agentes: AgentSpeak e Jason

O agente interage com o ambiente por meio da execução de planos. Um plano tem **evento de disparo**, **contexto** (condição sobre as crenças) e **corpo** (ações).

```text
// Crenças iniciais
hoje_e_quarta_feira.

// Objetivos iniciais
!caminhar.

// Planos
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

# 7. Bases de crença e a incerteza por ausência da informação

Uma base de crenças armazena literais: fórmulas atômicas formadas por um símbolo ou sua negação ($A \mid \neg A$).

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

**Pergunta:** A ausência de `C` justifica concluir que não está chovendo?

---

# 8. Dois mundos possíveis

Saber apenas que é quarta-feira não informa se chove ou não.

```mermaid
flowchart TD
 S["Estado atual\nB = {Q}"] --> W1["Mundo w₁\nQ ∧ ¬C\nquarta-feira, sem chuva"]
 S --> W2["Mundo w₂\nQ ∧ C\nquarta-feira, com chuva"]
```

Na interpretação modal, na modalidade de crença, aquilo em que o agente acredita deve ser verdadeiro em **todos os mundos acessíveis**. Aqui, apenas $Q$ é verdadeiro nos dois.

# 9. De conjuntos de literais a conjunções

Sobre o alfabeto $At=\{Q,C\}$, cada **mundo possível completo** determina o valor de verdade de todos os átomos e pode ser descrito por um conjunto consistente de literais.

| Mundo | Conjunto de literais | Conjunção equivalente |
|---|---|---|
| $w_1$ | { $ Q,\neg C $ } | $Q \land \neg C$ |
| $w_2$ | { $Q, C$ } | $Q \land C$ |
| $w_3$ | { $ \neg Q, C$ } | $ \neg Q\land C$ |
| $w_4$ | { $ \neg Q, \neg C$ } | $ \neg Q \land \neg C$ |

A interpretação é a mesma: os literais do conjunto devem ser verdadeiros **simultaneamente**, por isso os conectamos por $\land$.

$$
w_1 \models Q \land \neg C
$$

Já a descrição parcial $\{Q\}$ corresponde à fórmula $Q$ e **não identifica um único mundo completo**: seus modelos incluem tanto $w_1$ quanto $w_2$.

**Assim, uma conjunção de literais pode representar um mundo completo ou um conjunto de mundos compatíveis**, dependendo de quais átomos nela aparecem.

---

# 10. Da base de crenças ao estado epistêmico

* Um estado epistêmico é o conjunto de todos os mundos que o agente acredita serem possíveis, dada uma determinada situação.

```mermaid
flowchart LR
    %% Mundo real fora do conjunto de crença (quebra a reflexividade global)
    W0(("<b>Q</b>\n Mundo atual?"))

    subgraph Crença ["Estado epistêmico (KD45)"]
        direction TB
        W1(("<b>w₁</b>: Q ∧ ¬C<br/>"))
        W2(("<b>w₂</b>: Q ∧ C<br/>"))

        %% Sub-rede euclidiana/transitiva (reflexiva apenas internamente)
        W1 <--> W2
        W1 --> W1
        W2 --> W2
    end

    %% Setas partindo do mundo real (sem retorno para W0)
    W0 --> W1
    W0 --> W2
```
---

# 11. Bases de crenças podem ser inconsistentes?

```text
// Crenças iniciais
hoje_e_quarta_feira.

// Objetivos iniciais
!caminhar.

// Planos
+!caminhar : ~chuva <-
    .print("Vou caminhar!");
    +~hoje_e_quarta_feira.
```

* Depois da execução do plano, a base de crenças irá conter tanto *hoje_e_quarta_feira* quanto *~hoje_e_quarta_feira*, podendo tornar o comportamento do agente ambíguo.
* ***Jason não implementa implicação lógica!*** 

---
# 12. E se o agente implementasse implicação lógica?

* Nesse caso, um contexto seria válido se fosse uma implicação da base de crenças.
  * Ex.: $B = {A, ~B}$, temos $A \land ~B \implies A$.
* Se inconsistente, toda a linguagem seria implicada pela base
  * Ex.: $B = \{A, \neg A\}$, temos $A \land \neg A = \bot \implies \mathcal{L}$. 
  * Princípio da explosão: Sob uma base inconsistente, qualquer proposição pode ser deduzida ou provada verdadeira!

* Jason, como outras linguagens, ***contorna*** o problema!
---

# 13. Gerenciamento manual de crenças

```text
// Crenças iniciais
hoje_e_quarta_feira.

// Objetivos iniciais
!caminhar.

// Planos
+!caminhar : ~chuva <-
    .print("Vou caminhar!");
    -hoje_e_quarta_feira;
    +~hoje_e_quarta_feira.
```

* O programador Jason deve gerenciar suas crenças com cuidado, e pensar bem ao projetar os contextos dos planos!
* ***Tem um jeito melhor?***

---

# 14. Revisão de crenças

* A teoria da mudança de crenças (Belief change theory) estuda formas racionais de atualizar uma base de crenças, tendo como base algum critério para resolver dilemas.

* Input: Nova informação confrontada com a base de crenças.

* Operações de mudança de crença:
  * Expansão: Consiste em simplesmente adicionar o input, sem se preocupar com a consistência.
  * Contração: Consiste em eliminar uma crença e todas as outras que permitam deduzi-la, para restaurar a consistência perdida.
  * Revisão: Consiste em adicionar o input e remover o mínimo possível de crenças para evitar contradições.
    * Há uma relação entre Expansão + Contração e Revisão.

* Existem outros: Consolidação, Fusão, Revisão iterada, Revisão não priorizada, etc.

* Postulados AGM (Alchourrón, Gärdenfors, Makinson) definem os requisitos que alguns operadores de mudança de crenças devem ter, seguindo alguns critérios.
  * Primazia da nova informação.
  * Mudança mínima.

---

# 15. Revisão de crenças em AgentSpeak/Jason

* Tem-se proposto a inclusão de um operador de revisão de crenças no Jason, mas até agora não foi incluído.

  * Alechina, Natasha, et al. "Belief revision for AgentSpeak agents." Proceedings of the fifth international joint conference on Autonomous agents and multiagent systems. 2006.

  * Alechina, Natasha, et al. "Automating belief revision for AgentSpeak." International Workshop on Declarative Agent Languages and Technologies. Berlin, Heidelberg: Springer Berlin Heidelberg, 2006.

  * Jensen, Andreas Schmidt, and Jørgen Villadsen. "Plan-belief revision in Jason." International Conference on Agents and Artificial Intelligence. Vol. 2. SciTePress, 2015.

  * El Zein, Dima, and Célia da Costa Pereira. "Graded belief revision for Jason: A rule-based approach." 2020 IEEE/WIC/ACM International Joint Conference on Web Intelligence and Intelligent Agent Technology (WI-IAT). IEEE, 2020.

---

# 16. Conclusão

* Diferença entre crença e conhecimento.
* Bases de crença em AgentSpeak\Jason.
* Bases de crença inconsistentes.
* Entendemos porque alguns pesquisadores se interessam pela teoria da revisão de crença.
