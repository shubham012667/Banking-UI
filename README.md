<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Banking UI</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f0f0f0;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }

    .container {
      text-align: center;
      background-color: #fff;
      padding: 20px 30px;
      border-radius: 10px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
      width: 90%;
      max-width: 400px;
    }

    h1 {
      color: #2c3e50;
      margin-bottom: 20px;
    }

    .balance {
      font-size: 22px;
      margin-bottom: 25px;
      color: #34495e;
    }

    .buttons button {
      margin: 10px;
      padding: 12px 24px;
      font-size: 16px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      background-color: #3498db;
      color: white;
      transition: background-color 0.3s ease;
    }

    .buttons button:hover {
      background-color: #2980b9;
    }

    .buttons button:active {
      background-color: #1f6391;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Banking Interface</h1>
    <div class="balance">Balance: <span id="balance">$1000</span></div>
    <div class="buttons">
      <button onclick="deposit()">Deposit</button>
      <button onclick="withdraw()">Withdraw</button>
    </div>
  </div>

  <script>
    let balance = 1000; // Initial balance

    function updateBalance(amount) {
      balance += amount;
      document.getElementById('balance').textContent = `$${balance}`;
    }

    function deposit() {
      let depositAmount = parseInt(prompt('Enter deposit amount:'));
      if (!isNaN(depositAmount) && depositAmount > 0) {
        updateBalance(depositAmount);
      } else {
        alert('Please enter a valid amount.');
      }
    }

    function withdraw() {
      let withdrawAmount = parseInt(prompt('Enter withdrawal amount:'));
      if (!isNaN(withdrawAmount) && withdrawAmount > 0 && withdrawAmount <= balance) {
        updateBalance(-withdrawAmount);
      } else {
        alert('Insufficient funds or invalid amount.');
      }
    }
  </script>
</body>
</html>
