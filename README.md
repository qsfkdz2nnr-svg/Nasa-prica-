<!DOCTYPE html>
<html lang="sr">
<head>
  <meta charset="UTF-8">
  <title>Naša priča 💕</title>
  <script src="https://cdn.jsdelivr.net/npm/qrcode/build/qrcode.min.js"></script>
  <style>
    body { 
      font-family: "Segoe UI", Arial, sans-serif; 
      text-align: center; 
      margin-top: 50px; 
      background-color: #f9f9f9; 
    }
    h1 { color: #d63384; }
    .message { 
      margin: 20px auto; 
      padding: 20px; 
      border: 1px solid #ccc; 
      border-radius: 10px; 
      background-color: #fff; 
      width: 90%; 
      max-width: 600px; 
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }
    canvas { margin-top: 10px; }
    p { font-size: 18px; line-height: 1.4; }
  </style>
</head>
<body>
  <h1>💌 Naša priča 💌</h1>
  <div id="messages"></div>

  <script>
    const poruke = [
      "Kada si mi čestitao rođendan znala sam da je to to i da tu počinje naša priča.",
      "Osmeh koji me je kupio, duhovitost koju retko ko danas ima.",
      "Naša prva vožnja — sećam se, napolju je bilo ledeno, dvoumili smo se da li šetnja ili vožnja i odlučili smo se za vožnju. Seti se samo koliko si pričao tada 😂",
      "Ah, taj DM i Roda — da nije bilo njih, ne znam u šta bih gledala... možda bih ti olakšala taj prvi poljubac 💋",
      "Sećaš se da si mi stalno slikao jastuk pored sebe koji nije imao jastučnicu i govorio da moraš da staviš tu jastučnicu za nekoga 💕",
      "Naglo je krenulo upoznavanje roditelja i sve se zbrzalo, ali nekako sam znala i osećala da sve to tako treba da bude.",
      "Prvo 'volim te' je, naravno, izašlo iz tvojih usana 😁",
      "Kada si me pitao da li želim da živim kod tebe, unutrašnji glas je vrištao DAAA, ali sam staloženo odgovorila — pa videćemo 😅",
      "Imam u tebe ogromno poverenje, sigurnost
