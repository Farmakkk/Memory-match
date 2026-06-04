<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Memory Match — аниме стиль</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
        }

        @keyframes sakuraFloat {
            0% {
                transform: translateY(-10vh) rotate(0deg);
                opacity: 0.4;
            }
            100% {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }

        @keyframes titleGlow {
            0% {
                text-shadow: 0 0 3px #d4a5b0, 0 0 6px #c490a0;
            }
            100% {
                text-shadow: 0 0 8px #d4a5b0, 0 0 12px #c490a0;
            }
        }

        @keyframes pulseNeon {
            0%, 100% {
                box-shadow: 0 0 4px rgba(180, 120, 140, 0.4);
            }
            50% {
                box-shadow: 0 0 12px rgba(180, 120, 140, 0.6);
            }
        }

        body {
            background: linear-gradient(135deg, #2a2438 0%, #1e1a2f 50%, #2a2438 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', 'Inter', 'Noto Sans JP', system-ui, -apple-system, sans-serif;
            padding: 1rem;
            position: relative;
            overflow-x: hidden;
        }

        /* Лепестки сакуры - более приглушённые */
        .sakura {
            position: fixed;
            pointer-events: none;
            z-index: 0;
        }

        .sakura-petal {
            position: fixed;
            background: linear-gradient(135deg, #e8b4c0, #d4a0ae);
            border-radius: 50% 50% 50% 0;
            opacity: 0.25;
            pointer-events: none;
            z-index: 0;
            animation: sakuraFloat linear infinite;
        }

        .game-container {
            max-width: 850px;
            width: 100%;
            background: rgba(30, 24, 40, 0.75);
            backdrop-filter: blur(12px);
            border-radius: 2rem;
            padding: 1.5rem;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.3), 0 0 0 1px rgba(180, 120, 140, 0.2), inset 0 1px 0 rgba(255, 255, 255, 0.05);
            position: relative;
            z-index: 1;
            border: 1px solid rgba(180, 120, 140, 0.2);
        }

        .game-header {
            text-align: center;
            margin-bottom: 1.5rem;
            position: relative;
        }

        .game-header h1 {
            font-size: 2rem;
            background: linear-gradient(135deg, #e8b4c0, #d4a0ae, #c490a0);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            margin-bottom: 0.5rem;
            letter-spacing: 2px;
            animation: titleGlow 3s ease-in-out infinite alternate;
            font-weight: 700;
        }

        .game-header h1::before {
            content: "🌸";
            font-size: 1.6rem;
            margin-right: 0.5rem;
            background: none;
            -webkit-background-clip: unset;
            color: #d4a0ae;
            opacity: 0.7;
        }

        .game-header h1::after {
            content: "🌸";
            font-size: 1.6rem;
            margin-left: 0.5rem;
            background: none;
            -webkit-background-clip: unset;
            color: #d4a0ae;
            opacity: 0.7;
        }

        .game-header p {
            color: rgba(200, 170, 180, 0.7);
            font-size: 0.8rem;
            font-style: italic;
        }

        .stats {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(0, 0, 0, 0.35);
            padding: 0.7rem 1.2rem;
            border-radius: 3rem;
            margin-bottom: 1.5rem;
            flex-wrap: wrap;
            gap: 0.7rem;
            border: 1px solid rgba(180, 120, 140, 0.2);
            backdrop-filter: blur(4px);
        }

        .stat-card {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            background: rgba(180, 120, 140, 0.12);
            padding: 0.35rem 0.9rem;
            border-radius: 2rem;
            font-weight: 500;
            color: #d4b0bc;
            border: 1px solid rgba(180, 120, 140, 0.2);
        }

        .stat-card i {
            font-size: 1.1rem;
        }

        .stat-value {
            font-size: 1.3rem;
            font-weight: 700;
            color: #e8b4c0;
            min-width: 2.2rem;
            text-align: center;
        }

        .new-game-btn {
            background: linear-gradient(135deg, #b88498, #a87284);
            border: none;
            padding: 0.45rem 1.1rem;
            border-radius: 2rem;
            color: white;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            gap: 0.5rem;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
        }

        .new-game-btn:hover {
            transform: scale(1.02);
            background: linear-gradient(135deg, #c490a0, #b88498);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
        }

        .new-game-btn:active {
            transform: scale(0.98);
        }

        /* Сетка карточек */
        .cards-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 0.75rem;
            margin-bottom: 1.5rem;
        }

        /* Карточка - приглушённые цвета */
        .card {
            aspect-ratio: 1 / 1;
            background: linear-gradient(145deg, #2d2438, #241e30);
            border-radius: 1rem;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            transform-style: preserve-3d;
            position: relative;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3), 0 0 0 1px rgba(180, 120, 140, 0.15);
        }

        .card .card-front,
        .card .card-back {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            border-radius: 1rem;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .card .card-front {
            background: linear-gradient(145deg, #f5eef2, #f0e6ec);
            transform: rotateY(180deg);
            font-size: 2.5rem;
        }

        .card .card-back {
            background: linear-gradient(145deg, #b88498, #a06e82);
            transform: rotateY(0deg);
            font-size: 1.8rem;
            color: rgba(255, 255, 255, 0.8);
            position: relative;
            overflow: hidden;
        }

        .card .card-back::before {
            content: "🌸";
            position: absolute;
            font-size: 2.5rem;
            opacity: 0.15;
        }

        .card .card-back::after {
            content: "✨";
            position: absolute;
            font-size: 1.8rem;
            opacity: 0.12;
            bottom: 10%;
            right: 10%;
        }

        /* Анимация переворота */
        .card {
            transform-style: preserve-3d;
            transition: transform 0.4s ease;
        }

        .card.flipped {
            transform: rotateY(180deg);
        }

        .card.matched {
            cursor: default;
            filter: drop-shadow(0 0 6px rgba(180, 120, 140, 0.4));
            animation: pulseNeon 2s infinite;
        }

        .card.matched .card-front {
            background: linear-gradient(145deg, #f0e6ec, #e8dce4);
        }

        /* Сообщение о победе */
        .victory-message {
            text-align: center;
            background: linear-gradient(135deg, #b88498, #a06e82);
            padding: 0.9rem;
            border-radius: 2rem;
            margin-top: 1rem;
            font-weight: 600;
            font-size: 1rem;
            animation: victoryPulse 0.6s ease;
            color: white;
        }

        @keyframes victoryPulse {
            0% {
                transform: scale(0.9);
                opacity: 0;
            }
            100% {
                transform: scale(1);
                opacity: 1;
            }
        }

        /* Адаптив */
        @media (max-width: 550px) {
            .game-container {
                padding: 1rem;
            }
            .cards-grid {
                gap: 0.5rem;
            }
            .card .card-front {
                font-size: 1.8rem;
            }
            .stat-card {
                padding: 0.25rem 0.7rem;
                font-size: 0.8rem;
            }
            .stat-value {
                font-size: 1rem;
            }
            .game-header h1 {
                font-size: 1.4rem;
            }
            .game-header h1::before,
            .game-header h1::after {
                font-size: 1.1rem;
            }
        }

        @media (max-width: 450px) {
            .cards-grid {
                grid-template-columns: repeat(4, 1fr);
                gap: 0.4rem;
            }
            .card .card-front {
                font-size: 1.4rem;
            }
            .stats {
                flex-direction: column;
            }
        }

        footer {
            text-align: center;
            margin-top: 1rem;
            font-size: 0.7rem;
            color: rgba(200, 170, 180, 0.45);
        }
    </style>
</head>
<body>

<!-- Лепестки сакуры -->
<div class="sakura" id="sakuraContainer"></div>

<div class="game-container">
    <div class="game-header">
        <h1>Memory Match</h1>
        <p>✨ 心の記憶を試せ ✨<br>Испытай память сердца</p>
    </div>

    <div class="stats">
        <div class="stat-card">
            <span>🎴</span>
            <span>Попытки:</span>
            <span class="stat-value" id="attempts">0</span>
        </div>
        <div class="stat-card">
            <span>🌸</span>
            <span>Найдено:</span>
            <span class="stat-value" id="matches">0</span>
            <span>/ <span id="totalPairs">8</span></span>
        </div>
        <button class="new-game-btn" id="newGameBtn">
            🔄 Новая игра
        </button>
    </div>

    <div class="cards-grid" id="cardsGrid"></div>
    <div id="messageArea"></div>
    <footer>🌸 Нажми на карточку — найди пару — тренируй память 🌸</footer>
</div>

<script>
    // Аниме-эмодзи для карточек (8 пар)
    const ANIME_ICONS = [
        '🐱‍👤', // ниндзя-кот
        '🐉',   // дракон
        '🗡️',   // меч
        '🍜',   // рамен
        '🌸',   // сакура
        '🎴',   // японская карта
        '⛩️',   // тории
        '🎌',   // флаг Японии
    ];
    
    const PAIR_COUNT = 8;
    const USED_ICONS = ANIME_ICONS.slice(0, PAIR_COUNT);
    
    let gameCards = [];
    let attempts = 0;
    let matches = 0;
    let lockBoard = false;
    let firstCard = null;
    let secondCard = null;
    let timeoutId = null;

    const cardsGrid = document.getElementById('cardsGrid');
    const attemptsSpan = document.getElementById('attempts');
    const matchesSpan = document.getElementById('matches');
    const totalPairsSpan = document.getElementById('totalPairs');
    const messageArea = document.getElementById('messageArea');
    const newGameBtn = document.getElementById('newGameBtn');

    totalPairsSpan.textContent = PAIR_COUNT;

    // Создание лепестков сакуры (более редкие и бледные)
    function createSakuraPetals() {
        const container = document.getElementById('sakuraContainer');
        for (let i = 0; i < 20; i++) {
            const petal = document.createElement('div');
            petal.className = 'sakura-petal';
            const size = Math.random() * 10 + 5;
            petal.style.width = size + 'px';
            petal.style.height = size + 'px';
            petal.style.left = Math.random() * 100 + '%';
            petal.style.animationDuration = Math.random() * 10 + 8 + 's';
            petal.style.animationDelay = Math.random() * 15 + 's';
            petal.style.opacity = Math.random() * 0.2 + 0.1;
            container.appendChild(petal);
        }
    }

    // Инициализация игры
    function initGame() {
        if (timeoutId) {
            clearTimeout(timeoutId);
            timeoutId = null;
        }
        lockBoard = false;
        firstCard = null;
        secondCard = null;
        
        let deck = [];
        for (let i = 0; i < USED_ICONS.length; i++) {
            deck.push({
                id: Math.random(),
                icon: USED_ICONS[i],
                matched: false,
                flipped: false,
                element: null
            });
            deck.push({
                id: Math.random(),
                icon: USED_ICONS[i],
                matched: false,
                flipped: false,
                element: null
            });
        }
        
        // Перемешивание
        for (let i = deck.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [deck[i], deck[j]] = [deck[j], deck[i]];
        }
        
        gameCards = deck;
        attempts = 0;
        matches = 0;
        updateStats();
        clearMessage();
        renderBoard();
    }

    function updateStats() {
        attemptsSpan.textContent = attempts;
        matchesSpan.textContent = matches;
    }

    function clearMessage() {
        messageArea.innerHTML = '';
    }

    function showVictory() {
        messageArea.innerHTML = `
            <div class="victory-message">
                🌟 おめでとう！ 🌟<br>
                Поздравляю! Ты справился за ${attempts} попыток!<br>
                ✨ Твоя память достойна самурая! ✨
            </div>
        `;
    }

    function checkWin() {
        if (matches === PAIR_COUNT) {
            showVictory();
        }
    }

    function renderBoard() {
        cardsGrid.innerHTML = '';
        gameCards.forEach((card, index) => {
            const cardDiv = document.createElement('div');
            cardDiv.className = 'card';
            if (card.flipped || card.matched) {
                cardDiv.classList.add('flipped');
            }
            if (card.matched) {
                cardDiv.classList.add('matched');
            }
            
            const front = document.createElement('div');
            front.className = 'card-front';
            front.textContent = card.icon;
            
            const back = document.createElement('div');
            back.className = 'card-back';
            back.innerHTML = '✨';
            
            cardDiv.appendChild(front);
            cardDiv.appendChild(back);
            
            cardDiv.addEventListener('click', (e) => {
                e.stopPropagation();
                if (lockBoard) return;
                if (card.matched) return;
                if (card.flipped) return;
                if (firstCard && secondCard) return;
                
                openCard(index);
            });
            
            card.element = cardDiv;
            cardsGrid.appendChild(cardDiv);
        });
    }

    function openCard(index) {
        const card = gameCards[index];
        if (card.flipped || card.matched) return;
        
        card.flipped = true;
        updateCardUI(card);
        
        if (firstCard === null) {
            firstCard = { index, card };
        } 
        else if (secondCard === null && firstCard.index !== index) {
            secondCard = { index, card };
            attempts++;
            updateStats();
            checkMatch();
        }
    }

    function checkMatch() {
        const card1 = firstCard.card;
        const card2 = secondCard.card;
        
        if (card1.icon === card2.icon) {
            card1.matched = true;
            card2.matched = true;
            matches++;
            updateStats();
            
            updateCardUI(card1);
            updateCardUI(card2);
            
            firstCard = null;
            secondCard = null;
            
            checkWin();
        } else {
            lockBoard = true;
            timeoutId = setTimeout(() => {
                if (card1 && !card1.matched) {
                    card1.flipped = false;
                    updateCardUI(card1);
                }
                if (card2 && !card2.matched) {
                    card2.flipped = false;
                    updateCardUI(card2);
                }
                
                firstCard = null;
                secondCard = null;
                lockBoard = false;
                timeoutId = null;
            }, 700);
        }
    }

    function updateCardUI(card) {
        if (card.element) {
            if (card.flipped || card.matched) {
                card.element.classList.add('flipped');
            } else {
                card.element.classList.remove('flipped');
            }
            if (card.matched) {
                card.element.classList.add('matched');
            } else {
                card.element.classList.remove('matched');
            }
        }
    }

    function resetGame() {
        if (timeoutId) {
            clearTimeout(timeoutId);
            timeoutId = null;
        }
        firstCard = null;
        secondCard = null;
        lockBoard = false;
        initGame();
    }

    newGameBtn.addEventListener('click', () => {
        resetGame();
    });

    // Запускаем
    createSakuraPetals();
    initGame();
</script>
</body>
</html>
