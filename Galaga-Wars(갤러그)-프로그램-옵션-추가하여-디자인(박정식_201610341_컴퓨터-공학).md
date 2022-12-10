# 기획 의도
- 기존에 주로 볼 수 있는 간단한 슈팅 게임 코드를 가져와서, 원하는 다양한 서브 옵션들을 추가하여 더 재미있는 미니 게임으로 커스터마이징 연습

# 설치환경
Processing Progaram 4.1.1(+ Sound Libraries 추가)

# 참고한 사이트
갤러그 기본 코드
https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=jcosmoss&logNo=221166092935
https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=jcosmoss&logNo=221170401192
https://nfish.tistory.com/entry/Processing-%EB%A7%88%EC%A7%80%EB%A7%89-%EA%B3%BC%EC%A0%9C

사운드 옵션 추가
https://blog.naver.com/PostView.nhn?blogId=a7343&logNo=222181980034&parentCategoryNo=&categoryNo=25&viewDate=&isShowPopularPosts=true&from=search

함수 사용 방법
https://rasino.tistory.com/66

클래스 참조
https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=technoetic2k&logNo=220118766815

갤러그 이미지 및 소리
- google 검색(이미지)
- https://jun1517.tistory.com/1468(소리)

# 연습 코드
[Class 1]
PImage plane, bgImage; 
int numBall = 2;
int Score = 0;
int Chance = 10;
int reset;
Ball[] ball = new Ball[numBall];
int triSize = 20;
boolean shoot=false;
int laserLimit = 80;
import processing.sound.*;
SoundFile bgSong, shot, die;

void setup() {
  size(200,400);
  bgSong = new SoundFile(this, "bgSound.mp3");
  shot = new SoundFile(this, "shot.mp3");
  die = new SoundFile(this, "die.mp3");
  bgSong.play();
  plane = loadImage("plane.png");
  bgImage = loadImage("spaceBg.jpg");
  for (int i=0; i<numBall; i++) {
     ball[i] = new Ball(Chance); 
  }
  reset = Chance;
}
void draw() {
  image(bgImage, 0, 0, 200, 400);
  fill(255);  // Score, Chance text maintain color
  text("SCORE: " + Score + "                          Chance: " + Chance, 20, 20);
  line(0, height-laserLimit, width, height-laserLimit); 
  spaceCraft();
  for (int i=0; i<numBall; i++) {
     ball[i].ballDrop(); 
     ball[i].gameStop();
  }
  if (shoot == true) {
    shot.play();
    for (int i=0; i<numBall; i++) {
      Score+=ball[i].ballHit(mouseX);
      Chance=ball[i].gameChance();
    }
    shoot = false;
  }
  if (Chance==0) { textSize(12); text("Press any key to restart", 40, height/2); }
}

void spaceCraft() {
  if (mouseY >= height-laserLimit) {
    fill(0, 255, 0);
    stroke(0, 255, 0);
    image(plane, mouseX-15, mouseY-15, 30, 30);   // Spaceship
  }
}

void mousePressed() {
  if (mouseY >= height-laserLimit) 
    shoot = true;
}
void keyPressed(){
  Score=0;   // score reset
  Chance=10;
  for (int i=0; i<numBall; i++) {
     ball[i] = new Ball(reset); // object data reset
  }
  redraw();  // screen clear
  loop();
  bgSong.play();
}

[Class 2]
class Ball {
   PImage stone;
   int posX, posY;
   int ballSize = 32;
   int Score = 0;
   int Chance;
   Ball(int Chn) {
    Chance = Chn;
    ballSize = 32;
    initGame();
    stone = loadImage("stone.png");
   }

  int ballHit(int x) {
    boolean hit = false;
    stroke(255, 0, 0);
    fill(255, 0, 0);
    if ( (x >= posX-ballSize/2) && (x <= posX+ballSize/2+40) ) {
       hit = true;
       line(mouseX, mouseY, mouseX, posY); 
       image(stone, posX, posY, ballSize+25, ballSize+25);
       initGame();
       Score = 5;
    } 
    if (hit== false) {
       line(mouseX, mouseY, mouseX, 0);
       Score = 0;
    }
    Chance-=1;  // GameChance discount
    return Score;
  }  
  
  void ballDrop() {
    float speed;
    stroke(255);
    fill(255);
    speed = random(1,5);  // random falling speed(increase)
    image(stone,posX, posY+=speed, ballSize+15, ballSize+10);
  }
  
  void initGame() {
    posX = int(random(width-15));
    posY = 0;
  }
  
  int gameChance(){  // View GameChance
    return Chance;
  }

  void gameStop() {
     if (posY >= height-(laserLimit+30) || Chance == 0) {
       if(bgSong.isPlaying()) bgSong.pause();
       die.play();
       noLoop();
       fill(255, 0, 0);
       textSize(12); text("Press any key to restart", 40, height/2);
       initGame();
     }
  } 
}

# 실행화면
갤러그 실행 화면 
![image](https://user-images.githubusercontent.com/120255499/206855123-0419b07f-2565-41fd-a8cb-ddee498aa522.png)
