let coracoes = [];
let coracoesAnimados = [];
let botaoSim, botaoNao;
let tela = 0; // 0 = inicial, 1 = sim, 2 = frases, 3 = input, 4 = final
let frases = [
  "EU TE AMOOO BB🫶🏼🫶🏼",
  "HIHIHI, VC É INCRIIIVEL❤️❤️❤️❤️❤️",
  "MEMEL TI AMA MUITUUU❤️‍🩹😭",
  "DIA 06/09, DIA MAIS IMPORTANTE DA MINHA VIDA!🫶🏼🫶🏼🫶🏼🫶🏼😭",
  "HIHIHIIIII! 😭❤️"
];
let fraseIndex = 0;
let contador = 0;
let tempoTroca = 240; // agora 4 segundos (mais lento)
let input, botaoEnviar;

function setup() {
  createCanvas(windowWidth, windowHeight);
  textAlign(CENTER, CENTER);

  // corações fixos tela inicial
  for (let i = 0; i < 60; i++) {
    coracoes.push({
      x: random(width),
      y: random(height),
      tamanho: random(0.8, 2),
      cor: color(random(200, 255), random(50, 150), random(100, 200), 200),
      vel: random(0.002, 0.01) // 🔥 BEM MAIS LENTO
    });
  }

  // BOTÃO SIM
  botaoSim = createButton("Sim 💖");
  botaoSim.position(width / 2 - 120, height / 2 + 60);
  botaoSim.size(100, 40);
  botaoSim.style("font-size", "18px");
  botaoSim.style("border-radius", "12px");
  botaoSim.style("background-color", "#ff66b2");
  botaoSim.style("color", "white");
  botaoSim.mousePressed(() => {
    tela = 1;
    botaoSim.hide();
    botaoNao.hide();
  });

  // BOTÃO NÃO (fujão)
  botaoNao = createButton("Não 💔");
  botaoNao.position(width / 2 + 20, height / 2 + 60);
  botaoNao.size(100, 40);
  botaoNao.style("font-size", "18px");
  botaoNao.style("border-radius", "12px");
  botaoNao.style("background-color", "#999");
  botaoNao.style("color", "white");
  botaoNao.mouseOver(() => {
    botaoNao.position(random(50, width - 150), random(50, height - 100));
  });
}

function draw() {
  background(255, 220, 235);

  if (tela === 0) telaInicial();
  else if (tela === 1) telaDoSim();
  else if (tela === 2) telaFrases();
  else if (tela === 3) telaInput();
  else if (tela === 4) telaFinal();
}

// ---------- TELA INICIAL ----------
function telaInicial() {
  for (let c of coracoes) {
    drawCoracao(c.x, c.y, c.tamanho, c.cor);
    c.y += c.vel; 
    if (c.y > height) c.y = -20;
  }

  fill(120, 0, 120);
  textSize(32);
  text("OII AMOR! TURU BOM?", width / 2, height / 2 - 40);
}

// ---------- TELA DO SIM ----------
function telaDoSim() {
  // cria corações animados mais devagar
  if (frameCount % 90 === 0) { 
    coracoesAnimados.push({
      x: random(width),
      y: height + 20,
      tamanho: random(0.8, 1.5),
      velocidade: random(0.001, 0.006), // 🔥 SUPER LENTO
      cor: color(random(200, 255), random(0, 150), random(150, 255), 200)
    });
  }

  for (let i = coracoesAnimados.length - 1; i >= 0; i--) {
    let c = coracoesAnimados[i];
    drawCoracao(c.x, c.y, c.tamanho, c.cor);
    c.y -= c.velocidade; 
    if (c.y < -50) coracoesAnimados.splice(i, 1);
  }

  fill(90, 0, 150);
  textSize(30);
  text("ihuuu, qbom que ce tá bemmm, hihi! 💖", width / 2, height / 2);

  if (frameCount % 420 === 0) tela = 2; 
}

// ---------- TELA DE FRASES ----------
function telaFrases() {
  background(255, 200, 240);

  fill(255, 50, 150, 150);
  noStroke();
  for (let i = 0; i < 15; i++) {
    drawCoracao(random(width), random(height), random(0.8, 1.5), color(255, 100, 200, 150));
  }

  fill(150, 0, 150);
  textSize(28);
  text(frases[fraseIndex], width / 2, height / 2);

  contador++;
  if (contador > tempoTroca) {
    contador = 0;
    fraseIndex++;
    if (fraseIndex >= frases.length) {
      tela = 3;
      criarInputFinal();
    }
  }
}

// ---------- TELA INPUT ----------
function criarInputFinal() {
  input = createInput();
  input.position(width / 2 - 100, height / 2);
  input.size(200, 30);
  input.style("font-size", "18px");

  botaoEnviar = createButton("Enviar 💌");
  botaoEnviar.position(width / 2 - 40, height / 2 + 50);
  botaoEnviar.size(100, 35);
  botaoEnviar.style("font-size", "16px");
  botaoEnviar.style("border-radius", "12px");
  botaoEnviar.style("background-color", "#ff66b2");
  botaoEnviar.style("color", "white");

  botaoEnviar.mousePressed(() => {
    let texto = input.value().toLowerCase();
    if (texto.includes("xauu")) {
      tela = 4;
      input.hide();
      botaoEnviar.hide();
    } else {
      alert("Ops, digite 'xauu' certinho 😘");
  }});
}

function telaInput() {
  background(255, 220, 235);
  fill(120, 0, 120);
  textSize(28);
  text("Diga 'xauu' a Memel 💖", width / 2, height / 2 - 50);
}

// ---------- TELA FINAL ----------
function telaFinal() {
  background(255, 180, 220);
  fill(255, 0, 150);
  textSize(32);
  textAlign(CENTER, CENTER);

  for (let i = 0; i < 20; i++) text("M+D 💖", random(width), random(height));
  for (let i = 0; i < 30; i++) drawCoracao(random(width), random(height), random(0.8, 1.5), color(255, 100, 200, 150));
}

// ---------- FUNÇÃO CORAÇÃO ----------
function drawCoracao(x, y, s, cor) {
  push();
  translate(x, y);
  scale(s);
  fill(cor);
  noStroke();
  beginShape();
  vertex(0, -10);
  bezierVertex(10, -20, 25, -5, 0, 20);
  bezierVertex(-25, -5, -10, -20, 0, -10);
  endShape(CLOSE);
  pop();
}
