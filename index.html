<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>ドキドキ！！森町魅力再発見旅行！</title>
  <style>
    body {
      font-family: "Hiragino Kaku Gothic ProN", "Meiryo", sans-serif;
      text-align: center;
      background-color: #f0f8ff;
      background-size: cover;
      background-position: center;
      padding: 20px;
      margin: 0;
    }
    #container {
      background-color: rgba(255, 255, 255, 0.92);
      max-width: 960px;
      margin: 0 auto;
      padding: 20px;
      border-radius: 15px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.15);
    }
    h1 {
      color: #2c3e50;
      margin-bottom: 15px;
    }
    .panel {
      background: #fff;
      border: 2px solid #ddd;
      border-radius: 10px;
      padding: 15px;
      margin-bottom: 15px;
    }
    #scoreboard {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 15px;
      font-weight: bold;
    }
    .score-card {
      padding: 8px 14px;
      border-radius: 8px;
      color: #fff;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      font-size: 14px;
    }
    #board {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
      margin: 20px 0;
    }
    .square {
      width: 105px;
      height: 110px;
      border: 2px solid #333;
      border-radius: 10px;
      background-color: #fff;
      display: flex;
      flex-direction: column;
      justify-content: flex-start;
      align-items: center;
      font-size: 12px;
      font-weight: bold;
      position: relative;
      cursor: pointer;
      padding: 5px;
      box-sizing: border-box;
      transition: background-color 0.2s;
    }
    .square:hover {
      background-color: #fffacd;
    }
    .goal {
      background-color: #ffb6c1;
    }
    .omamori-sq {
      background-color: #e8f8f5;
      border-color: #1abc9c;
    }
    .branch-sq {
      background-color: #f4ecf7;
      border-color: #9b59b6;
    }
    .sq-num {
      font-size: 13px;
      margin-bottom: 2px;
    }
    .sq-text {
      font-size: 10px;
      color: #d9534f;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      width: 100%;
    }
    .sq-pt {
      font-size: 10px;
      color: #0275d8;
    }
    .players-container {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 3px;
      position: absolute;
      bottom: 4px;
      width: 100%;
      padding: 0 2px;
      box-sizing: border-box;
    }
    .player-token {
      width: 22px;
      height: 22px;
      border-radius: 50%;
      display: inline-block;
      border: 2px solid #fff;
      box-shadow: 0 2px 4px rgba(0,0,0,0.4);
      font-size: 12px;
      line-height: 18px;
      text-align: center;
      color: #fff;
      font-weight: bold;
    }
    button, select {
      font-size: 15px;
      padding: 8px 14px;
      cursor: pointer;
      border-radius: 5px;
      border: 1px solid #ccc;
      margin: 4px;
    }
    #rollBtn {
      background-color: #4CAF50;
      color: white;
      border: none;
      font-weight: bold;
      font-size: 16px;
      padding: 10px 20px;
    }
    #rollBtn:disabled {
      background-color: #ccc;
      cursor: not-allowed;
    }
    #message {
      font-size: 17px;
      margin: 15px;
      font-weight: bold;
      color: #333;
      min-height: 24px;
    }
    /* モーダルウィンドウ */
    #modal {
      display: none;
      position: fixed;
      top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(0,0,0,0.5);
      justify-content: center;
      align-items: center;
      z-index: 100;
    }
    .modal-content {
      background: white;
      padding: 20px;
      border-radius: 10px;
      width: 320px;
      text-align: left;
    }
    .modal-content input, .modal-content select {
      width: 92%;
      padding: 6px;
      margin: 5px 0 12px 0;
      box-sizing: border-box;
    }
  </style>
