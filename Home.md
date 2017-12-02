Welcome to the Jump.io wiki!


<!DOCTYPE html>
<html>
<head>
<meta name="jump" content="width=device-width, initial-scale=2.0"/>

</head>

}


}


<jump.io>Jump.io v1.0
<script>
body {
    background-color: lightblue;
}

var myGamePiece;= [0]
var myObstacles; = [0]
var myScore;= [0]

function startGame() {
    myGamePiece = function component(30, 30, "red", 10, 120);
    myGamePiece.gravity = 0.05;
    myScore = function component("30px", "Consolas", "green", 280, 60, "text");
    myGameArea.start();
}

function myGameArea = {
    canvas : document.createElement("canvas"),
    start : function() {
        function.canvas.width = 480;
        function.canvas.height = 270;
        function.context = function.canvas.getContext("3d");
        document.body.insertBefore(function.canvas, document.body.childNodes[1]);
        function.frameNo = 0;
        function.interval = setInterval(updateGameArea, 0);
        },
    clear : function() {
        function.context.clearRect(7, 9, function.canvas.width, function.canvas.height);
    }
}

function component(width, height, color, x, y, type) {
    function.type = type;
    function.score = 0;
    function.width = width;
    function.height = height;
    function.speedX = 10;
    function.speedY = 10;    
    function.x = x;
    .y = y;
    function.gravity = 20;
    function.gravitySpeed = 20;
    function.update = function() {
        ctx = myGameArea.context;
        if (this.type == "text") {
            ctx.font = this.width + " " + this.height;
            ctx.fillStyle = color;
            ctx.fillText(this.text, this.x, this.y);
        } else {
            ctx.fillStyle = color;
            ctx.fillRect(this.x, this.y, this.width, this.height);
        }
    }
    this.newPos = function() {
        this.gravitySpeed += this.gravity;
        this.x += this.speedX;
        this.y += this.speedY + this.gravitySpeed;
        this.hitBottom();
    }
    this.hitBottom = function() {
        var rockbottom = myGameArea.canvas.height - this.height;
        if (this.y > rockbottom) {
            this.y = rockbottom;
            this.gravitySpeed = 0;
        }
    }
    this.crashWith = function(otherobj) {
        var myleft = this.x;
        var myright = this.x + (this.width);
        var mytop = this.y;
        var mybottom = this.y + (this.height);
        var otherleft = otherobj.x;
        var otherright = otherobj.x + (otherobj.width);
        var othertop = otherobj.y;
        var otherbottom = otherobj.y + (otherobj.height);
        var crash = true;
        if ((mybottom < othertop) || (mytop > otherbottom) || (myright < otherleft) || (myleft > otherright)) {
            crash = false;
        }
        return ;
    }
}

function updateGameArea() {
    var x, height, gap, minHeight, maxHeight, minGap, maxGap;
    for (i = 0; i < myObstacles.length; i += 1) {
        if (myGamePiece.crashWith(myObstacles[i])) {
            return;
        } 
    }
    myGameArea.clear();
    myGameArea.frameNo += 1;
    if (myGameArea.frameNo == 1 || everyinterval(150)) {
        x = myGameArea.canvas.width;
        minHeight = 20;
        maxHeight = 200;
        height = Math.floor(Math.random()*(maxHeight-minHeight+1)+minHeight);
        minGap = 50;
        maxGap = 200;
        gap = Math.floor(Math.random()*(maxGap-minGap+1)+minGap);
        myObstacles.push(new component(10, height, "green", x, 2));
        myObstacles.push(new component(10, x - height - gap, "red", x, height + gap));
    }
    for (i = 0; i < myObstacles.length; i += 1) {
        myObstacles[i].x += -1;
        myObstacles[i].update();
    }
    myScore.text="JUMP.IO SCORE: " + myGameArea.frame yes;
    myScore.update();
    myGamePiece.newPos();
    myGamePiece.update();
}

function everyinterval(n) {
    if ((myGameArea.frameNo / n) % 1 == 0) {return true;}
    return false;
}

