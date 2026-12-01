<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>オリジナルすごろくメーカー - 完全版</title>
<!-- Tailwind CSS CDN -->
<script src="https://cdn.tailwindcss.com"></script>
<style>
  @import url('https://fonts.googleapis.com/css2?family=M+PLUS+Rounded+1c:wght@400;700;900&display=swap');

  body {
    font-family: 'M PLUS Rounded 1c', sans-serif;
    background-color: #f1f5f9;
    background-size: cover;
    background-attachment: fixed;
    background-position: center;
    transition: background-color 0.5s ease;
    user-select: none;
    -webkit-user-select: none;
  }

  /* ガラスモフィズム風UI */
  .glass-panel {
    background: rgba(255, 255, 255, 0.85);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border: 1px solid rgba(255, 255, 255, 0.5);
  }

  /* カスタムスクロールバー */
  .custom-scrollbar::-webkit-scrollbar {
    width: 10px;
    height: 10px;
  }
  .custom-scrollbar::-webkit-scrollbar-track {
    background: rgba(0, 0, 0, 0.05);
    border-radius: 8px;
  }
  .custom-scrollbar::-webkit-scrollbar-thumb {
    background: rgba(0, 0, 0, 0.2);
    border-radius: 8px;
  }
  .custom-scrollbar::-webkit-scrollbar-thumb:hover {
    background: rgba(0, 0, 0, 0.35);
  }

  /* 3D サイコロのスタイル */
  #dice-scene {
    width: 64px;
    height: 64px;
    perspective: 300px;
    display: inline-block;
  }

  .dice {
    width: 100%;
    height: 100%;
    position: relative;
    transform-style: preserve-3d;
    transition: transform 1s cubic-bezier(0.2, 0.8, 0.3, 1);
    transform: rotateX(-30deg) rotateY(45deg);
  }

  .face {
    position: absolute;
    width: 64px;
    height: 64px;
    background-color: #ffffff;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(3, 1fr);
    padding: 6px;
    box-sizing: border-box;
    backface-visibility: hidden;
    box-shadow: inset 0 0 12px rgba(0,0,0,0.08), 0 4px 6px rgba(0,0,0,0.1);
  }

  .front  { transform: rotateY(0deg) translateZ(32px); }
  .back   { transform: rotateY(180deg) translateZ(32px); }
  .left   { transform: rotateY(-90deg) translateZ(32px); }
  .right  { transform: rotateY(90deg) translateZ(32px); }
  .top    { transform: rotateX(90deg) translateZ(32px); }
  .bottom { transform: rotateX(-90deg) translateZ(32px); }

  .dot {
    width: 12px;
    height: 12px;
    background-color: #334155;
    border-radius: 50%;
    align-self: center;
    justify-self: center;
  }

  .center { grid-column: 2; grid-row: 2; }
  .top-left { grid-column: 1; grid-row: 1; }
  .top-right { grid-column: 3; grid-row: 1; }
  .bottom-left { grid-column: 1; grid-row: 3; }
  .bottom-right { grid-column: 3; grid-row: 3; }
  .middle-left { grid-column: 1; grid-row: 2; }
  .middle-right { grid-column: 3; grid-row: 2; }
  .front .dot { background-color: #ef4444; width: 18px; height: 18px; }

  @keyframes dice-tumble {
    0% { transform: rotateX(0deg) rotateY(0deg) rotateZ(0deg); }
    100% { transform: rotateX(720deg) rotateY(1080deg) rotateZ(360deg); }
  }

  .dice.rolling {
    animation: dice-tumble 1s linear;
  }

  /* マスのスタイル */
  .board-square {
    width: 96px;
    height: 96px;
    position: absolute;
    box-sizing: border-box;
    padding: 6px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    font-size: 13px;
    word-break: break-all;
    border-radius: 16px;
    border: 3px solid #cbd5e1;
    background-color: #ffffff;
    box-shadow: 0 4px 10px rgba(0,0,0,0.12);
    transition: transform 0.15s ease, box-shadow 0.15s ease, border-color 0.2s;
    touch-action: none;
    z-index: 10;
  }

  .board-square.edit-mode {
    cursor: grab;
  }

  .board-square.edit-mode:active {
    cursor: grabbing;
  }

  .board-square.dragging {
    z-index: 30;
    opacity: 0.9;
    transform: scale(1.08) !important;
    box-shadow: 0 12px 25px rgba(0,0,0,0.25);
    border-color: #f59e0b !important;
  }

  .board-square.start {
    background-color: #dbeafe !important;
    border-color: #3b82f6 !important;
  }

  .board-square.goal {
    background-color: #dcfce7 !important;
    border-color: #22c55e !important;
  }

  /* プレイヤーコマ */
  .player-piece {
    width: 24px;
    height: 24px;
    border-radius: 50%;
    box-shadow: 0 2px 6px rgba(0,0,0,0.4);
    border: 2px solid #ffffff;
    transition: transform 0.2s ease;
    cursor: pointer;
  }

  .player-piece:hover {
    transform: scale(1.25);
  }

  .player-piece.selected {
    box-shadow: 0 0 12px 4px #facc15;
    border-color: #0f172a;
    transform: scale(1.35);
    animation: pulse-glow 1s infinite alternate;
  }

  @keyframes pulse-glow {
    from { transform: scale(1.25); box-shadow: 0 0 8px 2px #facc15; }
    to { transform: scale(1.4); box-shadow: 0 0 16px 6px #facc15; }
  }
</style>
</head>
<body class="min-h-screen pb-12 text-slate-800">

  <!-- ヘッダーエリア -->
  <header class="sticky top-0 z-40 w-full px-4 py-3 glass-panel shadow-md">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-4">
      <h1 id="main-title" class="text-2xl font-black text-slate-800 tracking-wide flex items-center gap-2">
        <span>🎲</span> オリジナルすごろくメーカー
      </h1>

      <!-- コントロール群 -->
      <div id="controls" class="flex flex-wrap items-center gap-3">
        <!-- モード切替ボタン -->
        <button id="btn-mode" class="px-4 py-2.5 bg-sky-600 hover:bg-sky-700 active:bg-sky-800 text-white font-bold rounded-xl shadow-md transition-all duration-200 flex items-center gap-2">
          <span id="mode-icon">🎮</span> <span id="mode-text">プレイモードで遊ぶ</span>
        </button>

        <!-- 編集モード時ツール -->
        <div id="edit-tools" class="flex flex-wrap items-center gap-2 bg-slate-100/80 p-1.5 rounded-xl border border-slate-200">
          <div class="flex items-center gap-1.5 px-2">
            <span class="text-xs font-bold text-slate-600">👥 人数:</span>
            <select id="player-count" class="bg-white border border-slate-300 rounded-lg px-2 py-1 text-sm font-bold text-slate-700 focus:outline-none focus:ring-2 focus:ring-sky-500">
              <option value="1">1人</option>
              <option value="2" selected>2人</option>
              <option value="3">3人</option>
              <option value="4">4人</option>
              <option value="5">5人</option>
              <option value="6">6人</option>
            </select>
          </div>

          <div class="h-5 w-px bg-slate-300 mx-1"></div>

          <!-- 背景色/画像ツール -->
          <div class="flex items-center gap-1.5 px-1">
            <label class="flex items-center gap-1 cursor-pointer text-xs font-bold text-slate-600" title="全体の背景色を変更">
              <span>🏞️ 色:</span>
              <input type="color" id="bg-color-picker" value="#f1f5f9" class="w-7 h-7 rounded cursor-pointer border-0">
            </label>
            <input type="file" id="bg-image-upload" accept="image/*" class="hidden">
            <button id="btn-bg-image" class="px-2.5 py-1 bg-purple-600 hover:bg-purple-700 text-white text-xs font-bold rounded-lg shadow-sm transition">🖼️ 画像</button>
            <button id="btn-bg-reset" class="px-2 py-1 bg-rose-500 hover:bg-rose-600 text-white text-xs font-bold rounded-lg shadow-sm transition" title="背景画像をリセット">❌</button>
          </div>

          <div class="h-5 w-px bg-slate-300 mx-1"></div>

          <button id="btn-add-square" class="px-3 py-1 bg-amber-500 hover:bg-amber-600 text-white text-xs font-bold rounded-lg shadow-sm transition">➕ マス追加</button>
          <button id="btn-remove-square" class="px-3 py-1 bg-slate-500 hover:bg-slate-600 text-white text-xs font-bold rounded-lg shadow-sm transition">➖ マス削除</button>
        </div>

        <!-- プレイモード時ツール -->
        <div id="play-tools" class="hidden items-center gap-4">
          <div id="dice-scene" class="cursor-pointer" title="クリックでもサイコロを振れます">
            <div id="dice-cube" class="dice">
              <div class="face front"><div class="dot center"></div></div>
              <div class="face back"><div class="dot top-left"></div><div class="dot bottom-right"></div></div>
              <div class="face left"><div class="dot top-left"></div><div class="dot center"></div><div class="dot bottom-right"></div></div>
              <div class="face right"><div class="dot top-left"></div><div class="dot top-right"></div><div class="dot bottom-left"></div><div class="dot bottom-right"></div></div>
              <div class="face top"><div class="dot top-left"></div><div class="dot top-right"></div><div class="dot center"></div><div class="dot bottom-left"></div><div class="dot bottom-right"></div></div>
              <div class="face bottom"><div class="dot top-left"></div><div class="dot top-right"></div><div class="dot middle-left"></div><div class="dot middle-right"></div><div class="dot bottom-left"></div><div class="dot bottom-right"></div></div>
            </div>
          </div>
          <button id="btn-dice" class="px-6 py-3 bg-emerald-500 hover:bg-emerald-600 active:bg-emerald-700 text-white text-lg font-black rounded-xl shadow-lg transition duration-150 transform active:scale-95">
            🎲 サイコロを振る
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- ターン表示 & メッセージエリア -->
  <main class="max-w-7xl mx-auto px-4 mt-4 flex flex-col items-center">
    <div id="turn-indicator" class="hidden mb-2 px-6 py-2 bg-white/90 backdrop-blur border border-slate-200 rounded-full shadow-md text-xl font-extrabold text-slate-800">
      <!-- 動的にターンのプレイヤーを表示 -->
    </div>

    <div id="message-box" class="mb-4 px-5 py-2 bg-white/80 backdrop-blur border border-slate-200 rounded-xl shadow-sm text-center text-base font-bold text-slate-700 min-h-[42px] flex items-center justify-center">
      編集モード：マスをドラッグして画面上の好きな範囲（1400×900）に配置できます！
    </div>

    <!-- 広大なゲームボードコンテナ（スクロール可能） -->
    <div class="w-full overflow-auto custom-scrollbar rounded-2xl border-4 border-slate-300/80 bg-slate-900/10 backdrop-blur-sm shadow-2xl relative">
      <!-- 画面解像度 1400px x 900px の超広大ボード領域 -->
      <div id="board-container" class="relative w-[1400px] h-[900px] bg-white/20 transition-all duration-300">
        <!-- 点線コース接続用 Canvas -->
        <canvas id="line-canvas" width="1400" height="900" class="absolute top-0 left-0 pointer-events-none z-0"></canvas>
        <!-- マス生成レイヤー -->
        <div id="board" class="absolute top-0 left-0 w-full h-full"></div>
      </div>
    </div>
  </main>

  <!-- マス編集用 モーダルウィンドウ -->
  <div id="modal-overlay" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
    <div id="edit-modal" class="bg-white rounded-2xl shadow-2xl border border-slate-100 p-6 w-full max-w-md transform transition-all scale-100">
      <h3 id="modal-title" class="text-xl font-black text-slate-800 pb-3 border-b border-slate-200 flex items-center justify-between">
        <span>✏️ マスの編集</span>
        <span id="modal-square-num" class="text-sm font-bold bg-sky-100 text-sky-700 px-2.5 py-1 rounded-full">第 1 マス</span>
      </h3>

      <div class="mt-4 space-y-4">
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">📝 イベントテキスト</label>
          <input type="text" id="input-text" placeholder="例: 宝箱を発見！、落とし穴に落ちた！" class="w-full px-3 py-2 border border-slate-300 rounded-xl font-bold text-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500 text-sm">
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">👣 追加移動効果（マス）</label>
          <div class="flex items-center gap-2">
            <input type="number" id="input-move" value="0" class="w-28 px-3 py-2 border border-slate-300 rounded-xl font-bold text-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500 text-sm">
            <span class="text-xs text-slate-500 font-bold">進む場合は正の数 (2)、戻る場合は負の数 (-3)</span>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">🎨 マスの背景色</label>
          <div class="flex items-center gap-3">
            <input type="color" id="input-color" value="#ffffff" class="w-12 h-10 rounded-lg cursor-pointer border-0">
            <span class="text-xs text-slate-500 font-bold">クリックしてカラーを選択</span>
          </div>
        </div>
      </div>

      <div class="mt-6 flex justify-end gap-3 pt-4 border-t border-slate-100">
        <button id="btn-cancel" class="px-4 py-2 bg-slate-200 hover:bg-slate-300 text-slate-700 text-sm font-bold rounded-xl transition">キャンセル</button>
        <button id="btn-save" class="px-5 py-2 bg-emerald-500 hover:bg-emerald-600 text-white text-sm font-black rounded-xl shadow-md transition">保存する</button>
      </div>
    </div>
  </div>

  <!-- カスタム アラート/メッセージモーダル -->
  <div id="notice-overlay" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl shadow-2xl p-6 w-full max-w-sm text-center">
      <div id="notice-icon" class="text-4xl mb-2">💡</div>
      <div id="notice-message" class="text-base font-bold text-slate-800 mb-6">メッセージ</div>
      <button id="btn-notice-close" class="px-6 py-2.5 bg-sky-600 hover:bg-sky-700 text-white font-bold rounded-xl shadow-md transition">確認</button>
    </div>
  </div>

<script>
  // --- 初期データ生成（1400x900の広大なエリアに蛇行配置） ---
  function createInitialBoard() {
    const data = [];
    const count = 18;
    const cols = 6;
    const itemWidth = 200;
    const itemHeight = 180;
    const startX = 110;
    const startY = 90;

    for (let i = 0; i < count; i++) {
      const row = Math.floor(i / cols);
      let col = i % cols;
      if (row % 2 === 1) col = (cols - 1) - col; // ジグザグ配列

      data.push({
        id: i,
        text: i === 0 ? "スタート" : (i === count - 1 ? "ゴール" : ""),
        move: 0,
        color: "#ffffff",
        x: startX + col * itemWidth,
        y: startY + row * itemHeight
      });
    }
    return data;
  }

  // --- グローバル状態管理 ---
  let boardData = createInitialBoard();
  let isEditMode = true; 
  let editingIndex = -1;
  let players = [];
  let currentPlayerIndex = 0;
  let selectedPlayerIndex = -1; 
  let isDiceRolling = false;

  const PLAYER_COLORS = ['#ef4444', '#3b82f6', '#10b981', '#eab308', '#a855f7', '#f97316'];

  // --- HTML要素の参照 ---
  const boardEl = document.getElementById('board');
  const boardContainer = document.getElementById('board-container');
  const lineCanvas = document.getElementById('line-canvas');
  const ctx = lineCanvas.getContext('2d');

  const mainTitle = document.getElementById('main-title');
  const btnMode = document.getElementById('btn-mode');
  const modeIcon = document.getElementById('mode-icon');
  const modeText = document.getElementById('mode-text');

  const editTools = document.getElementById('edit-tools');
  const playTools = document.getElementById('play-tools');
  const btnDice = document.getElementById('btn-dice');
  const diceCube = document.getElementById('dice-cube'); 
  const diceScene = document.getElementById('dice-scene');
  const btnAdd = document.getElementById('btn-add-square');
  const btnRemove = document.getElementById('btn-remove-square');
  const messageBox = document.getElementById('message-box');
  const playerCountSelect = document.getElementById('player-count');
  const turnIndicator = document.getElementById('turn-indicator');
  
  const bgColorPicker = document.getElementById('bg-color-picker');
  const btnBgImage = document.getElementById('btn-bg-image');
  const bgImageUpload = document.getElementById('bg-image-upload');
  const btnBgReset = document.getElementById('btn-bg-reset');

  const modalOverlay = document.getElementById('modal-overlay');
  const modalSquareNum = document.getElementById('modal-square-num');
  const inputText = document.getElementById('input-text');
  const inputMove = document.getElementById('input-move');
  const inputColor = document.getElementById('input-color');
  const btnSave = document.getElementById('btn-save');
  const btnCancel = document.getElementById('btn-cancel');

  const noticeOverlay = document.getElementById('notice-overlay');
  const noticeMessage = document.getElementById('notice-message');
  const noticeIcon = document.getElementById('notice-icon');
  const btnNoticeClose = document.getElementById('btn-notice-close');

  // カスタム通知を表示する関数（alertの代替）
  function showNotice(msg, icon = '💡') {
    noticeMessage.innerText = msg;
    noticeIcon.innerText = icon;
    noticeOverlay.classList.remove('hidden');
  }

  btnNoticeClose.addEventListener('click', () => {
    noticeOverlay.classList.add('hidden');
  });

  // --- 背景変更関連 ---
  bgColorPicker.addEventListener('input', (e) => {
    document.body.style.backgroundColor = e.target.value;
  });

  btnBgImage.addEventListener('click', () => {
    bgImageUpload.click();
  });

  bgImageUpload.addEventListener('change', (e) => {
    const file = e.target.files[0];
    if (file) {
      const imageUrl = URL.createObjectURL(file);
      document.body.style.backgroundImage = `url('${imageUrl}')`;
    }
    e.target.value = '';
  });

  btnBgReset.addEventListener('click', () => {
    document.body.style.backgroundImage = 'none';
  });

  // --- プレイヤー管理 ---
  function initPlayers() {
    const count = parseInt(playerCountSelect.value);
    players = [];
    for (let i = 0; i < count; i++) {
      players.push({
        id: i,
        pos: 0,
        color: PLAYER_COLORS[i],
        name: `プレイヤー ${i + 1}`
      });
    }
    currentPlayerIndex = 0;
    selectedPlayerIndex = -1;
    updateTurnIndicator();
  }

  function updateTurnIndicator() {
    if (players.length === 0) return;
    const p = players[currentPlayerIndex];
    turnIndicator.innerHTML = `<span style="color: ${p.color}; font-size: 1.3em;">●</span> ${p.name} のターン`;
    turnIndicator.style.borderBottom = `4px solid ${p.color}`;
  }

  // --- 点線コース線の描画 ---
  function drawCourseLines() {
    ctx.clearRect(0, 0, lineCanvas.width, lineCanvas.height);
    if (boardData.length < 2) return;

    ctx.beginPath();
    ctx.lineWidth = 8;
    ctx.strokeStyle = "rgba(51, 65, 85, 0.35)";
    ctx.lineCap = "round";
    ctx.lineJoin = "round";
    ctx.setLineDash([12, 8]); // 点線の描画

    const squareRadius = 96 / 2;

    for (let i = 0; i < boardData.length - 1; i++) {
      const startX = boardData[i].x + squareRadius;
      const startY = boardData[i].y + squareRadius;
      const endX = boardData[i + 1].x + squareRadius;
      const endY = boardData[i + 1].y + squareRadius;

      if (i === 0) ctx.moveTo(startX, startY);
      ctx.lineTo(endX, endY);
    }
    ctx.stroke();
  }

  // --- 盤面のレンダリング ---
  function renderBoard() {
    boardEl.innerHTML = '';

    boardData.forEach((data, index) => {
      const square = document.createElement('div');
      square.className = `board-square ${isEditMode ? 'edit-mode' : 'play-mode'}`;
      
      // 位置と背景色の設定
      square.style.left = `${data.x}px`;
      square.style.top = `${data.y}px`;

      if (index !== 0 && index !== boardData.length - 1) { 
        square.style.backgroundColor = data.color;
      }

      if (index === 0) square.classList.add('start');
      else if (index === boardData.length - 1) square.classList.add('goal');
      else if (data.text || data.move !== 0) { 
        square.style.borderWidth = '4px'; 
      }

      // 番号ラベル
      const numLabel = document.createElement('div');
      numLabel.className = 'square-number shadow-sm';
      numLabel.innerText = index + 1;
      square.appendChild(numLabel);

      // イベントテキスト
      const textNode = document.createElement('div');
      textNode.className = 'font-bold text-center leading-tight text-slate-800 pointer-events-none mt-2';
      textNode.innerText = data.text;
      square.appendChild(textNode);

      // 移動効果ラベル
      if (data.move !== 0) {
        const moveNode = document.createElement('div');
        moveNode.className = 'move-effect shadow-sm pointer-events-none';
        moveNode.innerText = data.move > 0 ? `${data.move}マス進む` : `${Math.abs(data.move)}マス戻る`;
        square.appendChild(moveNode);
      }

      // 編集モード：ドラッグ＆ドロップ（Pointer Events対応）
      if (isEditMode) {
        let isDragging = false;
        let startX = 0, startY = 0;
        let initialX = 0, initialY = 0;
        let hasMoved = false;

        const onPointerDown = (e) => {
          isDragging = true;
          hasMoved = false;
          square.classList.add('dragging');

          startX = e.clientX;
          startY = e.clientY;
          initialX = data.x;
          initialY = data.y;

          square.setPointerCapture(e.pointerId);
          square.addEventListener('pointermove', onPointerMove);
          square.addEventListener('pointerup', onPointerUp);
        };

        const onPointerMove = (e) => {
          if (!isDragging) return;
          const dx = e.clientX - startX;
          const dy = e.clientY - startY;

          if (Math.abs(dx) > 3 || Math.abs(dy) > 3) {
            hasMoved = true;
          }

          // ボード領域（1400x900 - マスサイズ96）の範囲制限
          let newX = Math.max(10, Math.min(1294, initialX + dx));
          let newY = Math.max(10, Math.min(794, initialY + dy));

          data.x = newX;
          data.y = newY;
          square.style.left = `${newX}px`;
          square.style.top = `${newY}px`;

          drawCourseLines();
        };

        const onPointerUp = (e) => {
          if (!isDragging) return;
          isDragging = false;
          square.classList.remove('dragging');

          square.releasePointerCapture(e.pointerId);
          square.removeEventListener('pointermove', onPointerMove);
          square.removeEventListener('pointerup', onPointerUp);

          // 移動せず短時間クリックされた場合はモーダル編集を開く
          if (!hasMoved) {
            openEditModal(index);
          }
        };

        square.onpointerdown = onPointerDown;
      } else {
        // プレイモード：コマ移動のターゲットとして機能
        square.onclick = () => {
          if (selectedPlayerIndex !== -1) {
            players[selectedPlayerIndex].pos = index;
            messageBox.innerText = `✨ ${players[selectedPlayerIndex].name} が第 ${index + 1} マスへワープしました！`;
            selectedPlayerIndex = -1; 
            renderBoard();
          }
        };
      }

      // プレイヤーコマの表示
      if (!isEditMode) {
        const playersHere = players.map((p, i) => ({...p, originalIndex: i})).filter(p => p.pos === index);
        if (playersHere.length > 0) {
          const pContainer = document.createElement('div');
          pContainer.className = 'players-container flex gap-1 justify-center items-center pointer-events-auto';
          
          playersHere.forEach(p => {
            const dot = document.createElement('div');
            dot.className = `player-piece ${selectedPlayerIndex === p.originalIndex ? 'selected' : ''}`;
            dot.style.backgroundColor = p.color;
            dot.title = `${p.name} (クリックしてワープ移動)`;

            dot.onclick = (e) => {
              e.stopPropagation(); 
              if (selectedPlayerIndex === p.originalIndex) {
                selectedPlayerIndex = -1; 
                messageBox.innerText = "コマの選択を解除しました。";
              } else {
                selectedPlayerIndex = p.originalIndex;
                messageBox.innerText = `🎯 ${p.name} を選択中... 移動先のマスをクリックしてください！`;
              }
              renderBoard();
            };

            pContainer.appendChild(dot);
          });
          square.appendChild(pContainer);
        }
      }

      boardEl.appendChild(square);
    });

    drawCourseLines();
  }

  // --- マスの追加・削除 ---
  btnAdd.addEventListener('click', () => {
    const lastPos = boardData[boardData.length - 1];
    // ゴールの位置をスライドさせつつ直前に新しいマスを挿入
    const newX = Math.max(20, Math.min(1280, lastPos.x - 80));
    const newY = Math.max(20, Math.min(780, lastPos.y));

    boardData.splice(boardData.length - 1, 0, { 
      id: Date.now(),
      text: '', 
      move: 0, 
      color: '#ffffff',
      x: newX,
      y: newY
    });
    
    renderBoard();
    messageBox.innerText = `マスを追加しました！ (全 ${boardData.length} マス)`;
  });

  btnRemove.addEventListener('click', () => {
    if (boardData.length > 3) {
      boardData.splice(boardData.length - 2, 1);
      renderBoard();
      messageBox.innerText = `マスを削除しました。 (全 ${boardData.length} マス)`;
    } else {
      showNotice("これ以上マスを減らすことはできません！（最低3マス必要です）", "⚠️");
    }
  });

  // --- マス編集モーダル ---
  function openEditModal(index) {
    if (index === 0 || index === boardData.length - 1) { 
      showNotice("スタートマスとゴールマスは編集できません。", "🔒"); 
      return; 
    }

    editingIndex = index;
    modalSquareNum.innerText = `第 ${index + 1} マス`;
    inputText.value = boardData[index].text;
    inputMove.value = boardData[index].move;
    inputColor.value = boardData[index].color;
    
    modalOverlay.classList.remove('hidden');
  }

  btnSave.addEventListener('click', () => {
    if (editingIndex !== -1) {
      boardData[editingIndex].text = inputText.value;
      boardData[editingIndex].move = parseInt(inputMove.value) || 0;
      boardData[editingIndex].color = inputColor.value;
      
      modalOverlay.classList.add('hidden');
      renderBoard();
    }
  });

  btnCancel.addEventListener('click', () => {
    modalOverlay.classList.add('hidden');
  });

  // --- モード切替 ---
  btnMode.addEventListener('click', () => {
    isEditMode = !isEditMode;
    selectedPlayerIndex = -1; 

    if (isEditMode) {
      modeIcon.innerText = "🎮";
      modeText.innerText = "プレイモードで遊ぶ";
      btnMode.className = "px-4 py-2.5 bg-sky-600 hover:bg-sky-700 active:bg-sky-800 text-white font-bold rounded-xl shadow-md transition-all duration-200 flex items-center gap-2";
      
      editTools.classList.remove('hidden');
      editTools.classList.add('flex');
      playTools.classList.add('hidden');
      playTools.classList.remove('flex');
      turnIndicator.classList.add('hidden');

      messageBox.innerText = "編集モード：マスをドラッグして広大なボード(1400×900)上の好きな位置に配置できます！";
      diceCube.classList.remove('rolling');
      diceCube.style.transform = 'rotateX(-30deg) rotateY(45deg)';
    } else {
      modeIcon.innerText = "✏️";
      modeText.innerText = "編集モードに戻る";
      btnMode.className = "px-4 py-2.5 bg-slate-600 hover:bg-slate-700 active:bg-slate-800 text-white font-bold rounded-xl shadow-md transition-all duration-200 flex items-center gap-2";

      editTools.classList.add('hidden');
      editTools.classList.remove('flex');
      playTools.classList.remove('hidden');
      playTools.classList.add('flex');
      turnIndicator.classList.remove('hidden');

      messageBox.innerText = "サイコロを振ってスタート！プレイヤーコマをクリックしてダイレクトにワープすることも可能です。";
      diceCube.style.transform = 'rotateX(-30deg) rotateY(45deg)';
      
      initPlayers(); 
    }
    renderBoard();
  });

  // サイコロを振る処理
  function triggerDiceRoll() {
    if (isDiceRolling || isEditMode) return;
    
    isDiceRolling = true;
    btnDice.disabled = true;
    selectedPlayerIndex = -1;

    const p = players[currentPlayerIndex];
    messageBox.innerText = `🎲 ${p.name} がサイコロを振っています...`;

    const diceRoll = Math.floor(Math.random() * 6) + 1;
    diceCube.classList.add('rolling');

    let finalTransform = '';
    switch (diceRoll) {
      case 1: finalTransform = 'rotateX(0deg) rotateY(0deg)'; break;
      case 2: finalTransform = 'rotateX(0deg) rotateY(180deg)'; break;
      case 3: finalTransform = 'rotateX(0deg) rotateY(90deg)'; break;
      case 4: finalTransform = 'rotateX(0deg) rotateY(-90deg)'; break;
      case 5: finalTransform = 'rotateX(-90deg) rotateY(0deg)'; break;
      case 6: finalTransform = 'rotateX(90deg) rotateY(0deg)'; break;
    }

    setTimeout(() => {
      diceCube.classList.remove('rolling');
      diceCube.style.transform = finalTransform;

      messageBox.innerText = `🎲 出た目は【 ${diceRoll} 】です！ ${p.name} が進みます。`;

      setTimeout(() => {
        processMove(diceRoll);
      }, 600);
    }, 1000);
  }

  btnDice.addEventListener('click', triggerDiceRoll);
  diceScene.addEventListener('click', triggerDiceRoll);

  // --- プレイヤー移動処理 ---
  function processMove(spaces) {
    const p = players[currentPlayerIndex];
    p.pos += spaces;

    if (p.pos < 0) p.pos = 0; // スタート未満には戻らない

    // ゴール判定
    if (p.pos >= boardData.length - 1) {
      p.pos = boardData.length - 1;
      renderBoard();
      messageBox.innerText = `🎉 祝！ ${p.name} がゴールしました！優勝おめでとうございます！`;
      turnIndicator.classList.add('hidden');
      btnDice.disabled = true;
      isDiceRolling = false;
      showNotice(`🎉 ゴール！！\n${p.name} の優勝です！おめでとうございます！`, "🏆");
      return;
    }

    renderBoard();

    // イベントマスの効果適用
    const currentSquare = boardData[p.pos];
    if (currentSquare.text || currentSquare.move !== 0) {
      const eventMsg = currentSquare.text ? `【${currentSquare.text}】` : "イベント発生！";
      messageBox.innerText = `📍 ${p.name} が第 ${p.pos + 1} マスに到着: ${eventMsg}`;

      if (currentSquare.move !== 0) {
        setTimeout(() => {
          const moveDir = currentSquare.move > 0 ? `${currentSquare.move} マス進む` : `${Math.abs(currentSquare.move)} マス戻る`;
          messageBox.innerText += ` （追加効果: ${moveDir}）`;

          setTimeout(() => {
            processMove(currentSquare.move);
          }, 900);
        }, 1000);
        return;
      }
    } else {
      messageBox.innerText = `📍 ${p.name} が第 ${p.pos + 1} マスに止まりました。`;
    }

    // ターン交代
    setTimeout(() => {
      nextTurn();
    }, 1200);
  }

  function nextTurn() {
    currentPlayerIndex = (currentPlayerIndex + 1) % players.length;
    updateTurnIndicator();
    btnDice.disabled = false;
    isDiceRolling = false;
    messageBox.innerText = `${players[currentPlayerIndex].name} の番です。サイコロを振ってください！`;
    diceCube.style.transform = 'rotateX(-30deg) rotateY(45deg)';
  }

  // 初期化実行
  renderBoard();
</script>

</body>
</html>
