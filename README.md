# my-site
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>التبرع</title>

<style>
body {
  margin: 0;
  background: linear-gradient(to bottom right, #064e3b, #022c22);
  font-family: Arial;
  text-align: center;
  color: white;
}

.container {
  margin-top: 80px;
  background: rgba(0,0,0,0.4);
  padding: 25px;
  width: 300px;
  margin-left: auto;
  margin-right: auto;
  border-radius: 15px;
  box-shadow: 0 0 15px #10b981;
}

h1 {
  color: #34d399;
}

input {
  width: 90%;
  padding: 10px;
  margin: 10px 0;
  border-radius: 8px;
  border: none;
}

button {
  width: 100%;
  padding: 12px;
  background: #10b981;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

button:hover {
  background: #059669;
}

#message {
  margin-top: 15px;
  color: #6ee7b7;
  font-weight: bold;
}
</style>
</head>

<body>

<div class="container">
  <h1>💚 تبرع الآن</h1>

  <input type="text" id="name" placeholder="اسمك">
  <input type="number" id="amount" placeholder="المبلغ">

  <button onclick="donate()">تبرع</button>

  <p id="message"></p>
</div>

<script>
function donate() {
  let name = document.getElementById("name").value;
  let amount = document.getElementById("amount").value;

  if(!name || !amount) {
    document.getElementById("message").innerText = "رجاءً املأ البيانات";
    return;
  }

  document.getElementById("message").innerText =
    "شكراً " + name + " على تبرعك بـ " + amount + " ❤️";
}
</script>

</body>
</html>
