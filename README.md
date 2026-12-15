# Coursework — Algorithms and Data Structures I (2026.2)

Complete implementation of **12 data structures and sorting algorithms** applied to **24 real-world scenarios**, following the assignment by **Prof. Hilson Silva** (iCEV Institute of Higher Education, Software Engineering, ADELLE and SNYDER sections).

## Team

**Course and term:** Software Engineering, **second semester (2026.2)**, section **SNYDER**.

- **Cássio Filipe Meireles De Carvalho Braga** — 6 categories / 12 applications in **Java** (`java(Cássio)/`)
- **Lukas Souza Melo** — 6 categories / 12 applications in **C** (`c(Lukas)/`)

---

## All 12 categories and 24 scenarios

| # | Category | Scenario | Language | Path / Main class |
|---|---|---|---|---|
| 1 | **Queue** | Medical clinic intake system (15 patients) | Java | `fila.Clinica` (`java(Cássio)/fila/Clinica.java`) |
| 2 | **Queue** | Print queue for a computer lab (12 jobs, with cancellation of the last job) | Java | `fila.FilaImpressao` (`java(Cássio)/fila/FilaImpressao.java`) |
| 3 | **Stack** | Undo/redo in a text editor (12 actions) | C | `c(Lukas)/Pilha/Sistema de Undo.c` |
| 4 | **Stack** | Validate expressions containing parentheses, brackets, and braces and report the error position | C | `c(Lukas)/Pilha/Verificação de Sistemas.c` |
| 5 | **Linked List** | Music playlist management (12 songs) | C | `c(Lukas)/Lista_Encadeada/playlist.c` |
| 6 | **Linked List** | Small-store inventory management (seven-day simulation) | C | `c(Lukas)/Lista_Encadeada/estoque.c` |
| 7 | **BST** | Student registration and lookup by enrollment number (20 students) | Java | `bst.CadastroAlunos` (`java(Cássio)/bst/CadastroAlunos.java`) |
| 8 | **BST** | Product name autocomplete (30 products) | Java | `bst.AutocompleteProdutos` (`java(Cássio)/bst/AutocompleteProdutos.java`) |
| 9 | **AVL** | Brazilian taxpayer ID (CPF) index for an HR system (25 employees) | Java | `avl.IndiceCpf` (`java(Cássio)/avl/IndiceCpf.java`) |
| 10 | **AVL** | Online game leaderboard (30 players, plus Top-K) | Java | `avl.RankingJogadores` (`java(Cássio)/avl/RankingJogadores.java`) |
| 11 | **Graph** | Delivery routing (adjacency list and Dijkstra's algorithm, 10 neighborhoods and one distribution center) | C | `c(Lukas)/Grafo/Entregas.c` |
| 12 | **Graph** | Social network of friendships (15 users, with BFS for degrees of separation) | C | `c(Lukas)/Grafo/rede_social.c` |
| 13 | **Hash Table** | User registration and quick login (20 users, with password hashes) | C | `c(Lukas)/Tabela_Hash/login.c` |
| 14 | **Hash Table** | Word frequencies in an excerpt of *Dom Casmurro* (89 words, 69 unique) | C | `c(Lukas)/Tabela_Hash/frequencia.c` |
| 15 | **Bubble Sort** | Sort grades for a small class (20 students, plus statistics) | Java | `bubblesort.NotasTurma` (`java(Cássio)/bubblesort/NotasTurma.java`) |
| 16 | **Bubble Sort** | Sort products by price for a small storefront (15 products) | Java | `bubblesort.ProdutosPreco` (`java(Cássio)/bubblesort/ProdutosPreco.java`) |
| 17 | **Selection Sort** | Rank candidates in a hiring exercise (20 participants, top five) | C | `c(Lukas)/Selection_Sort/processo_seletivo.c` |
| 18 | **Selection Sort** | Prioritize tasks from 1 to 5 (14 tasks) | C | `c(Lukas)/Selection_Sort/tarefas.c` |
| 19 | **Insertion Sort** | Insert new cards into a sorted collection (13 cards) | Java | `insertionsort.JogoCartas` (`java(Cássio)/insertionsort/JogoCartas.java`) |
| 20 | **Insertion Sort** | Update the monthly seller rankings (10 sellers, seven updates) | Java | `insertionsort.RankingVendedores` (`java(Cássio)/insertionsort/RankingVendedores.java`) |
| 21 | **Merge Sort** | Sort a bank transaction history (50 transactions) | Java | `mergesort.TransacoesBancarias` (`java(Cássio)/mergesort/TransacoesBancarias.java`) |
| 22 | **Merge Sort** | Merge two sorted contact lists (20 and 20 entries, 30 unique) | Java | `mergesort.MesclagemContatos` (`java(Cássio)/mergesort/MesclagemContatos.java`) |
| 23 | **Quick Sort** | E-commerce catalog (100 products, comparing median-of-three and merge sort) | C | `c(Lukas)/Quick_Sort/ecommerce.c` |
| 24 | **Quick Sort** | Rank sports competition results (Lomuto partition, 30 athletes, top three) | C | `c(Lukas)/Quick_Sort/competicao.c` |

---

## Directory layout

```text
trabalho-aed1/
├── java(Cássio)/               # 6 categories and 12 Java applications, plus 7 test suites (107 cases)
│   ├── apoio/                  # Input, validation, reproducible data, and test runner
│   ├── fila/                   # Scenarios 1 and 2 (circular queues for a clinic and a print lab)
│   ├── bst/                    # Scenarios 7 and 8 (BST, student registry and autocomplete)
│   ├── avl/                    # Scenarios 9 and 10 (AVL, taxpayer ID index and game leaderboard)
│   ├── bubblesort/             # Scenarios 15 and 16 (bubble sort, grades and storefront)
│   ├── insertionsort/          # Scenarios 19 and 20 (insertion sort, cards and sellers)
│   └── mergesort/              # Scenarios 21 and 22 (merge sort, transactions and merged contacts)
├── c(Lukas)/                   # 6 categories and 12 C applications with full simulations
│   ├── Pilha/                  # Scenarios 3 and 4 in C (undo system and expression validation)
│   ├── Lista_Encadeada/        # Scenarios 5 and 6 in C (playlist and inventory management)
│   ├── Grafo/                  # Scenarios 11 and 12 in C (Dijkstra for deliveries and BFS for a social network)
│   ├── Tabela_Hash/            # Scenarios 13 and 14 in C (quick login and word frequencies)
│   ├── Selection_Sort/         # Scenarios 17 and 18 in C (candidate selection and task priorities)
│   └── Quick_Sort/             # Scenarios 23 and 24 in C (100-item e-commerce catalog and sports competition)
├── relatorio/
│   └── MODELO_RELATORIO.md     # Full technical report (24 scenarios)
├── CHECKLIST.md                # Consolidated project checklist
└── verificar.sh                # Script that builds and runs the 107 Java tests
```

---

## Build and run

### 1. Java (scenarios 1, 2, 7, 8, 9, 10, 15, 16, 19, 20, 21, and 22)

Requires **JDK 17 or later**.

To build and run all 7 automated test suites (**107 passed, 0 pending, 0 failed**):

```bash
bash verificar.sh
```

To build manually and run any of the 12 interactive applications:

```bash
mkdir -p out
find 'java(Cássio)' -name '*.java' -print0 | xargs -0 javac -encoding UTF-8 --release 17 -Xlint:all -d out
java -cp out fila.Clinica
```

| Java test suite | Passing cases (November 8, 2026) |
|---|---:|
| `apoio.TesteApoio` | 21 OK |
| `fila.TesteFila` | 16 OK |
| `bubblesort.TesteBubbleSort` | 13 OK |
| `insertionsort.TesteInsertionSort` | 12 OK |
| `bst.TesteBST` | 14 OK |
| `mergesort.TesteMergeSort` | 16 OK |
| `avl.TesteAVL` | 15 OK |
| **Total** | **107 passed (0 pending, 0 failed)** |

### 2. C (scenarios 3, 4, 5, 6, 11, 12, 13, 14, 17, 18, 23, and 24)

Requires a **C11 compiler (GCC or Clang)**. Each program has an interactive menu and a dedicated option for the **full simulation required by the assignment**.

To build all 12 programs without warnings and run all 12 simulations and the audit regression checks, use **Node.js 18+** and a C11 compiler:

```bash
node verificar-c.mjs
# Use another compiler (the script appends "cc" when using Zig):
node verificar-c.mjs --cc clang
node verificar-c.mjs --cc /caminho/para/zig
```

The verification uses a temporary directory and returns a nonzero exit code on failure. The word-count test covers Portuguese accents in UTF-8, letter case, punctuation, long words and lines, and hash distribution. Other tests cover distances above `INT_MAX` and rejection of `NaN` and infinity. Node.js is only needed for verification.

Build and run programs individually:

```bash
gcc -std=c11 -Wall -Wextra -pedantic "c(Lukas)/Pilha/Sistema de Undo.c" -o undo && ./undo
gcc -std=c11 -Wall -Wextra -pedantic "c(Lukas)/Pilha/Verificação de Sistemas.c" -o expressoes && ./expressoes
gcc -std=c11 -Wall -Wextra -pedantic "c(Lukas)/Lista_Encadeada/playlist.c" -o playlist && ./playlist
gcc -std=c11 -Wall -Wextra -pedantic "c(Lukas)/Lista_Encadeada/estoque.c" -o estoque && ./estoque
gcc -std=c11 -Wall -Wextra -pedantic "c(Lukas)/Grafo/Entregas.c" -o entregas && ./entregas
gcc -std=c11 -Wall -Wextra -pedantic "c(Lukas)/Grafo/rede_social.c" -o rede_social && ./rede_social
gcc -std=c11 -Wall -Wextra -pedantic "c(Lukas)/Tabela_Hash/login.c" -o login && ./login
gcc -std=c11 -Wall -Wextra -pedantic "c(Lukas)/Tabela_Hash/frequencia.c" -o frequencia && ./frequencia
gcc -std=c11 -Wall -Wextra -pedantic "c(Lukas)/Selection_Sort/processo_seletivo.c" -o seletivo && ./seletivo
gcc -std=c11 -Wall -Wextra -pedantic "c(Lukas)/Selection_Sort/tarefas.c" -o tarefas && ./tarefas
gcc -std=c11 -Wall -Wextra -pedantic "c(Lukas)/Quick_Sort/ecommerce.c" -o ecommerce && ./ecommerce
gcc -std=c11 -Wall -Wextra -pedantic "c(Lukas)/Quick_Sort/competicao.c" -o competicao && ./competicao
```

---

## Technical report

The full technical report in [`relatorio/MODELO_RELATORIO.md`](relatorio/MODELO_RELATORIO.md) covers all **12 categories and 24 scenarios**, including design rationale, implementation details, time and space complexity, sample inputs and outputs, challenges, and conclusions. The final DOCX and PDF versions are in the repository root.

Scenario 14 uses the opening paragraph of **Machado de Assis's *Dom Casmurro*, chapter I (1899)**, verified against [Wikisource](https://pt.wikisource.org/wiki/Dom_Casmurro/I), with the original spelling preserved. Normalization accepts ASCII and precomposed Latin letters, including Portuguese accents in UTF-8. It converts letters to lowercase and splits words at punctuation, hyphens, or spaces. The simulation yields **89 words, 69 unique**. Ties in the word rankings are broken by UTF-8 byte order.

The completed original form is in [`FICHA_OBRIGATORIA_PREENCHIDA.pdf`](FICHA_OBRIGATORIA_PREENCHIDA.pdf). The original assignment brief is preserved. To submit the coursework, upload the source code, final report, and form through **iCEV Digital**. The verification scripts do not submit anything to the portal.