</head>
<body>

  <div id="container">
    <h1>🎲 ドキドキ！！森町魅力再発見旅行！ 🎲</h1>
    
    <!-- スコアボード -->
    <div id="scoreboard"></div>

    <!-- 操作パネル -->
    <div class="panel">
      <div>
        <label>プレイヤー人数: </label>
        <select id="playerCountSelect" onchange="initGame()">
          <option value="2">2人</option>
          <option value="3">3人</option>
          <option value="4" selected>4人</option>
          <option value="5">5人</option>
          <option value="6">6人</option>
          <option value="7">7人</option>
          <option value="8">8人</option>
        </select>
        <label style="margin-left: 15px;">マスの数: </label>
        <button onclick="changeBoardSize(-1)">－</button>
        <span id="totalSquaresLabel" style="font-weight:bold;">15</span>
        <button onclick="changeBoardSize(1)">＋</button>
      </div>
      <div style="margin-top: 10px;">
        <button id="rollBtn" onclick="rollDice()">🎲 サイコロを振る</button>
        <button onclick="resetGame()">🔄 リセット</button>
      </div>
    </div>

    <!-- 背景設定パネル -->
    <div class="panel" style="padding: 10px;">
      <label>🖼️ 背景画像変更: </label>
      <input type="file" id="bgImageInput" accept="image/*" onchange="changeBackground(event)">
      <button onclick="resetBackground()">背景リセット</button>
    </div>

    <div id="message">人数を選んで、サイコロを振ってスタート！</div>
    
    <!-- 盤面 -->
    <div id="board"></div>
  </div>

  <!-- マス編集モーダル -->
  <div id="modal">
    <div class="modal-content">
      <h3 id="modalTitle" style="margin-top:0;">マス編集</h3>
      <label>マスの種類:</label>
      <select id="modalType" onchange="toggleBranchInput()">
        <option value="normal">通常イベントマス</option>
        <option value="omamori">🛡️ お守り購入マス（50pt）</option>
        <option value="branch">🔀 分岐マス（ルート選択）</option>
      </select>

      <div id="branchTargetDiv" style="display:none;">
        <label>分岐先のマス番号:</label>
        <input type="number" id="modalBranchTarget" min="1" value="10">
      </div>

      <label>イベント文章:</label>
      <input type="text" id="modalText" placeholder="例: 森町の美味しい特産品をゲット！">
      <label>進む / 戻る マス数:</label>
      <input type="number" id="modalMove" value="0">
      <label>ポイント増減:</label>
      <input type="number" id="modalPoint" value="0">
      <div style="text-align: right; margin-top: 10px;">
        <button onclick="closeModal()">キャンセル</button>
        <button onclick="saveSquare()" style="background:#4CAF50; color:white; border:none;">保存</button>
      </div>
    </div>
  </div>

  <script>
    let totalSquares = 15;
    let playerCount = 4;
    let currentPlayer = 0;
    let isGameOver = false;

    const playerColors = [
      "#e74c3c", // 赤
      "#3498db", // 青
      "#2ecc71", // 緑
      "#f39c12", // 黄
      "#9b59b6", // 紫
      "#e84393", // ピンク
      "#00cec9", // 水色
      "#795548"  // 茶色
    ];
    const playerNames = [
      "赤くん", "青くん", "緑くん", "黄くん",
      "紫くん", "ピンクくん", "水色くん", "茶色くん"
    ];
    let players = [];
    let squareData = {};

    function initGame() {
      playerCount = parseInt(document.getElementById("playerCountSelect").value);
      players = [];
      for (let i = 0; i < playerCount; i++) {
        players.push({ pos: 0, points: 100, omamori: 0, name: playerNames[i] });
      }
      currentPlayer = 0;
      isGameOver = false;
      document.getElementById("rollBtn").disabled = false;
      renderScoreboard();
      renderBoard();
      document.getElementById("message").innerText = `${players[currentPlayer].name} の番です。「サイコロを振る」を押してください。`;
    }

    function changeBoardSize(diff) {
      totalSquares += diff;
      if (totalSquares < 5) totalSquares = 5;
      if (totalSquares > 40) totalSquares = 40;
      document.getElementById("totalSquaresLabel").innerText = totalSquares;
      players.forEach(p => { if (p.pos >= totalSquares) p.pos = totalSquares - 1; });
      renderBoard();
    }

    function renderScoreboard() {
      const sb = document.getElementById("scoreboard");
      sb.innerHTML = "";
      players.forEach((p, idx) => {
        const card = document.createElement("div");
        card.className = "score-card";
        card.style.backgroundColor = playerColors[idx];
        card.innerHTML = `${p.name}: ${p.points}pt (🛡️×${p.omamori})`;
        if (idx === currentPlayer) card.style.border = "3px solid #222";
        sb.appendChild(card);
      });
    }

    function renderBoard() {
      const board = document.getElementById("board");
      board.innerHTML = "";

      for (let i = 0; i < totalSquares; i++) {
        const sq = document.createElement("div");
        sq.className = "square";
        if (i === totalSquares - 1) sq.classList.add("goal");
        if (squareData[i]?.type === "omamori") sq.classList.add("omamori-sq");
        if (squareData[i]?.type === "branch") sq.classList.add("branch-sq");

        sq.onclick = () => openModal(i);

        let html = `<div class="sq-num">${i === 0 ? 'スタート' : (i === totalSquares - 1 ? 'ゴール' : i)}</div>`;
        
        if (squareData[i]) {
          if (squareData[i].type === "omamori") {
            html += `<div class="sq-text" style="color:#16a085;">🛡️お守り屋</div>`;
          } else if (squareData[i].type === "branch") {
            html += `<div class="sq-text" style="color:#8e44ad;">🔀分岐→${squareData[i].branchTarget}</div>`;
          } else {
            if (squareData[i].text) html += `<div class="sq-text">${squareData[i].text}</div>`;
            if (squareData[i].point) html += `<div class="sq-pt">${squareData[i].point > 0 ? '+' + squareData[i].point : squareData[i].point}pt</div>`;
          }
        }

        sq.innerHTML = html;

        const pContainer = document.createElement("div");
        pContainer.className = "players-container";
        players.forEach((p, pIdx) => {
          if (p.pos === i) {
            const token = document.createElement("div");
            token.className = "player-token";
            token.style.backgroundColor = playerColors[pIdx];
            token.innerText = pIdx + 1;
            pContainer.appendChild(token);
          }
        });
        sq.appendChild(pContainer);
        board.appendChild(sq);
      }
    }

    let editingSquare = null;
    function toggleBranchInput() {
      const type = document.getElementById("modalType").value;
      document.getElementById("branchTargetDiv").style.display = (type === "branch") ? "block" : "none";
    }

    function openModal(index) {
      if (index === 0 || index === totalSquares - 1) return;
      editingSquare = index;
      document.getElementById("modalTitle").innerText = `${index}番マスの編集`;
      document.getElementById("modalType").value = squareData[index]?.type || "normal";
      document.getElementById("modalBranchTarget").value = squareData[index]?.branchTarget || Math.min(index + 3, totalSquares - 1);
      document.getElementById("modalText").value = squareData[index]?.text || "";
      document.getElementById("modalMove").value = squareData[index]?.move || 0;
      document.getElementById("modalPoint").value = squareData[index]?.point || 0;
      toggleBranchInput();
      document.getElementById("modal").style.display = "flex";
    }

    function closeModal() {
      document.getElementById("modal").style.display = "none";
    }

    function saveSquare() {
      if (editingSquare !== null) {
        let target = parseInt(document.getElementById("modalBranchTarget").value) || 1;
        if (target < 0) target = 0;
        if (target >= totalSquares) target = totalSquares - 1;

        squareData[editingSquare] = {
          type: document.getElementById("modalType").value,
          branchTarget: target,
          text: document.getElementById("modalText").value,
          move: parseInt(document.getElementById("modalMove").value) || 0,
          point: parseInt(document.getElementById("modalPoint").value) || 0
        };
        renderBoard();
      }
      closeModal();
    }

    function rollDice() {
      if (isGameOver) return;

      const dice = Math.floor(Math.random() * 6) + 1;
      let p = players[currentPlayer];
      p.pos += dice;
      let msg = `${p.name}の番：サイコロは「${dice}」！ `;

      if (p.pos >= totalSquares - 1) {
        p.pos = totalSquares - 1;
        msg += `🎉 ${p.name} がゴールしました！ 🎉`;
        isGameOver = true;
        document.getElementById("rollBtn").disabled = true;
      } else if (squareData[p.pos]) {
        const ev = squareData[p.pos];

        if (ev.type === "omamori") {
          msg += `【お守り屋に到着！】 `;
          if (p.points >= 50) {
            if (confirm(`${p.name}さん：50ptでお守り（ピンチ回避アイテム）を購入しますか？`)) {
              p.points -= 50;
              p.omamori += 1;
              msg += `🛡️ お守りを購入しました！(-50pt) `;
            } else {
              msg += `今回は購入しませんでした。 `;
            }
          } else {
            msg += `ポイントが足りず買えませんでした… `;
          }
        } else if (ev.type === "branch") {
          msg += `【分岐マスに到着！】 `;
          if (confirm(`${p.name}さん：分岐ルート（${ev.branchTarget}番マスへ移動）に進みますか？\n（「キャンセル」を押すとそのままのルートに残ります）`)) {
            p.pos = ev.branchTarget;
            msg += `🔀 ${ev.branchTarget}番マスへ移動しました！ `;
            if (p.pos >= totalSquares - 1) {
              p.pos = totalSquares - 1;
              msg += `🎉 ゴールしました！ 🎉`;
              isGameOver = true;
              document.getElementById("rollBtn").disabled = true;
            }
          } else {
            msg += `通常のルートを選びました。 `;
          }
        } else {
          if (ev.text) msg += `【${ev.text}】 `;

          const isBadEvent = (ev.point < 0 || ev.move < 0);
          let avoided = false;

          if (isBadEvent && p.omamori > 0) {
            if (confirm(`ピンチ！悪いイベントが発生しました（${ev.text || 'マイナス効果'}）。\nお守りを使って回避しますか？（残りお守り: ${p.omamori}個）`)) {
              p.omamori -= 1;
              avoided = true;
              msg += `🛡️ お守りを使ってピンチを回避しました！ `;
            }
          }

          if (!avoided) {
            if (ev.point) {
              p.points += ev.point;
              msg += `(${ev.point > 0 ? '+' + ev.point : ev.point}pt) `;
            }
            if (ev.move) {
              p.pos += ev.move;
              if (p.pos < 0) p.pos = 0;
              if (p.pos >= totalSquares - 1) {
                p.pos = totalSquares - 1;
                msg += `→ 移動してゴール！ 🎉`;
                isGameOver = true;
                document.getElementById("rollBtn").disabled = true;
              }
            }
          }
        }
      }

      renderScoreboard();
      renderBoard();

      if (!isGameOver) {
        currentPlayer = (currentPlayer + 1) % playerCount;
        msg += ` 次は ${players[currentPlayer].name} の番です。`;
      }
      document.getElementById("message").innerText = msg;
    }

    function resetGame() {
      initGame();
    }

    function changeBackground(event) {
      const file = event.target.files[0];
      if (file) {
        const reader = new FileReader();
        reader.onload = function(e) {
          document.body.style.backgroundImage = `url(${e.target.result})`;
        }
        reader.readAsDataURL(file);
      }
    }

    function resetBackground() {
      document.body.style.backgroundImage = "none";
      document.getElementById("bgImageInput").value = "";
    }

    initGame();
  </script>
</body>
</html>
