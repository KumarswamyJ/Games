<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pong Game</title>
    <style>
        body { display: flex; justify-content: center; align-items: center; height: 100vh; background-color: black; }
        canvas { border: 1px solid white; }
        #score {
            color: white;
            font-size: 2em;
            position: absolute;
            top: 10px;
            text-align: center;
            width: 100%;
        }
    </style>
</head>
<body>
    <div id="score">Player: 0 - AI: 0</div>
    <canvas id="pong" width="800" height="400"></canvas>
    <script>
        const canvas = document.getElementById('pong');
        const ctx = canvas.getContext('2d');
        
        // Create the pong paddle and ball
        const paddleWidth = 10, paddleHeight = 100;
        let player = { x: 0, y: canvas.height / 2 - paddleHeight / 2, width: paddleWidth, height: paddleHeight, color: 'white', score: 0 };
        let ai = { x: canvas.width - paddleWidth, y: canvas.height / 2 - paddleHeight / 2, width: paddleWidth, height: paddleHeight, color: 'white', score: 0 };
        let ball = { x: canvas.width / 2, y: canvas.height / 2, radius: 10, speed: 4, velocityX: 4, velocityY: 4 };

        // Draw function
        function drawRect(x, y, width, height, color) {
            ctx.fillStyle = color;
            ctx.fillRect(x, y, width, height);
        }

        function drawArc(x, y, radius, color) {
            ctx.fillStyle = color;
            ctx.beginPath();
            ctx.arc(x, y, radius, 0, Math.PI * 2, false);
            ctx.closePath();
            ctx.fill();
        }

        // Control function
        canvas.addEventListener('mousemove', movePaddle);
        canvas.addEventListener('keydown', keyDown);
        document.addEventListener('keyup', keyUp);

        function movePaddle(event) {
            let rect = canvas.getBoundingClientRect();
            player.y = event.clientY - rect.top - player.height / 2;
        }

        function keyDown(event) {
            if (event.key == 'ArrowUp' && player.y > 0) {
                player.y -= 20;
            }
            if (event.key == 'ArrowDown' && player.y < canvas.height - player.height) {
                player.y += 20;
            }
        }

        // Update function
        function update() {
            ball.x += ball.velocityX;
            ball.y += ball.velocityY;

            // Ball collision with top and bottom
            if (ball.y + ball.radius > canvas.height || ball.y - ball.radius < 0) {
                ball.velocityY = -ball.velocityY;
            }

            // Ball collision with paddles
            let playerPaddle = ball.x < canvas.width / 2 ? player : ai;
            if (ball.x - ball.radius < player.width && ball.y > player.y && ball.y < player.y + player.height) {
                ball.velocityX = -ball.velocityX;
            }
            if (ball.x + ball.radius > canvas.width - ai.width && ball.y > ai.y && ball.y < ai.y + ai.height) {
                ball.velocityX = -ball.velocityX;
            }

            // AI movement
            if (ball.y > ai.y + ai.height / 2) {
                ai.y += 5;
            } else {
                ai.y -= 5;
            }

            // Reset ball if out of bounds
            if (ball.x - ball.radius < 0) {
                ai.score++;
                resetBall();
            } else if (ball.x + ball.radius > canvas.width) {
                player.score++;
                resetBall();
            }
        }

        function resetBall() {
            ball.x = canvas.width / 2;
            ball.y = canvas.height / 2;
            ball.velocityX = -ball.velocityX;
        }

        // Render function
        function render() {
            drawRect(0, 0, canvas.width, canvas.height, 'black');
            drawRect(player.x, player.y, player.width, player.height, player.color);
            drawRect(ai.x, ai.y, ai.width, ai.height, ai.color);
            drawArc(ball.x, ball.y, ball.radius, 'white');
            document.getElementById('score').innerText = `Player: ${player.score} - AI: ${ai.score}`;
        }

        // Game loop
        function game() {
            update();
            render();
            requestAnimationFrame(game);
        }

        game();
    </script>
</body>
</html>
