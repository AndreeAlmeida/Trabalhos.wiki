
PFont f;
String message = "Feliz 2016 a todos!";
Letter[] letters;

void setup() {
  size(600, 400);
  //vai buscar a fonte
  f = createFont("Bell MT", 50);
  textFont(f);  
  letters = new Letter[message.length()];
  int x = 50;
  for (int i = 0; i < message.length (); i++) {
    letters[i] = new Letter(x, height/2, message.charAt(i)); 
    x += textWidth(message.charAt(i));
  }
}
void draw() { 
  background(41,58,142);
  for (int i = 0; i < letters.length; i++) {
    letters[i].display();
//se o mouse for premido as letras abanam, se não ficam quietas
    if (mousePressed) {
      letters[i].shake();
    } else {
      letters[i].home();
    }
  }
}