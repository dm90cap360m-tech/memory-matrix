# memory-matrix
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Matrix Memory Game</title>

<style>
    *{
        margin:0;
        padding:0;
        box-sizing:border-box;
        font-family:Arial, Helvetica, sans-serif;
    }

    body{
        background:white;
        min-height:100vh;
        display:flex;
        justify-content:center;
        align-items:center;
        transition:background 0.6s ease;
    }

    .game-container{
        width:90%;
        max-width:850px;
        text-align:center;
    }

    h1{
        margin-bottom:10px;
        color:#3e2723;
    }

    .info{
        display:flex;
        justify-content:space-between;
        flex-wrap:wrap;
        gap:10px;
        margin-bottom:20px;
        font-size:18px;
        color:#3e2723;
        font-weight:bold;
    }

    .board{
        display:grid;
        gap:8px;
        background:#4e342e;
        padding:12px;
        border-radius:12px;
        box-shadow:0 0 15px rgba(0,0,0,0.3);
    }

    .tile{
        aspect-ratio:1/1;
        background:#6d4c41;
        border-radius:8px;
        cursor:pointer;
        transition:0.2s;
        user-select:none;
    }

    .tile:hover{
        transform:scale(1.03);
    }

    .tile.correct-show{
        background:#ffeb3b;
    }

    .tile.clicked-correct{
        background:#4caf50;
    }

    .tile.clicked-wrong{
        background:#f44336;
    }

    .message{
        margin-top:15px;
        font-size:20px;
        font-weight:bold;
        color:#3e2723;
    }

    button{
        margin-top:15px;
        padding:10px 20px;
        border:none;
        border-radius:8px;
        background:#3e2723;
        color:white;
        font-size:16px;
        cursor:pointer;
    }

    button:hover{
        background:#5d4037;
    }
</style>
</head>
<body>

<div class="game-container">

    <h1>Matrix Memory Game</h1>

    <div class="info">
        <div>Level: <span id="level">1</span></div>
        <div>Score: <span id="score">0</span></div>
        <div>Rank: <span id="rank">Extremely Easy</span></div>
        <div>Matrix: <span id="size">3 x 3</span></div>
    </div>

    <div class="board" id="board"></div>

    <div class="message" id="message">
        Memorize the highlighted tiles!
    </div>

    <button onclick="startGame()">Restart Game</button>

</div>

<script>
    const board = document.getElementById("board");
    const levelText = document.getElementById("level");
    const scoreText = document.getElementById("score");
    const rankText = document.getElementById("rank");
    const sizeText = document.getElementById("size");
    const message = document.getElementById("message");

    let rows = 3;
    let cols = 3;

    let level = 1;
    let score = 0;

    let correctTiles = [];
    let clickedTiles = [];

    let canClick = false;

    function getRank(level){
        if(level <= 3) return "Extremely Easy";
        if(level <= 6) return "Easy";
        if(level <= 10) return "Normal";
        if(level <= 15) return "Hard";
        if(level <= 22) return "Very Hard";
        return "Impossible";
    }

    function updateUI(){
        levelText.textContent = level;
        scoreText.textContent = score;
        rankText.textContent = getRank(level);
        sizeText.textContent = `${rows} x ${cols}`;
    }

    function generateBoard(){
        board.innerHTML = "";

        board.style.gridTemplateColumns = `repeat(${cols}, 1fr)`;

        const total = rows * cols;

        for(let i=0;i<total;i++){
            const tile = document.createElement("div");
            tile.classList.add("tile");
            tile.dataset.index = i;

            tile.addEventListener("click", () => handleTileClick(tile));

            board.appendChild(tile);
        }
    }

    function chooseCorrectTiles(){
        correctTiles = [];

        const total = rows * cols;

        // amount of correct tiles
        let amount = Math.max(2, Math.floor(total / 3));

        while(correctTiles.length < amount){
            let rand = Math.floor(Math.random() * total);

            if(!correctTiles.includes(rand)){
                correctTiles.push(rand);
            }
        }
    }

    function showCorrectTiles(){
        const tiles = document.querySelectorAll(".tile");

        correctTiles.forEach(index => {
            tiles[index].classList.add("correct-show");
        });

        canClick = false;

        setTimeout(() => {
            tiles.forEach(tile => {
                tile.classList.remove("correct-show");
            });

            canClick = true;
            clickedTiles = [];

            message.textContent = "Now click the correct tiles!";
        }, 3000);
    }

    function handleTileClick(tile){

        if(!canClick) return;

        const index = Number(tile.dataset.index);

        if(clickedTiles.includes(index)) return;

        clickedTiles.push(index);

        if(correctTiles.includes(index)){

            tile.classList.add("clicked-correct");

            score += 1;
            updateUI();

            // completed level
            if(clickedTiles.length === correctTiles.length){

                message.textContent = "Correct! Level Up!";

                level++;

                increaseMatrix();

                updateUI();

                setTimeout(() => {
                    startRound();
                }, 1200);
            }

        } else {

            tile.classList.add("clicked-wrong");

            score -= 3;

            level = Math.max(1, level - 1);

            decreaseMatrix();

            updateUI();

            wrongAnimation();

            message.textContent = "Wrong Tile! Level Down!";

            canClick = false;

            setTimeout(() => {
                startRound();
            }, 1200);
        }
    }

    function wrongAnimation(){

        document.body.style.background = "#ff4d4d";

        setTimeout(() => {
            document.body.style.background = "white";
        }, 500);
    }

    function increaseMatrix(){

        if(rows === cols){
            cols++;
        } else {
            rows++;
        }
    }

    function decreaseMatrix(){

        if(rows <= 3 && cols <= 3){
            rows = 3;
            cols = 3;
            return;
        }

        if(cols > rows){
            cols--;
        } else {
            rows--;
        }
    }

    function startRound(){

        generateBoard();

        chooseCorrectTiles();

        showCorrectTiles();
    }

    function startGame(){

        rows = 3;
        cols = 3;

        level = 1;
        score = 0;

        updateUI();

        startRound();
    }

    startGame();

</script>

</body>
</html>
