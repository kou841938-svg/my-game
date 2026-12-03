<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ドキドキ！！森町の魅力再発見旅行！！ - 分岐＆背景画像対応完全版</title>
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
    background-size: cover;
    background-position: center;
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
    <div id="turn-indicator" class="hidden mb-2 px-6 py-2 bg-white/90 backdrop-blur border border-slate-200 rounded-full shadow-md text-xl font-extrabold text-slate-800"></div>

    <div id="message-box" class="mb-4 px-5 py-2 bg-white/80 backdrop-blur border border-slate-200 rounded-xl shadow-sm text-center text-base font-bold text-slate-700 min-h-[42px] flex items-center justify-center">
      編集モード：マスをドラッグして自由に配置、クリックしてテキストや背景画像を設定できます！
    </div>

    <!-- 広大なゲームボードコンテナ -->
    <div class="w-full overflow-auto custom-scrollbar rounded-2xl border-4 border-slate-300/80 bg-slate-900/10 backdrop-blur-sm shadow-2xl relative">
      <div id="board-container" class="relative w-[1400px] h-[900px] bg-white/20 transition-all duration-300">
        <canvas id="line-canvas" width="1400" height="900" class="absolute top-0 left-0 pointer-events-none z-0"></canvas>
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

      <div class="mt-4 space-y-4 max-h-[60vh] overflow-y-auto px-1">
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">📝 イベントテキスト</label>
          <input type="text" id="input-text" placeholder="例: 宝箱を発見！、落とし穴！" class="w-full px-3 py-2 border border-slate-300 rounded-xl font-bold text-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500 text-sm">
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">👣 追加移動効果（マス）</label>
          <div class="flex items-center gap-2">
            <input type="number" id="input-move" value="0" class="w-28 px-3 py-2 border border-slate-300 rounded-xl font-bold text-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500 text-sm">
            <span class="text-xs text-slate-500 font-bold">進む(+) / 戻る(-)</span>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">🔀 分岐先の設定（第何マスへ分岐するか）</label>
          <div class="flex items-center gap-2">
            <select id="input-branch" class="w-full px-3 py-2 border border-slate-300 rounded-xl font-bold text-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500 text-sm">
              <option value="-1">分岐なし（通常ルートのみ）</option>
            </select>
          </div>
          <span class="text-[11px] text-slate-400 mt-1 block">※ここに設定すると、このマスでどちらの道に進むか選択できるようになります。</span>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">🎨 マスの背景色</label>
          <div class="flex items-center gap-3">
            <input type="color" id="input-color" value="#ffffff" class="w-12 h-10 rounded-lg cursor-pointer border-0">
            <span class="text-xs text-slate-500 font-bold">単色カラーを選択</span>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">🖼️ マスの背景画像</label>
          <div class="flex items-center gap-2">
            <input type="file" id="square-image-upload" accept="image/*" class="text-xs text-slate-500 file:mr-2 file:py-1 file:px-3 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-purple-50 file:text-purple-700 hover:file:bg-purple-100">
            <button id="btn-square-img-clear" type="button" class="px-2.5 py-1 bg-rose-100 text-rose-600 hover:bg-rose-200 text-xs font-bold rounded-lg transition">画像解除</button>
          </div>
        </div>
      </div>

      <div class="mt-6 flex justify-end gap-3 pt-4 border-t border-slate-100">
        <button id="btn-cancel" class="px-4 py-2 bg-slate-200 hover:bg-slate-300 text-slate-700 text-sm font-bold rounded-xl transition">キャンセル</button>
        <button id="btn-save" class="px-5 py-2 bg-emerald-500 hover:bg-emerald-600 text-white text-sm font-black rounded-xl shadow-md transition">保存する</button>
      </div>
    </div>
  </div>

  <!-- 分岐選択用モーダル -->
  <div id="branch-modal-overlay" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl shadow-2xl p-6 w-full max-w-sm text-center">
      <div class="text-4xl mb-2">🔀</div>
      <div class="text-lg font-black text-slate-800 mb-2">分岐マスに到着しました！</div>
      <div id="branch-modal-msg" class="text-sm font-bold text-slate-600 mb-6">どちらのルートに進みますか？</div>
      <div class="flex flex-col gap-2.5">
        <button id="btn-route-1" class="px-4 py-3 bg-sky-500 hover:bg-sky-600 text-white font-bold rounded-xl shadow transition">ルート A（通常）へ進む</button>
        <button id="btn-route-2" class="px-4 py-3 bg-amber-500 hover:bg-amber-600 text-white font-bold rounded-xl shadow transition">ルート B（分岐）へ進む</button>
      </div>
    </div>
  </div>

  <!-- カスタム アラートモーダル -->
  <div id="notice-overlay" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl shadow-2xl p-6 w-full max-w-sm text-center">
      <div id="notice-icon" class="text-4xl mb-2">💡</div>
      <div id="notice-message" class="text-base font-bold text-slate-800 mb-6">メッセージ</div>
      <button id="btn-notice-close" class="px-6 py-2.5 bg-sky-600 hover:bg-sky-700 text-white font-bold rounded-xl shadow-md transition">確認</button>
    </div>
  </div>