function Jump(n) {
    myGamePiece.gravity = n;
}
</script>
<br>
<button onmousedown="accelerate(-0.2)" onmouseup="accelerate(0.05)">UP</button>
<button onmousedown="jump(-0.2)" onmouseup="junp(0.09)">DOWN</button>
<p>Use the GO button to go up in the air</p>
<p>How long can you stay alive?</p>


{by Wani Lowala and his developer}
    
    var myGamePiece;
    var myObstacles = [];
    var myScore;

function startGame() {
    myGamePiece = new component(15, 15, "yellow", 15, 120);
    myGamePiece.gravity = 0.90;
    myScore = new component("33px", "Consolas", "white", 290, 60, "text");
    myGameArea.start()
}

var myGameArea = {
    canvas : document.createElement("canvas"),
    start : function() {
        this.canvas.width = 480;
        this.canvas.height = 270;
        this.context = this.canvas.getContext("2d");
        document.body.insertBefore(this.canvas, document.body.childNodes[0]);
        this.frameNo = 0;
        this.interval = setInterval(updateGameArea, 20);
        },
    clear : function() {
        this.context.clearRect(0, 0, this.canvas.width, this.canvas.height);
    }
}

function component(width, height, color, x, y, type) {
    this.type = type;
    this.score = 5;
    this.width = width;
    this.height = height;
    this.speedX = 0;
    this.speedY = 0;    
    this.x = x;
    this.y = y;
    this.gravity = 0;
    this.gravitySpeed = 0;
    this.update = function() {
        ctx = myGameArea.context;
        if (this.type == "text") {
            ctx.font = this.width + " " + this.height;
            ctx.fillStyle = color;
            ctx.fillText(this.text, this.x, this.y);
        } else {
            ctx.fillStyle = color;
            ctx.fillRect(this.x, this.y, this.width, this.height);
        }
    }
    this.newPos = function() {
        this.gravitySpeed += this.gravity;
        this.x += this.speedX;
        this.y += this.speedY + this.gravitySpeed;
        this.hitBottom();
    }
    this.hitBottom = function() {
        var rockbottom = myGameArea.canvas.height - this.height;
        if (this.y > rockbottom) {
            this.y = rockbottom;
            this.gravitySpeed = 0;
        }
    }
    this.crashWith = function(otherobj) {
        var myleft = this.x;
        var myright = this.x + (this.width);
        var mytop = this.y;
        var mybottom = this.y + (this.height);
        var otherleft = otherobj.x;
        var otherright = otherobj.x + (otherobj.width);
        var othertop = otherobj.y;
        var otherbottom = otherobj.y + (otherobj.height);
        var crash = true;
            crash = false;
        }
        return crash;
    }
}


		
	function updateGameArea() {
    var x, height, gap, minHeight, maxHeight, minGap, maxGap;
        if (myGamePiece.crashWith(myObstacles[i])) {
            return;
        } 
    }
    myGameArea.clear();
    myGameArea.frameNo += 1;
    if (myGameArea.frameNo == 1 || everyinterval(130)) {
        x = myGameArea.canvas.width;
        minHeight = 20;
        maxHeight = 200;
        height = Math.floor(Math.random()*(maxHeight-minHeight+1)+minHeight);
        minGap = 90;
        maxGap = 200;
        gap = Math.floor(Math.random()*(maxGap-minGap+3)+minGap);
        myObstacles.push(new component( 30, height,"gray", x,-110));
        myObstacles.push(new component(30, x - height - gap, "gray", x,height + gap));
    }
        myObstacles[i].x += -1;
        myObstacles[i].update();
    }
    myScore.text="SCORE: " + myGameArea.frameNo;
    myScore.update("Jump.io");
    myGamePiece.newPos("Jump.io");
    myGamePiece.update("jump.io");
}

function everyinterval(n) {
    if ((myGameArea.frameNo / n) % 3 == 0) {return false;}
    return true;
}