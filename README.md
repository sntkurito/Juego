<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rescate Matemático: La Princesa de los Números</title>
    <script src="https://cdn.jsdelivr.net/npm/phaser@3.60.0/dist/phaser.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Comic Sans MS', cursive, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
            overflow-x: hidden;
        }
        
        .container {
            max-width: 1000px;
            width: 100%;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 20px;
        }
        
        header {
            text-align: center;
            margin-bottom: 20px;
            width: 100%;
        }
        
        h1 {
            font-size: 3.5rem;
            margin-bottom: 10px;
            text-shadow: 4px 4px 0 #000, 8px 8px 0 rgba(0,0,0,0.2);
            background: linear-gradient(to right, #ff9a9e, #fad0c4, #fad0c4, #a1c4fd);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: titleGlow 3s infinite alternate;
        }
        
        @keyframes titleGlow {
            0% { filter: drop-shadow(0 0 5px #ff9a9e); }
            100% { filter: drop-shadow(0 0 20px #a1c4fd); }
        }
        
        .subtitle {
            font-size: 1.3rem;
            margin-bottom: 20px;
            text-align: center;
            max-width: 800px;
            text-shadow: 2px 2px 0 #000;
        }
        
        #game-container {
            width: 900px;
            height: 520px;
            border: 8px solid #2c3e50;
            border-radius: 15px;
            box-shadow: 0 0 40px rgba(0, 0, 0, 0.6);
            overflow: hidden;
            position: relative;
            background: #1a1a2e;
        }
        
        .stats {
            display: flex;
            justify-content: space-between;
            width: 900px;
            background: rgba(0, 0, 0, 0.8);
            padding: 15px 25px;
            border-radius: 15px;
            margin-bottom: 10px;
            border: 3px solid #f8c291;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }
        
        .stat-item {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        
        .stat-label {
            font-size: 1rem;
            color: #f8c291;
            text-shadow: 1px 1px 0 #000;
        }
        
        .stat-value {
            font-size: 1.8rem;
            font-weight: bold;
            color: #ffffff;
            text-shadow: 2px 2px 0 #000;
        }
        
        .controls {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            width: 900px;
            margin-top: 20px;
        }
        
        .card {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 25px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
            border: 2px solid rgba(255, 255, 255, 0.2);
        }
        
        .card h2 {
            margin-bottom: 20px;
            color: #f8c291;
            border-bottom: 3px solid #f8c291;
            padding-bottom: 10px;
            text-shadow: 2px 2px 0 #000;
            font-size: 1.8rem;
        }
        
        .instructions {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }
        
        .instruction-item {
            display: flex;
            align-items: center;
            gap: 15px;
            padding: 8px;
            background: rgba(0, 0, 0, 0.2);
            border-radius: 10px;
        }
        
        .key {
            background: linear-gradient(145deg, #e15f41, #f8c291);
            color: white;
            padding: 8px 15px;
            border-radius: 8px;
            font-weight: bold;
            min-width: 50px;
            text-align: center;
            border: 2px solid #ffffff;
            box-shadow: 0 4px 0 #000;
            font-size: 1.1rem;
        }
        
        .btn {
            background: linear-gradient(to right, #e15f41, #f8c291);
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1.3rem;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-top: 15px;
            box-shadow: 0 6px 0 #e15f41, 0 10px 20px rgba(0, 0, 0, 0.3);
            text-shadow: 2px 2px 0 #000;
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 0 #e15f41, 0 12px 25px rgba(0, 0, 0, 0.4);
        }
        
        .btn:active {
            transform: translateY(2px);
            box-shadow: 0 3px 0 #e15f41, 0 5px 15px rgba(0, 0, 0, 0.3);
        }
        
        .screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: rgba(26, 26, 46, 0.95);
            z-index: 100;
            padding: 30px;
            text-align: center;
        }
        
        .hidden {
            display: none;
        }
        
        .boss-fight {
            background: rgba(225, 95, 65, 0.95);
        }
        
        .dialog {
            background: linear-gradient(145deg, #f8c291, #ff9ff3);
            color: #2c3e50;
            padding: 30px;
            border-radius: 20px;
            max-width: 600px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.5);
            position: relative;
            margin-top: 20px;
            border: 5px solid #e15f41;
        }
        
        .question {
            font-size: 2.5rem;
            margin: 20px 0;
            font-weight: bold;
            text-shadow: 2px 2px 0 rgba(255,255,255,0.5);
        }
        
        .answer-input {
            padding: 12px 20px;
            font-size: 1.5rem;
            border: 4px solid #2c3e50;
            border-radius: 12px;
            width: 180px;
            text-align: center;
            margin: 15px;
            font-weight: bold;
            background: rgba(255,255,255,0.9);
            box-shadow: inset 0 3px 5px rgba(0,0,0,0.2);
        }
        
        .feedback {
            margin-top: 20px;
            font-weight: bold;
            min-height: 30px;
            font-size: 1.5rem;
        }
        
        .correct {
            color: #27ae60;
            text-shadow: 1px 1px 0 #fff;
        }
        
        .incorrect {
            color: #e74c3c;
            text-shadow: 1px 1px 0 #fff;
        }
        
        .level-complete {
            background: rgba(46, 204, 113, 0.95);
        }
        
        .countdown {
            font-size: 6rem;
            font-weight: bold;
            color: #f8c291;
            text-shadow: 0 0 20px #e15f41, 0 0 30px #f8c291;
            animation: countdownPulse 1s infinite;
        }
        
        @keyframes countdownPulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.3); }
            100% { transform: scale(1); }
        }
        
        .world-map {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin: 20px 0;
            flex-wrap: wrap;
        }
        
        .world-node {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 1.2rem;
            cursor: pointer;
            transition: all 0.3s;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }
        
        .world-node.completed {
            background: #27ae60;
        }
        
        .world-node.current {
            background: #f8c291;
            color: #2c3e50;
            animation: pulse 1.5s infinite;
        }
        
        .world-node.locked {
            background: #7f8c8d;
            cursor: not-allowed;
        }

        .timer {
            font-size: 3rem;
            font-weight: bold;
            color: #e74c3c;
            text-shadow: 2px 2px 0 #000;
            margin: 10px 0;
            animation: timerPulse 1s infinite;
        }

        @keyframes timerPulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }

        .timer-warning {
            color: #e74c3c;
            animation: timerPulse 0.5s infinite;
        }
        
        @media (max-width: 950px) {
            #game-container, .stats, .controls {
                width: 95%;
            }
            
            .controls {
                grid-template-columns: 1fr;
            }
            
            h1 {
                font-size: 2.5rem;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>RESCATE MATEMÁTICO</h1>
            <p class="subtitle">¡La Princesa de los Números ha sido secuestrada! Resuelve problemas matemáticos, derrota enemigos y rescata a la Diosa Matemática.</p>
        </header>
        
        <div class="stats">
            <div class="stat-item">
                <div class="stat-label">MUNDO</div>
                <div class="stat-value" id="level-display">1-1</div>
            </div>
            <div class="stat-item">
                <div class="stat-label">VIDAS</div>
                <div class="stat-value" id="lives-display">3</div>
            </div>
            <div class="stat-item">
                <div class="stat-label">PUNTOS</div>
                <div class="stat-value" id="score-display">0</div>
            </div>
            <div class="stat-item">
                <div class="stat-label">ENEMIGOS</div>
                <div class="stat-value" id="enemies-display">0/8</div>
            </div>
        </div>
        
        <div id="game-container">
            <!-- El juego se cargará aquí -->
        </div>
        
        <div class="controls">
            <div class="card">
                <h2>CONTROLES DEL HÉROE</h2>
                <div class="instructions">
                    <div class="instruction-item">
                        <div class="key">← →</div>
                        <div>Correr izquierda/derecha</div>
                    </div>
                    <div class="instruction-item">
                        <div class="key">↑ / W</div>
                        <div>Saltar</div>
                    </div>
                    <div class="instruction-item">
                        <div class="key">↓ / S</div>
                        <div>Agacharse</div>
                    </div>
                    <div class="instruction-item">
                        <div class="key">ESPACIO</div>
                        <div>Saltar (alternativo)</div>
                    </div>
                    <div class="instruction-item">
                        <div class="key">SHIFT</div>
                        <div>Correr rápido</div>
                    </div>
                </div>
            </div>
            
            <div class="card">
                <h2>MUNDOS MATEMÁTICOS</h2>
                <div class="world-map">
                    <div class="world-node completed">1-1</div>
                    <div class="world-node current">1-2</div>
                    <div class="world-node locked">1-3</div>
                    <div class="world-node locked">1-4</div>
                    <div class="world-node locked">2-1</div>
                    <div class="world-node locked">2-2</div>
                    <div class="world-node locked">2-3</div>
                    <div class="world-node locked">CASTILLO</div>
                </div>
                <p>Derrota 8 enemigos por mundo resolviendo problemas matemáticos.</p>
                <p style="color: #f8c291; margin-top: 10px;">¡Tienes 60 segundos para responder cada problema!</p>
                <button id="start-btn" class="btn">¡INICIAR AVENTURA!</button>
            </div>
        </div>
    </div>
    
    <!-- Pantallas de UI -->
    <div id="start-screen" class="screen">
        <h1>RESCATE MATEMÁTICO</h1>
        <p>¡La malvada Reina de la Ignorancia ha secuestrado a la Princesa Matemática!</p>
        <p>Solo tú, con tu ingenio matemático, puedes rescatarla y restaurar el orden en el Reino de los Números.</p>
        <button id="start-game-btn" class="btn">RESCATAR PRINCESA</button>
    </div>
    
    <div id="countdown-screen" class="screen hidden">
        <div class="countdown" id="countdown-number">3</div>
        <p>¡MUNDO <span id="world-number">1-1</span>!</p>
    </div>
    
    <div id="math-fight-screen" class="screen hidden boss-fight">
        <h2>¡DESAFÍO MATEMÁTICO!</h2>
        <p>Resuelve correctamente para derrotar al enemigo</p>
        <div class="timer" id="math-timer">60</div>
        <div class="dialog">
            <div id="enemy-name" style="font-size: 1.8rem; font-weight: bold;">ENEMIGO MATEMÁTICO</div>
            <div class="question" id="math-question">7 × 8 = ?</div>
            <div>
                <input type="text" id="answer-input" class="answer-input" autocomplete="off" maxlength="3">
                <button id="submit-answer" class="btn">RESOLVER</button>
            </div>
            <div class="feedback" id="answer-feedback"></div>
            <div id="difficulty-indicator" style="margin-top: 15px; font-weight: bold;">Dificultad: Fácil</div>
        </div>
    </div>
    
    <div id="level-complete-screen" class="screen hidden level-complete">
        <h2>¡MUNDO COMPLETADO!</h2>
        <p>Has derrotado a todos los enemigos de este mundo.</p>
        <button id="next-level-btn" class="btn">SIGUIENTE MUNDO</button>
    </div>
    
    <div id="game-over-screen" class="screen hidden">
        <h2>¡GAME OVER!</h2>
        <p>Te has quedado sin vidas. La Princesa sigue cautiva...</p>
        <p>Puntuación: <span id="final-score" style="color: #f8c291; font-size: 2rem;">0</span></p>
        <button id="restart-btn" class="btn">REINTENTAR</button>
    </div>
    
    <div id="victory-screen" class="screen hidden level-complete">
        <h1>¡FELICIDADES!</h1>
        <p>Has rescatado a la Princesa Matemática y salvado el Reino de los Números.</p>
        <p>Tu puntuación final: <span id="victory-score" style="color: #f8c291; font-size: 2.5rem;">0</span></p>
        <button id="play-again-btn" class="btn">JUGAR DE NUEVO</button>
    </div>

    <script>
        // Variables globales del juego
        let game;
        let player;
        let platforms;
        let enemies;
        let coins;
        let flag;
        let cursors;
        let spaceKey;
        let shiftKey;
        let downKey;
        let sKey;
        let currentWorld = '1-1';
        let lives = 3;
        let score = 0;
        let enemiesDefeated = 0;
        let enemiesToDefeat = 8;
        let currentEnemy = null;
        let currentQuestions = [];
        let currentQuestionIndex = 0;
        let enemyAttackCooldown = 0;
        let gameStarted = false;
        let worldCompleted = false;
        let canCollectCoins = true;
        let enemyChaseSpeed = 80;
        let isCrouching = false;
        let mathTimer = 60;
        let timerInterval = null;
        let gamePaused = false;

        // Configuración de mundos
        const worlds = {
            '1-1': { background: 0x74b9ff, platformColor: 0x00b894, enemyColor: 0xe17055 },
            '1-2': { background: 0xa29bfe, platformColor: 0xfd79a8, enemyColor: 0xfdcb6e },
            '1-3': { background: 0x55efc4, platformColor: 0x81ecec, enemyColor: 0x546de5 },
            '1-4': { background: 0xff7675, platformColor: 0xfdcb6e, enemyColor: 0xa29bfe },
            '2-1': { background: 0xf368e0, platformColor: 0xff9ff3, enemyColor: 0xf53b57 },
            '2-2': { background: 0x0abde3, platformColor: 0x10ac84, enemyColor: 0xee5a24 },
            '2-3': { background: 0x00d2d3, platformColor: 0x54a0ff, enemyColor: 0x5f27cd },
            'CASTILLO': { background: 0xff6b6b, platformColor: 0x4834d4, enemyColor: 0x130f40 }
        };

        // Configuración del juego Phaser
        const config = {
            type: Phaser.AUTO,
            width: 900,
            height: 520,
            parent: 'game-container',
            physics: {
                default: 'arcade',
                arcade: {
                    gravity: { y: 1000 },
                    debug: false
                }
            },
            scene: {
                preload: preload,
                create: create,
                update: update
            }
        };

        // Inicializar el juego cuando se hace clic en el botón
        document.getElementById('start-game-btn').addEventListener('click', startGameWithCountdown);
        document.getElementById('start-btn').addEventListener('click', startGameWithCountdown);

        function startGameWithCountdown() {
            if (!gameStarted) {
                document.getElementById('start-screen').classList.add('hidden');
                document.getElementById('countdown-screen').classList.remove('hidden');
                document.getElementById('world-number').textContent = currentWorld;
                
                let countdown = 3;
                const countdownElement = document.getElementById('countdown-number');
                countdownElement.textContent = countdown;
                
                const countdownInterval = setInterval(() => {
                    countdown--;
                    countdownElement.textContent = countdown;
                    
                    if (countdown <= 0) {
                        clearInterval(countdownInterval);
                        document.getElementById('countdown-screen').classList.add('hidden');
                        startGame();
                    }
                }, 1000);
            }
        }

        function startGame() {
            if (!gameStarted) {
                game = new Phaser.Game(config);
                gameStarted = true;
            }
        }

        // Funciones del juego Phaser
        function preload() {
            // No necesitamos cargar recursos externos, crearemos gráficos programáticamente
        }

        function create() {
            const world = worlds[currentWorld];
            
            // Inicializar grupos primero
            platforms = this.physics.add.staticGroup();
            enemies = this.physics.add.group();
            coins = this.physics.add.group();
            
            // Crear texturas programáticamente
            createTextures.call(this, world);
            
            // Crear fondos según el mundo
            createBackground.call(this, world);
            
            // Crear plataformas según el mundo - MAPA MÁS FÁCIL
            createPlatforms.call(this, world);
            
            // Crear jugador (héroe)
            player = this.physics.add.sprite(100, 300, 'player');
            player.setBounce(0.2);
            player.setCollideWorldBounds(true);
            player.originalHeight = 48; // Guardar altura original
            
            // Crear enemigos - AHORA TE PERSIGUEN
            createEnemies.call(this, world);
            
            // Crear monedas
            createCoins.call(this);
            
            // Crear bandera final
            createFlag.call(this);
            
            // Configurar colisiones
            this.physics.add.collider(player, platforms);
            this.physics.add.collider(enemies, platforms);
            
            // Configurar superposiciones - MODIFICADO: enemigos inician combate automático
            this.physics.add.overlap(player, enemies, startEnemyFight, null, this);
            this.physics.add.overlap(player, coins, collectCoin, null, this);
            this.physics.add.overlap(player, flag, reachFlag, null, this);
            
            // Configurar controles - AGREGADO TECLA PARA AGACHARSE
            cursors = this.input.keyboard.createCursorKeys();
            spaceKey = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.SPACE);
            shiftKey = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.SHIFT);
            downKey = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.DOWN);
            sKey = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.S);
            
            // Configurar cámaras para seguir al jugador
            this.cameras.main.startFollow(player);
            this.cameras.main.setBounds(0, 0, 1200, 520);
            
            // Efecto de entrada del jugador
            this.tweens.add({
                targets: player,
                scaleX: 1.2,
                scaleY: 1.2,
                duration: 300,
                yoyo: true,
                repeat: 1
            });
            
            // Actualizar UI
            updateUI();
        }

        function createTextures(world) {
            // Crear textura para el jugador (héroe) - posición normal
            const playerGraphics = this.make.graphics({ x: 0, y: 0 }, false);
            
            // Cuerpo del héroe (camiseta roja)
            playerGraphics.fillStyle(0xe74c3c, 1);
            playerGraphics.fillRoundedRect(0, 0, 32, 48, 6);
            
            // Pantalones (azules)
            playerGraphics.fillStyle(0x3498db, 1);
            playerGraphics.fillRect(0, 30, 32, 18);
            
            // Cara
            playerGraphics.fillStyle(0xFFEAA7, 1);
            playerGraphics.fillCircle(16, 15, 10);
            
            // Ojos
            playerGraphics.fillStyle(0x2c3e50, 1);
            playerGraphics.fillCircle(12, 13, 2);
            playerGraphics.fillCircle(20, 13, 2);
            
            playerGraphics.generateTexture('player', 32, 48);
            playerGraphics.destroy();
            
            // Crear textura para el jugador agachado
            const playerCrouchGraphics = this.make.graphics({ x: 0, y: 0 }, false);
            
            // Cuerpo del héroe agachado (más ancho y bajo)
            playerCrouchGraphics.fillStyle(0xe74c3c, 1);
            playerCrouchGraphics.fillRoundedRect(0, 0, 38, 28, 4);
            
            // Pantalones (azules)
            playerCrouchGraphics.fillStyle(0x3498db, 1);
            playerCrouchGraphics.fillRect(0, 18, 38, 10);
            
            // Cara (más baja)
            playerCrouchGraphics.fillStyle(0xFFEAA7, 1);
            playerCrouchGraphics.fillCircle(19, 10, 8);
            
            // Ojos
            playerCrouchGraphics.fillStyle(0x2c3e50, 1);
            playerCrouchGraphics.fillCircle(15, 9, 2);
            playerCrouchGraphics.fillCircle(23, 9, 2);
            
            playerCrouchGraphics.generateTexture('player_crouch', 38, 28);
            playerCrouchGraphics.destroy();
            
            // Crear textura para plataformas
            const groundGraphics = this.make.graphics({ x: 0, y: 0 }, false);
            groundGraphics.fillStyle(world.platformColor, 1);
            groundGraphics.fillRect(0, 0, 50, 20);
            groundGraphics.lineStyle(2, 0x2c3e50, 1);
            groundGraphics.strokeRect(0, 0, 50, 20);
            groundGraphics.generateTexture('ground', 50, 20);
            groundGraphics.destroy();
            
            // Crear texturas para enemigos básicos
            const enemyGraphics = this.make.graphics({ x: 0, y: 0 }, false);
            
            // Enemigo básico
            enemyGraphics.fillStyle(world.enemyColor, 1);
            enemyGraphics.fillEllipse(20, 20, 15, 10);
            enemyGraphics.fillStyle(0x2c3e50, 1);
            enemyGraphics.fillEllipse(15, 18, 3, 3);
            enemyGraphics.fillEllipse(25, 18, 3, 3);
            enemyGraphics.generateTexture('enemy_basic', 40, 30);
            enemyGraphics.destroy();
            
            // Enemigo intermedio
            const enemyGraphics2 = this.make.graphics({ x: 0, y: 0 }, false);
            enemyGraphics2.fillStyle(world.enemyColor, 1);
            enemyGraphics2.fillEllipse(20, 20, 18, 12);
            enemyGraphics2.fillStyle(0x2c3e50, 1);
            enemyGraphics2.fillEllipse(15, 18, 3, 3);
            enemyGraphics2.fillEllipse(25, 18, 3, 3);
            enemyGraphics2.generateTexture('enemy_intermediate', 40, 30);
            enemyGraphics2.destroy();
            
            // Enemigo avanzado
            const enemyGraphics3 = this.make.graphics({ x: 0, y: 0 }, false);
            enemyGraphics3.fillStyle(world.enemyColor, 1);
            enemyGraphics3.fillEllipse(20, 20, 20, 15);
            enemyGraphics3.fillStyle(0x2c3e50, 1);
            enemyGraphics3.fillEllipse(15, 18, 3, 3);
            enemyGraphics3.fillEllipse(25, 18, 3, 3);
            enemyGraphics3.generateTexture('enemy_advanced', 40, 30);
            enemyGraphics3.destroy();
            
            // Moneda
            const coinGraphics = this.make.graphics({ x: 0, y: 0 }, false);
            coinGraphics.fillStyle(0xf1c40f, 1);
            coinGraphics.fillCircle(10, 10, 8);
            coinGraphics.lineStyle(2, 0xf39c12, 1);
            coinGraphics.strokeCircle(10, 10, 8);
            coinGraphics.generateTexture('coin', 20, 20);
            coinGraphics.destroy();
            
            // Bandera
            const flagGraphics = this.make.graphics({ x: 0, y: 0 }, false);
            flagGraphics.fillStyle(0xe74c3c, 1);
            flagGraphics.fillRect(0, 0, 5, 40);
            flagGraphics.fillStyle(0x3498db, 1);
            flagGraphics.fillTriangle(5, 5, 5, 25, 25, 15);
            flagGraphics.generateTexture('flag', 30, 40);
            flagGraphics.destroy();
        }

        function createBackground(world) {
            // Fondo del mundo actual
            this.cameras.main.setBackgroundColor(world.background);
            
            // Añadir nubes decorativas
            for (let i = 0; i < 8; i++) {
                const x = Phaser.Math.Between(0, 900);
                const y = Phaser.Math.Between(50, 200);
                
                const cloud = this.add.ellipse(x, y, 80, 40, 0xffffff, 0.8);
                cloud.setScrollFactor(0.5);
            }
            
            // Añadir texto del mundo
            const worldText = this.add.text(450, 30, `MUNDO ${currentWorld}`, {
                fontSize: '28px',
                fill: '#FFFFFF',
                stroke: '#2c3e50',
                strokeThickness: 4
            });
            worldText.setScrollFactor(0);
            worldText.setOrigin(0.5);
        }

        function createPlatforms(world) {
            platforms = this.physics.add.staticGroup();
            
            // Plataforma base MÁS ANCHA para facilitar el movimiento
            platforms.create(450, 500, 'ground').setScale(20, 2).refreshBody();
            
            // PLATAFORMAS MÁS FÁCILES - diseño lineal y accesible
            const platformPositions = [
                // Plataforma inicial amplia
                {x: 200, y: 400, width: 6},
                {x: 500, y: 400, width: 6},
                {x: 800, y: 400, width: 6},
                
                // Plataformas medias - más bajas y accesibles
                {x: 350, y: 300, width: 4},
                {x: 650, y: 300, width: 4},
                
                // Plataformas altas - camino directo a la bandera
                {x: 200, y: 200, width: 3},
                {x: 450, y: 200, width: 3},
                {x: 700, y: 200, width: 3},
                
                // Plataformas para subir fácilmente
                {x: 300, y: 350, width: 2},
                {x: 600, y: 350, width: 2},
            ];
            
            platformPositions.forEach(platform => {
                platforms.create(platform.x, platform.y, 'ground')
                    .setScale(platform.width, 0.5)
                    .refreshBody();
            });
            
            // Plataformas móviles MÁS LENTAS y PREDECIBLES
            const movingPlatform1 = this.physics.add.sprite(400, 250, 'ground');
            movingPlatform1.setImmovable(true);
            movingPlatform1.body.setAllowGravity(false);
            movingPlatform1.setScale(2, 0.5);
            platforms.add(movingPlatform1);
            
            this.tweens.add({
                targets: movingPlatform1,
                x: 500,
                duration: 3000,
                yoyo: true,
                repeat: -1,
                ease: 'Sine.easeInOut'
            });
            
            const movingPlatform2 = this.physics.add.sprite(700, 150, 'ground');
            movingPlatform2.setImmovable(true);
            movingPlatform2.body.setAllowGravity(false);
            movingPlatform2.setScale(2, 0.5);
            platforms.add(movingPlatform2);
            
            this.tweens.add({
                targets: movingPlatform2,
                y: 200,
                duration: 2500,
                yoyo: true,
                repeat: -1,
                ease: 'Sine.easeInOut'
            });
        }

        function createEnemies(world) {
            enemies = this.physics.add.group();
            
            // Crear enemigos distribuidos estratégicamente - MENOS ENEMIGOS INICIALMENTE
            const enemyPositions = [
                {x: 300, y: 450, type: 'basic'},
                {x: 600, y: 450, type: 'basic'},
                {x: 800, y: 450, type: 'basic'},
                {x: 400, y: 300, type: 'intermediate'},
                {x: 700, y: 300, type: 'intermediate'},
                {x: 250, y: 200, type: 'advanced'},
                {x: 500, y: 200, type: 'advanced'},
                {x: 750, y: 200, type: 'advanced'},
            ];
            
            enemyPositions.forEach(pos => {
                const enemy = enemies.create(pos.x, pos.y, `enemy_${pos.type}`);
                enemy.setBounce(0.1);
                enemy.setCollideWorldBounds(true);
                enemy.enemyType = pos.type;
                enemy.health = 1;
                enemy.canAttack = true;
                enemy.lastDirectionChange = 0;
                
                // Velocidades diferentes según tipo
                let speed = 60;
                if (enemy.enemyType === 'intermediate') speed = 80;
                if (enemy.enemyType === 'advanced') speed = 100;
                
                enemy.setVelocityX(-speed);
            });
        }

        function createCoins() {
            coins = this.physics.add.group();
            
            // Crear muchas monedas en el camino fácil
            const coinPositions = [
                // Camino inferior
                {x: 150, y: 450}, {x: 250, y: 450}, {x: 350, y: 450}, {x: 450, y: 450},
                {x: 550, y: 450}, {x: 650, y: 450}, {x: 750, y: 450}, {x: 850, y: 450},
                
                // Camino medio
                {x: 200, y: 350}, {x: 300, y: 350}, {x: 400, y: 350}, {x: 500, y: 350},
                {x: 600, y: 350}, {x: 700, y: 350}, {x: 800, y: 350},
                
                // Camino superior
                {x: 150, y: 250}, {x: 250, y: 250}, {x: 350, y: 250}, {x: 450, y: 250},
                {x: 550, y: 250}, {x: 650, y: 250}, {x: 750, y: 250}, {x: 850, y: 250},
                
                // Plataformas móviles
                {x: 400, y: 200}, {x: 500, y: 200}, {x: 700, y: 150}, {x: 700, y: 200},
            ];
            
            coinPositions.forEach(pos => {
                const coin = coins.create(pos.x, pos.y, 'coin');
                coin.setBounce(0.3);
                coin.body.setAllowGravity(false);
                
                // Animación de flotación para monedas
                this.tweens.add({
                    targets: coin,
                    y: coin.y - 10,
                    duration: 1000,
                    yoyo: true,
                    repeat: -1,
                    ease: 'Sine.easeInOut'
                });
            });
        }

        function createFlag() {
            // Bandera al final del nivel - MÁS ACCESIBLE
            flag = this.physics.add.staticImage(880, 150, 'flag');
        }

        function update() {
            // Si el juego está pausado (durante combate matemático), no actualizar
            if (gamePaused) {
                return;
            }
            
            // Movimiento del jugador
            let speed = 200;
            
            // Correr con Shift
            if (shiftKey.isDown) {
                speed = 300;
            }
            
            // AGACHARSE - NUEVA FUNCIONALIDAD
            if ((downKey.isDown || sKey.isDown) && player.body.touching.down && !isCrouching) {
                isCrouching = true;
                player.setTexture('player_crouch');
                player.body.setSize(38, 28);
                player.setOffset(0, 20); // Ajustar offset para que quede bien en el suelo
                speed *= 0.5; // Moverse más lento cuando está agachado
            } else if ((!downKey.isDown && !sKey.isDown) && isCrouching) {
                isCrouching = false;
                player.setTexture('player');
                player.body.setSize(32, 48);
                player.setOffset(0, 0);
            }
            
            if (cursors.left.isDown && !isCrouching) {
                player.setVelocityX(-speed);
                player.setFlipX(true);
            } else if (cursors.right.isDown && !isCrouching) {
                player.setVelocityX(speed);
                player.setFlipX(false);
            } else if ((cursors.left.isDown || cursors.right.isDown) && isCrouching) {
                // Movimiento limitado cuando está agachado
                player.setVelocityX(cursors.left.isDown ? -speed : speed);
                player.setFlipX(cursors.left.isDown);
            } else {
                player.setVelocityX(0);
            }
            
            // Salto con flecha arriba o espacio (solo si no está agachado)
            if ((cursors.up.isDown || spaceKey.isDown) && player.body.touching.down && !isCrouching) {
                player.setVelocityY(-500);
            }
            
            // Enfriamiento de ataque
            if (enemyAttackCooldown > 0) {
                enemyAttackCooldown--;
            }
            
            // NUEVO: ENEMIGOS TE PERSIGUEN
            chasePlayer.call(this);
        }

        // NUEVA FUNCIÓN: Enemigos persiguen al jugador
        function chasePlayer() {
            const currentTime = this.time.now;
            
            enemies.getChildren().forEach(enemy => {
                if (enemy.active && enemy.canAttack) {
                    const distanceX = Math.abs(player.x - enemy.x);
                    const distanceY = Math.abs(player.y - enemy.y);
                    
                    // Si el jugador está cerca, perseguirlo
                    if (distanceX < 300 && distanceY < 200) {
                        let chaseSpeed = 80;
                        if (enemy.enemyType === 'intermediate') chaseSpeed = 100;
                        if (enemy.enemyType === 'advanced') chaseSpeed = 120;
                        
                        if (player.x < enemy.x) {
                            enemy.setVelocityX(-chaseSpeed);
                        } else {
                            enemy.setVelocityX(chaseSpeed);
                        }
                        
                        // Intentar saltar si el jugador está arriba
                        if (player.y < enemy.y - 50 && enemy.body.touching.down) {
                            enemy.setVelocityY(-400);
                        }
                    } else {
                        // Movimiento normal si el jugador está lejos
                        let normalSpeed = 60;
                        if (enemy.enemyType === 'intermediate') normalSpeed = 80;
                        if (enemy.enemyType === 'advanced') normalSpeed = 100;
                        
                        // Cambiar dirección ocasionalmente
                        if (currentTime - enemy.lastDirectionChange > 2000) {
                            if (Math.random() > 0.7) {
                                enemy.setVelocityX(-enemy.body.velocity.x);
                            }
                            enemy.lastDirectionChange = currentTime;
                        }
                    }
                }
            });
        }

        // NUEVA FUNCIÓN: Iniciar combate automático al tocar enemigo
        function startEnemyFight(player, enemy) {
            if (enemy.active && enemy.canAttack && enemyAttackCooldown === 0 && !gamePaused) {
                // PAUSAR EL JUEGO
                gamePaused = true;
                
                // Desactivar temporalmente el ataque del enemigo
                enemy.canAttack = false;
                enemyAttackCooldown = 60;
                
                // Detener movimiento temporalmente
                enemy.setVelocityX(0);
                player.setVelocityX(0);
                
                // Iniciar combate matemático con el enemigo
                startMathFight(enemy);
            }
        }

        function startMathFight(enemy) {
            // Determinar dificultad según tipo de enemigo
            let difficulty = 'Fácil';
            if (enemy.enemyType === 'intermediate') difficulty = 'Media';
            if (enemy.enemyType === 'advanced') difficulty = 'Difícil';
            
            // Generar problemas según dificultad
            currentQuestions = generateMathProblems(1, difficulty);
            currentQuestionIndex = 0;
            currentEnemy = enemy;
            
            // Configurar temporizador
            mathTimer = 60;
            document.getElementById('math-timer').textContent = mathTimer;
            document.getElementById('math-timer').className = 'timer';
            
            // Mostrar interfaz de combate
            const enemyNames = {
                'basic': 'Bicho Calculador',
                'intermediate': 'Tortuga Matemática', 
                'advanced': 'Planta de Ecuaciones'
            };
            
            document.getElementById('enemy-name').textContent = enemyNames[enemy.enemyType] || 'Enemigo Matemático';
            document.getElementById('difficulty-indicator').textContent = `Dificultad: ${difficulty}`;
            showMathQuestion();
            document.getElementById('math-fight-screen').classList.remove('hidden');
            document.getElementById('answer-input').focus();
            
            // Iniciar temporizador
            startTimer();
        }

        // NUEVA FUNCIÓN: Temporizador para problemas matemáticos
        function startTimer() {
            if (timerInterval) {
                clearInterval(timerInterval);
            }
            
            timerInterval = setInterval(() => {
                mathTimer--;
                document.getElementById('math-timer').textContent = mathTimer;
                
                // Cambiar color cuando queden 10 segundos
                if (mathTimer <= 10) {
                    document.getElementById('math-timer').className = 'timer timer-warning';
                }
                
                // Si se acaba el tiempo
                if (mathTimer <= 0) {
                    clearInterval(timerInterval);
                    timeUp();
                }
            }, 1000);
        }

        // NUEVA FUNCIÓN: Cuando se acaba el tiempo
        function timeUp() {
            document.getElementById('answer-feedback').textContent = '¡TIEMPO AGOTADO! -1 VIDA';
            document.getElementById('answer-feedback').className = 'feedback incorrect';
            lives--;
            updateUI();
            
            if (lives <= 0) {
                setTimeout(gameOver, 1000);
            } else {
                setTimeout(() => {
                    document.getElementById('math-fight-screen').classList.add('hidden');
                    if (currentEnemy && currentEnemy.active) {
                        currentEnemy.canAttack = true;
                    }
                    // Reactivar recolección de monedas y reanudar juego
                    canCollectCoins = true;
                    gamePaused = false;
                }, 1500);
            }
        }

        function collectCoin(player, coin) {
            if (canCollectCoins && coin.active && !gamePaused) {
                coin.disableBody(true, true);
                score += 100;
                updateUI();
                
                // Efecto visual de recolección
                const coinText = player.scene.add.text(coin.x, coin.y - 20, '+100', {
                    fontSize: '20px',
                    fill: '#f1c40f',
                    stroke: '#000',
                    strokeThickness: 3
                });
                
                // Animación del texto
                player.scene.tweens.add({
                    targets: coinText,
                    y: coinText.y - 50,
                    alpha: 0,
                    duration: 1000,
                    ease: 'Power2',
                    onComplete: () => {
                        coinText.destroy();
                    }
                });
                
                // Efecto de partículas
                const particles = player.scene.add.particles(coin.x, coin.y, 'coin', {
                    speed: 50,
                    scale: { start: 0.5, end: 0 },
                    blendMode: 'ADD',
                    lifespan: 500,
                    quantity: 3
                });
                
                setTimeout(() => {
                    particles.destroy();
                }, 500);
            }
        }

        function reachFlag(player, flag) {
            if (enemiesDefeated >= enemiesToDefeat && !worldCompleted && !gamePaused) {
                worldCompleted = true;
                score += 1000;
                
                // Verificar si es el castillo final
                if (currentWorld === 'CASTILLO') {
                    setTimeout(() => {
                        document.getElementById('victory-score').textContent = score;
                        document.getElementById('victory-screen').classList.remove('hidden');
                    }, 1000);
                } else {
                    setTimeout(() => {
                        document.getElementById('level-complete-screen').classList.remove('hidden');
                    }, 1000);
                }
                
                updateUI();
            }
        }

        function showMathQuestion() {
            document.getElementById('math-question').textContent = currentQuestions[currentQuestionIndex].question;
            document.getElementById('answer-input').value = '';
            document.getElementById('answer-feedback').textContent = '';
            document.getElementById('answer-feedback').className = 'feedback';
        }

        function generateMathProblems(count, difficulty) {
            const problems = [];
            const operations = ['+', '-', '*'];
            
            for (let i = 0; i < count; i++) {
                let a, b, operation, question, answer;
                
                // Ajustar dificultad
                let maxNumber = 10;
                if (difficulty === 'Media') maxNumber = 15;
                if (difficulty === 'Difícil') maxNumber = 20;
                
                operation = operations[Phaser.Math.Between(0, 2)];
                
                if (operation === '+') {
                    a = Phaser.Math.Between(1, maxNumber);
                    b = Phaser.Math.Between(1, maxNumber);
                    answer = a + b;
                    question = `${a} + ${b} = ?`;
                } else if (operation === '-') {
                    a = Phaser.Math.Between(5, maxNumber);
                    b = Phaser.Math.Between(1, a - 1);
                    answer = a - b;
                    question = `${a} - ${b} = ?`;
                } else {
                    a = Phaser.Math.Between(1, Math.min(8, Math.floor(maxNumber / 2)));
                    b = Phaser.Math.Between(1, Math.min(8, Math.floor(maxNumber / 2)));
                    answer = a * b;
                    question = `${a} × ${b} = ?`;
                }
                
                problems.push({ question, answer });
            }
            
            return problems;
        }

        // Configurar el botón de respuesta
        document.getElementById('submit-answer').addEventListener('click', checkAnswer);
        document.getElementById('answer-input').addEventListener('keyup', (event) => {
            if (event.key === 'Enter') {
                checkAnswer();
            }
        });

        function checkAnswer() {
            const userAnswer = parseInt(document.getElementById('answer-input').value);
            const correctAnswer = currentQuestions[currentQuestionIndex].answer;
            
            // Detener el temporizador
            if (timerInterval) {
                clearInterval(timerInterval);
            }
            
            if (userAnswer === correctAnswer) {
                // Respuesta correcta
                document.getElementById('answer-feedback').textContent = '¡CORRECTO!';
                document.getElementById('answer-feedback').className = 'feedback correct';
                
                // Derrotar enemigo
                setTimeout(() => {
                    if (currentEnemy && currentEnemy.active) {
                        currentEnemy.destroy();
                    }
                    document.getElementById('math-fight-screen').classList.add('hidden');
                    score += 200;
                    enemiesDefeated++;
                    updateUI();
                    
                    // Reactivar recolección de monedas y reanudar juego
                    canCollectCoins = true;
                    gamePaused = false;
                }, 1000);
            } else {
                // Respuesta incorrecta
                document.getElementById('answer-feedback').textContent = 'INCORRECTO -1 VIDA';
                document.getElementById('answer-feedback').className = 'feedback incorrect';
                lives--;
                updateUI();
                
                if (lives <= 0) {
                    setTimeout(gameOver, 1000);
                } else {
                    // Continuar con el mismo enemigo pero reactivar su ataque
                    setTimeout(() => {
                        document.getElementById('math-fight-screen').classList.add('hidden');
                        if (currentEnemy && currentEnemy.active) {
                            currentEnemy.canAttack = true;
                        }
                        // Reactivar recolección de monedas y reanudar juego
                        canCollectCoins = true;
                        gamePaused = false;
                    }, 1500);
                }
            }
        }

        function gameOver() {
            document.getElementById('final-score').textContent = score;
            document.getElementById('game-over-screen').classList.remove('hidden');
            gamePaused = true;
        }

        function updateUI() {
            document.getElementById('level-display').textContent = currentWorld;
            document.getElementById('lives-display').textContent = lives;
            document.getElementById('score-display').textContent = score;
            document.getElementById('enemies-display').textContent = `${enemiesDefeated}/${enemiesToDefeat}`;
        }

        // Configurar botones de UI
        document.getElementById('next-level-btn').addEventListener('click', () => {
            document.getElementById('level-complete-screen').classList.add('hidden');
            
            // Avanzar al siguiente mundo
            const worldOrder = ['1-1', '1-2', '1-3', '1-4', '2-1', '2-2', '2-3', 'CASTILLO'];
            const currentIndex = worldOrder.indexOf(currentWorld);
            if (currentIndex < worldOrder.length - 1) {
                currentWorld = worldOrder[currentIndex + 1];
            }
            
            // Resetear variables del nivel
            enemiesDefeated = 0;
            worldCompleted = false;
            canCollectCoins = true;
            gamePaused = false;
            
            // Recargar el nivel
            game.scene.scenes[0].scene.restart();
        });

        document.getElementById('restart-btn').addEventListener('click', () => {
            document.getElementById('game-over-screen').classList.add('hidden');
            resetGame();
            game.scene.scenes[0].scene.restart();
        });

        document.getElementById('play-again-btn').addEventListener('click', () => {
            document.getElementById('victory-screen').classList.add('hidden');
            resetGame();
            game.scene.scenes[0].scene.restart();
        });

        function resetGame() {
            currentWorld = '1-1';
            lives = 3;
            score = 0;
            enemiesDefeated = 0;
            worldCompleted = false;
            canCollectCoins = true;
            gamePaused = false;
            isCrouching = false;
            if (timerInterval) {
                clearInterval(timerInterval);
            }
        }
    </script>
</body>
</html>
