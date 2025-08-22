# r12-instagram
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Painel R-12 Instagram</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="container">
  <h1>Painel Clone Instagram - R12</h1>
  <form id="loginForm">
    <input type="text" placeholder="Usuário Instagram" name="username" required>
    <input type="password" placeholder="Senha" name="password" name="password" required>
    <button type="submit">Entrar</button>
  </form>
  <p id="status"></p>
</div>
<script src="script.js"></script>
</body>
</html>

body{
  font-family: 'Courier New', monospace;
  background-color: #111;
  color: #0f0;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  margin: 0;
}
.container{
  background-color: #000;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 0 15px #0f0;
  text-align: center;
}
input{
  width: 80%;
  padding: 10px;
  margin: 10px 0;
  border: 1px solid #0f0;
  background-color: #111;
  color: #0f0;
  border-radius: 5px;
}
button{
  padding: 10px 20px;
  background-color: #0f0;
  border: none;
  color: #000;
  font-weight: bold;
  cursor: pointer;
  border-radius: 5px;
}
button:hover{
  background-color: #0a0;
}

const form = document.getElementById('loginForm');
const status = document.getElementById('status');

form.addEventListener('submit', function(e){
  e.preventDefault();
  const username = form.username.value;
  const password = form.password.value;
  status.innerText = `Bem-vindo, ${username}! Conectando...`;
  setTimeout(() => {
    status.innerText = 'Painel carregado com sucesso!';
  }, 2000);
});
