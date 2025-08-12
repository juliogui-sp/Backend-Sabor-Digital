# Sabor Digital

Este projeto foi desenvolvido como parte de um **projeto acadêmico** para avaliação na disciplina de **Desenvolvimento Full Stack** do curso de **Análise e Desenvolvimento de Sistemas**, em setembro de 2024.

O sistema consiste em uma aplicação **Spring Boot** que gerencia pedidos e itens de um cardápio digital, permitindo que usuários façam pedidos e que o restaurante acompanhe e atualize o status em tempo real.

---

## 🚀 Funcionalidades

- Cadastro, listagem, atualização e exclusão de **categorias** de produtos.
- Cadastro e gerenciamento de **pratos** (dishes) com imagem, descrição e preço.
- Registro e acompanhamento de **pedidos** (orders) com atualização de status.
- Serviço para **upload e download de imagens** de pratos.
- Configuração de **CORS** para integração com frontend (Angular).

---

## 🛠 Tecnologias Utilizadas

- **Java 17**
- **Spring Boot**
- **Spring Data JPA**
- **H2 Database** (banco em memória)
- **Maven**
- **RESTful API**

---

## 📂 Estrutura do Projeto

```
src/
 └── main/
     └── java/
         └── org/
             └── educadventista/
                 └── Sabor/
                     ├── config/        # Configurações globais (CORS)
                     ├── controller/    # Endpoints REST (Categoria, Dish, Order, etc.)
                     ├── dto/           # Objetos de transferência de dados
                     ├── model/         # Entidades JPA
                     ├── repository/    # Interfaces de persistência
                     └── service/       # Regras de negócio
```

---

## 📌 Endpoints Disponíveis

### CategoriaController
- **@GetMapping("/{id}")** → `ResponseEntity<Categoria> buscarPorId`
- **@PutMapping("/{id}")** → `ResponseEntity<Categoria> atualizar`
- **@DeleteMapping("/{id}")** → `ResponseEntity<Void> deletar`

### DishController
- **@GetMapping** → `List<Dish> getAllDishes`
- **@GetMapping("/{id}")** → `Dish getDishById`
- **@PostMapping** → `Dish createDish`
- **@PutMapping("/{id}")** → `ResponseEntity<Dish> updateDish`
- **@DeleteMapping("/{id}")** → `ResponseEntity<Void> deleteDish`

### OrderController
- **@GetMapping** → `List<Order> getAllOrders`
- **@GetMapping("/{id}")** → `Order getOrderById`
- **@GetMapping("/status/{status}")** → `List<Order> getOrdersByStatus`
- **@PostMapping** → `Order createOrder`
- **@PutMapping("/{id}")** → `Order updateOrder`
- **@DeleteMapping("/{id}")** → `ResponseEntity<Void> deleteOrder`

### OrderStatusController

### TimerController
- **@PostMapping("/{id}/start-timer")** → `String startTimer`
- **@GetMapping("/{id}/time-left")** → `long getTimeLeft`


---

## ▶ Como Executar o Projeto

1. **Pré-requisitos**
   - Java 17 instalado
   - Maven instalado

2. **Clonar o repositório**
   ```bash
   git clone https://github.com/julio-gui/Backend-Sabor-Digital.git
   ```

3. **Entrar na pasta do projeto**
   ```bash
   cd nome-da-pasta
   ```

4. **Rodar a aplicação**
   ```bash
   mvn spring-boot:run
   ```

5. A API estará disponível em:
   ```
   http://localhost:8080
   ```

---

## 📜 Licença
Projeto acadêmico - uso para fins de aprendizado.

---

## 👤 Autor
**Julio Guilherme do Nascimento Batista**