<script>
  // --- 初期データ生成 ---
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
      if (row % 2 === 1) col = (cols - 1) - col;

      data.push({
        id: i,
        text: i === 0 ? "スタート" : (i === count - 1 ? "ゴール" : ""),
        move: 0,
        branchTo: -1, // 分岐先マスID（-1は分岐なし）
        color: "#ffffff",
        bgImage: "",
        x: startX + col * itemWidth,
        y: startY + row * itemHeight
      });
    }
    return data;
  }

  let boardData = createInitialBoard();
  let isEditMode = true; 
  let editingIndex = -1;
  let players = [];
  let currentPlayerIndex = 0;
  let selectedPlayerIndex = -1; 
  let isDiceRolling = false;
  let pendingBranchResolve = null;

  const PLAYER_COLORS = ['#ef4444', '#3b82f6', '#10b981', '#eab308', '#a855f7', '#f97316'];

  const boardEl = document.getElementById('board');
  const lineCanvas = document.getElementById('line-canvas');
  const ctx = lineCanvas.getContext('2d');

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
  const inputBranch = document.getElementById('input-branch');
  const inputColor = document.getElementById('input-color');
  const squareImageUpload = document.getElementById('square-image-upload');
  const btnSquareImgClear = document.getElementById('btn-square-img-clear');
  const btnSave = document.getElementById('btn-save');
  const btnCancel = document.getElementById('btn-cancel');

  const branchModalOverlay = document.getElementById('branch-modal-overlay');
  const btnRoute1 = document.getElementById('btn-route-1');
  const btnRoute2 = document.getElementById('btn-route-2');

  const noticeOverlay = document.getElementById('notice-overlay');
  const noticeMessage = document.getElementById('notice-message');
  const noticeIcon = document.getElementById('notice-icon');
  const btnNoticeClose = document.getElementById('btn-notice-close');

  let currentSquareTempBgImage = "";

  function showNotice(msg, icon = '💡') {
    noticeMessage.innerText = msg;
    noticeIcon.innerText = icon;
    noticeOverlay.classList.remove('hidden');
  }

  btnNoticeClose.addEventListener('click', () => noticeOverlay.classList.add('hidden'));

  bgColorPicker.addEventListener('input', (e) => document.body.style.backgroundColor = e.target.value);
  btnBgImage.addEventListener('click', () => bgImageUpload.click());
  bgImageUpload.addEventListener('change', (e) => {
    const file = e.target.files[0];
    if (file) document.body.style.backgroundImage = `url('${URL.createObjectURL(file)}')`;
    e.target.value = '';
  });
  btnBgReset.addEventListener('click', () => document.body.style.backgroundImage = 'none');

  squareImageUpload.addEventListener('change', (e) => {
    const file = e.target.files[0];
    if (file) currentSquareTempBgImage = URL.createObjectURL(file);
    e.target.value = '';
  });
  btnSquareImgClear.addEventListener('click', () => currentSquareTempBgImage = "");

  function initPlayers() {
    const count = parseInt(playerCountSelect.value);
    players = [];
    for (let i = 0; i < count; i++) {
      players.push({ id: i, pos: 0, color: PLAYER_COLORS[i], name: `プレイヤー ${i + 1}` });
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

  // --- コース線と分岐線の描画 ---
  function drawCourseLines() {
    ctx.clearRect(0, 0, lineCanvas.width, lineCanvas.height);
    if (boardData.length < 2) return;

    const squareRadius = 96 / 2;

    // 通常の順番通りコース
    ctx.beginPath();
    ctx.lineWidth = 8;
    ctx.strokeStyle = "rgba(51, 65, 85, 0.35)";
    ctx.lineCap = "round";
    ctx.lineJoin = "round";
    ctx.setLineDash([12, 8]);

    for (let i = 0; i < boardData.length - 1; i++) {
      const startX = boardData[i].x + squareRadius;
      const startY = boardData[i].y + squareRadius;
      const endX = boardData[i + 1].x + squareRadius;
      const endY = boardData[i + 1].y + squareRadius;

      if (i === 0) ctx.moveTo(startX, startY);
      ctx.lineTo(endX, endY);
    }
    ctx.stroke();

    // 分岐ルートの描画
    boardData.forEach((data, index) => {
      if (data.branchTo !== -1 && boardData[data.branchTo]) {
        ctx.beginPath();
        ctx.lineWidth = 6;
        ctx.strokeStyle = "rgba(245, 158, 11, 0.75)"; // オレンジの点線
        ctx.setLineDash([8, 6]);

        const startX = data.x + squareRadius;
        const startY = data.y + squareRadius;
        const targetX = boardData[data.branchTo].x + squareRadius;
        const targetY = boardData[data.branchTo].y + squareRadius;

        ctx.moveTo(startX, startY);
        ctx.lineTo(targetX, targetY);
        ctx.stroke();
      }
    });
  }

  function renderBoard() {
    boardEl.innerHTML = '';

    boardData.forEach((data, index) => {
      const square = document.createElement('div');
      square.className = `board-square ${isEditMode ? 'edit-mode' : 'play-mode'}`;
      
      square.style.left = `${data.x}px`;
      square.style.top = `${data.y}px`;

      if (index !== 0 && index !== boardData.length - 1) { 
        square.style.backgroundColor = data.color;
      }
      if (data.bgImage) {
        square.style.backgroundImage = `url('${data.bgImage}')`;
      } else {
        square.style.backgroundImage = 'none';
      }

      if (index === 0) square.classList.add('start');
      else if (index === boardData.length - 1) square.classList.add('goal');

      // 番号
      const numLabel = document.createElement('div');
      numLabel.className = 'square-number shadow-sm bg-white/80 px-1.5 py-0.5 rounded-md text-[10px] font-bold text-slate-700';
      numLabel.innerText = index + 1;
      square.appendChild(numLabel);

      // テキストラッパー（文字が読みやすいよう背景付き）
      const textContainer = document.createElement('div');
      textContainer.className = 'bg-white/90 px-1 py-0.5 rounded shadow-xs max-w-[84px] text-center mt-1';
      
      const textNode = document.createElement('div');
      textNode.className = 'font-bold leading-tight text-slate-800 text-[11px] truncate';
      textNode.innerText = data.text || (data.branchTo !== -1 ? '🔀 分岐' : '');
      textContainer.appendChild(textNode);
      square.appendChild(textContainer);

      // 追加効果・分岐バッジ
      if (data.move !== 0 || data.branchTo !== -1) {
        const badge = document.createElement('div');
        badge.className = 'text-[9px] font-extrabold text-white bg-amber-600 px-1.5 py-0.5 rounded shadow-xs mt-0.5 pointer-events-none';
        badge.innerText = data.branchTo !== -1 ? '🔀分岐' : (data.move > 0 ? `+${data.move}マス` : `${data.move}マス`);
        square.appendChild(badge);
      }

      // 編集モードでのドラッグ＆ドロップ
      if (isEditMode) {
        let isDragging = false, startX = 0, startY = 0, initialX = 0, initialY = 0, hasMoved = false;

        square.onpointerdown = (e) => {
          isDragging = true;
          hasMoved = false;
          square.classList.add('dragging');
          startX = e.clientX; startY = e.clientY;
          initialX = data.x; initialY = data.y;
          square.setPointerCapture(e.pointerId);

          square.onpointermove = (ev) => {
            if (!isDragging) return;
            const dx = ev.clientX - startX, dy = ev.clientY - startY;
            if (Math.abs(dx) > 3 || Math.abs(dy) > 3) hasMoved = true;
            data.x = Math.max(10, Math.min(1294, initialX + dx));
            data.y = Math.max(10, Math.min(794, initialY + dy));
            square.style.left = `${data.x}px`;
            square.style.top = `${data.y}px`;
            drawCourseLines();
          };

          square.onpointerup = (ev) => {
            if (!isDragging) return;
            isDragging = false;
            square.classList.remove('dragging');
            square.releasePointerCapture(ev.pointerId);
            if (!hasMoved) openEditModal(index);
          };
        };
      } else {
        square.onclick = () => {
          if (selectedPlayerIndex !== -1) {
            players[selectedPlayerIndex].pos = index;
            messageBox.innerText = `✨ ${players[selectedPlayerIndex].name} が第 ${index + 1} マスへワープしました！`;
            selectedPlayerIndex = -1; 
            renderBoard();
          }
        };
      }

      // プレイヤーコマ表示
      if (!isEditMode) {
        const playersHere = players.map((p, i) => ({...p, originalIndex: i})).filter(p => p.pos === index);
        if (playersHere.length > 0) {
          const pContainer = document.createElement('div');
          pContainer.className = 'players-container flex gap-1 justify-center items-center pointer-events-auto mt-1';
          
          playersHere.forEach(p => {
            const dot = document.createElement('div');
            dot.className = `player-piece ${selectedPlayerIndex === p.originalIndex ? 'selected' : ''}`;
            dot.style.backgroundColor = p.color;
            dot.title = `${p.name} (クリックしてワープ移動)`;

            dot.onclick = (e) => {
              e.stopPropagation();
              selectedPlayerIndex = (selectedPlayerIndex === p.originalIndex) ? -1 : p.originalIndex;
              messageBox.innerText = selectedPlayerIndex !== -1 ? `🎯 ${p.name} を選択中... 移動先マスをクリック！` : "コマ選択解除";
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

  btnAdd.addEventListener('click', () => {
    const lastPos = boardData[boardData.length - 1];
    boardData.splice(boardData.length - 1, 0, { 
      id: Date.now(), text: '', move: 0, branchTo: -1, color: '#ffffff', bgImage: '',
      x: Math.max(20, Math.min(1280, lastPos.x - 80)),
      y: Math.max(20, Math.min(780, lastPos.y))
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
    currentSquareTempBgImage = boardData[index].bgImage;

    // 分岐先セレクトボックスの構築
    inputBranch.innerHTML = '<option value="-1">分岐なし（通常ルートのみ）</option>';
    boardData.forEach((sq, idx) => {
      if (idx !== index) {
        const opt = document.createElement('option');
        opt.value = idx;
        opt.innerText = `第 ${idx + 1} マスへ分岐 (${sq.text || '通常マス'})`;
        if (boardData[index].branchTo === idx) opt.selected = true;
        inputBranch.appendChild(opt);
      }
    });

    modalOverlay.classList.remove('hidden');
  }

  btnSave.addEventListener('click', () => {
    if (editingIndex !== -1) {
      boardData[editingIndex].text = inputText.value;
      boardData[editingIndex].move = parseInt(inputMove.value) || 0;
      boardData[editingIndex].branchTo = parseInt(inputBranch.value);
      boardData[editingIndex].color = inputColor.value;
      boardData[editingIndex].bgImage = currentSquareTempBgImage;
      
      modalOverlay.classList.add('hidden');
      renderBoard();
    }
  });

  btnCancel.addEventListener('click', () => modalOverlay.classList.add('hidden'));

  btnMode.addEventListener('click', () => {
    isEditMode = !isEditMode;
    selectedPlayerIndex = -1; 

    if (isEditMode) {
      modeIcon.innerText = "🎮";
      modeText.innerText = "プレイモードで遊ぶ";
      btnMode.className = "px-4 py-2.5 bg-sky-600 hover:bg-sky-700 active:bg-sky-800 text-white font-bold rounded-xl shadow-md transition-all duration-200 flex items-center gap-2";
      editTools.classList.remove('hidden'); editTools.classList.add('flex');
      playTools.classList.add('hidden'); playTools.classList.remove('flex');
      turnIndicator.classList.add('hidden');
      messageBox.innerText = "編集モード：マスを自由に配置・編集できます！";
      diceCube.classList.remove('rolling');
      diceCube.style.transform = 'rotateX(-30deg) rotateY(45deg)';
    } else {
      modeIcon.innerText = "✏️";
      modeText.innerText = "編集モードに戻る";
      btnMode.className = "px-4 py-2.5 bg-slate-600 hover:bg-slate-700 active:bg-slate-800 text-white font-bold rounded-xl shadow-md transition-all duration-200 flex items-center gap-2";
      editTools.classList.add('hidden'); editTools.classList.remove('flex');
      playTools.classList.remove('hidden'); playTools.classList.add('flex');
      turnIndicator.classList.remove('hidden');
      messageBox.innerText = "サイコロを振ってスタート！";
      diceCube.style.transform = 'rotateX(-30deg) rotateY(45deg)';
      initPlayers(); 
    }
    renderBoard();
  });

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
      messageBox.innerText = `🎲 出た目は【 ${diceRoll} 】です！`;
      setTimeout(() => processMove(diceRoll), 600);
    }, 1000);
  }

  btnDice.addEventListener('click', triggerDiceRoll);
  diceScene.addEventListener('click', triggerDiceRoll);

  async function processMove(spaces) {
    const p = players[currentPlayerIndex];
    
    // 1コマずつ進めるアニメーションまたは直接移動
    for (let s = 0; s < spaces; s++) {
      if (p.pos >= boardData.length - 1) break;
      
      // 分岐マスに到達した場合の処理
      const currentSq = boardData[p.pos];
      if (currentSq.branchTo !== -1 && s > 0) {
        // 途中で分岐マスに引っかかった場合
        const chosenNext = await askBranchChoice(currentSq);
        p.pos = chosenNext;
        renderBoard();
        await new Promise(r => setTimeout(r, 400));
        continue;
      }

      p.pos++;
      renderBoard();
      await new Promise(r => setTimeout(r, 300));
    }

    // 最終到着マスでの分岐チェック
    const finalSq = boardData[p.pos];
    if (finalSq.branchTo !== -1) {
      const chosenNext = await askBranchChoice(finalSq);
      p.pos = chosenNext;
      renderBoard();
    }

    // ゴール判定
    if (p.pos >= boardData.length - 1) {
      p.pos = boardData.length - 1;
      renderBoard();
      messageBox.innerText = `🎉 祝！ ${p.name} がゴールしました！優勝おめでとうございます！`;
      turnIndicator.classList.add('hidden');
      btnDice.disabled = true;
      isDiceRolling = false;
      showNotice(`🎉 ゴール！！\n${p.name} の優勝です！`, "🏆");
      return;
    }

    // イベント効果適用
    if (finalSq.text || finalSq.move !== 0) {
      messageBox.innerText = `📍 第 ${p.pos + 1} マス到着: 【${finalSq.text || 'イベント'}】`;
      if (finalSq.move !== 0) {
        setTimeout(async () => {
          messageBox.innerText += ` (追加効果: ${finalSq.move > 0 ? finalSq.move + 'マス進む' : Math.abs(finalSq.move) + 'マス戻る'})`;
          p.pos = Math.max(0, Math.min(boardData.length - 1, p.pos + finalSq.move));
          renderBoard();
          setTimeout(nextTurn, 1200);
        }, 1000);
        return;
      }
    }

    setTimeout(nextTurn, 1200);
  }

  // 分岐選択モーダルをPromiseで処理
  function askBranchChoice(square) {
    return new Promise((resolve) => {
      const normalNext = Math.min(boardData.length - 1, square.id + 1);
      const branchNext = square.branchTo;

      btnRoute1.innerText = `ルートA：第 ${normalNext + 1} マスへ進む (${boardData[normalNext].text || '通常'})`;
      btnRoute2.innerText = `ルートB：第 ${branchNext + 1} マスへ分岐 (${boardData[branchNext].text || '分岐'})`;

      branchModalOverlay.classList.remove('hidden');

      const cleanup = () => {
        branchModalOverlay.classList.add('hidden');
        btnRoute1.onclick = null;
        btnRoute2.onclick = null;
      };

      btnRoute1.onclick = () => { cleanup(); resolve(normalNext); };
      btnRoute2.onclick = () => { cleanup(); resolve(branchNext); };
    });
  }

  function nextTurn() {
    currentPlayerIndex = (currentPlayerIndex + 1) % players.length;
    updateTurnIndicator();
    btnDice.disabled = false;
    isDiceRolling = false;
    messageBox.innerText = `${players[currentPlayerIndex].name} の番です。サイコロを振ってください！`;
    diceCube.style.transform = 'rotateX(-30deg) rotateY(45deg)';
  }

  renderBoard();
</script>

</body>
</html>
