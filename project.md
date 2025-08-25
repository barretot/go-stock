## 📦 **Case: Stock Alert System – Monitoramento concorrente de produtos**

### 🧠 Cenário

Você está desenvolvendo um sistema chamado **Stock Alert System**, responsável por monitorar em tempo real o nível de estoque de produtos em diferentes depósitos. O sistema deve ler uma lista de produtos, processar seus estoques de forma concorrente e emitir alertas se algum produto estiver com nível crítico.

---

### 🎯 Objetivo

Aplicar os conceitos de **concorrência e paralelismo em Go** para:

* Processar dados de diferentes produtos **simultaneamente**;
* Monitorar e exibir **alertas** para produtos com estoque baixo;
* Exibir um **ranking dos produtos mais escassos**.

---

### 🛠️ Requisitos

1. **Leitura de dados**

   * Os dados virão de um arquivo JSON com `id`, `nome`, e lista de `estoquePorDeposito`.

2. **Processamento concorrente**

   * Cada produto deve ser processado em uma **goroutine separada**.
   * A soma do estoque total do produto deve ser feita com `reps` estilo `waitgroup`.

3. **Alertas e sincronização**

   * Se o estoque total for menor que um limiar (ex: 50 unidades), exibir um alerta.
   * Utilizar `WaitGroup`, `context.WithTimeout()` e `RWMutex` para controlar concorrência e sincronização de ranking.

4. **Ranking final**

   * Após processar todos os produtos, exibir os **Top 5 com menor estoque total**.

---

### 💡 Extras (opcional)

* Adicionar `goroutine_id`, `produto_id`, `estoque_total` nos logs.
* Cancelar goroutines que demoram muito a retornar (`context timeout`).
* Persistir o ranking final em um arquivo `.json`.

---

### 📂 Exemplo de entrada (`products.json`)

```json
[
  {
    "id": "P001",
    "nome": "Teclado Mecânico",
    "estoquePorDeposito": [20, 15, 10]
  },
  {
    "id": "P002",
    "nome": "Mouse Gamer",
    "estoquePorDeposito": [30, 25, 5]
  },
  {
    "id": "P003",
    "nome": "Monitor 27\"",
    "estoquePorDeposito": [40, 10, 0]
  }
]
```

---

### 📈 Saída esperada (exemplo)

```
🟡 Produto P002 - Mouse Gamer com estoque total 60
🔴 Produto P003 - Monitor 27" com estoque crítico: 50
...

📊 Ranking - Produtos com menor estoque:
1. Monitor 27" - 50 unidades
2. Teclado Mecânico - 45 unidades
...
```