<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lista de Amigos</title>
</head>
<body>
  <h1>Gerenciador de Amigos</h1>

  <input type="text" id="nomeAmigo" placeholder="Digite o nome do amigo">
  <button onclick="adicionarAmigo()">Adicionar Amigo</button>
  <button onclick="sortearAmigo()">Sortear Amigo</button>

  <h2>Lista de Amigos:</h2>
  <ul id="listaAmigos"></ul>

  <h2>Amigo Sorteado:</h2>
  <p id="resultado"></p>

  <script>
    // 1️⃣ Declaração do array
    let amigos = [];

    // 2️⃣ Função para adicionar amigos
    function adicionarAmigo() {
      const input = document.getElementById("nomeAmigo");
      const nome = input.value.trim(); // remove espaços extras

      // Validação
      if (nome === "") {
        alert("Por favor, insira um nome.");
        return;
      }

      // Adiciona ao array
      amigos.push(nome);

      // Limpa o campo
      input.value = "";

      // Atualiza a lista
      atualizarLista();
    }

    // 3️⃣ Função para atualizar a lista na tela
    function atualizarLista() {
      const lista = document.getElementById("listaAmigos");
      lista.innerHTML = ""; // limpa lista

      for (let i = 0; i < amigos.length; i++) {
        const li = document.createElement("li");
        li.textContent = amigos[i];
        lista.appendChild(li);
      }
    }

    // 4️⃣ Função para sortear um amigo aleatoriamente
    function sortearAmigo() {
      const resultado = document.getElementById("resultado");

      if (amigos.length === 0) {
        alert("Não há amigos para sortear.");
        return;
      }

      const indiceAleatorio = Math.floor(Math.random() * amigos.length);
      const amigoSorteado = amigos[indiceAleatorio];

      resultado.innerHTML = amigoSorteado;
    }
  </script>
</body>
</html>
