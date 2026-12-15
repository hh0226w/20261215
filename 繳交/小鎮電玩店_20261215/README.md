---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://hh0226w.github.io/20261215/
📦 **程式碼壓縮檔下載**：https://hh0226w.github.io/20261215/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261215/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261215_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/hh0226w/20261215
📝 **HackMD 筆記**：https://hackmd.io/@hh0226/rklr44RgQx
:::

## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/15 09:58:25

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來，繼續行走在城鎮中
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、4 棟顏色不同的房子（方塊加四角錐屋頂）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子；遊戲在 game/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 小鎮與電玩店闖關</title>
  <!-- 載入樣式表 -->
  <link rel="stylesheet" href="style.css" />
  <!-- 使用本地 lib/three.module.js 設定 importmap，不連外部 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
</head>
<body>
  <!-- three.js 3D 畫布掛載容器 -->
  <div id="scene-container"></div>

  <!-- 過關橫幅（畫面上方中央，破關後顯示） -->
  <div id="clear-banner" class="hidden" aria-live="polite"></div>

  <!-- 操作提示文字（桌機在下方中央，手機在上方中央） -->
  <div id="prompt-text" class="hidden">按 E 開門</div>

  <!-- 進入店內時淡入的黑幕 -->
  <div id="fade-overlay"></div>

  <!-- 全螢幕蓋在 3D 畫面上方的 p5.js 遊戲 iframe 容器 -->
  <div id="game-modal" class="hidden">
    <iframe id="game-iframe" title="p5.js 電玩店闖關遊戲"></iframe>
  </div>

  <!-- 手機 / 觸控模式控制器：左下角方向鍵、右下角圓形 E 鍵 -->
  <div id="mobile-controls" aria-label="手機觸控控制器">
    <div id="dpad">
      <button type="button" class="dpad-btn up" data-dir="up" aria-label="向上">↑</button>
      <button type="button" class="dpad-btn left" data-dir="left" aria-label="向左">←</button>
      <button type="button" class="dpad-btn right" data-dir="right" aria-label="向右">→</button>
      <button type="button" class="dpad-btn down" data-dir="down" aria-label="向下">↓</button>
    </div>
    <button type="button" id="btn-e" aria-label="開門">E</button>
  </div>

  <!-- 以 ES Module 載入主程式 -->
  <script type="module" src="./main.js"></script>
</body>
</html>
```
:::
:::info
**main.js**
```javascript=
import * as THREE from "three";

// ==========================================
// 1. 場景、相機、渲染器與燈光初始化
// ==========================================
const container = document.getElementById("scene-container");
const promptEl = document.getElementById("prompt-text");
const clearBannerEl = document.getElementById("clear-banner");
const fadeOverlayEl = document.getElementById("fade-overlay");
const gameModalEl = document.getElementById("game-modal");
const gameIframeEl = document.getElementById("game-iframe");

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb); // 白天晴空藍
scene.fog = new THREE.Fog(0x87ceeb, 35, 85); // 遠景輕霧增加立體感

const camera = new THREE.PerspectiveCamera(
  60,
  window.innerWidth / window.innerHeight,
  0.1,
  150
);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
container.appendChild(renderer.domElement);

// 環境光與方向光（含陰影）
const ambientLight = new THREE.AmbientLight(0xffffff, 0.65);
scene.add(ambientLight);

const dirLight = new THREE.DirectionalLight(0xfff5e0, 1.15);
dirLight.position.set(18, 28, 16);
dirLight.castShadow = true;
dirLight.shadow.mapSize.width = 1024;
dirLight.shadow.mapSize.height = 1024;
dirLight.shadow.camera.near = 2;
dirLight.shadow.camera.far = 80;
const d = 26;
dirLight.shadow.camera.left = -d;
dirLight.shadow.camera.right = d;
dirLight.shadow.camera.top = d;
dirLight.shadow.camera.bottom = -d;
scene.add(dirLight);

// ==========================================
// 2. 40x40 草地與十字道路建構
// ==========================================
const TOWN_HALF = 20; // 40x40 範圍為 [-20, 20]
const ROAD_WIDTH = 5; // 十字道路寬度

// 40x40 草地平面
const groundGeo = new THREE.BoxGeometry(40, 0.4, 40);
const groundMat = new THREE.MeshStandardMaterial({ color: 0x4caf50, roughness: 0.9 });
const groundMesh = new THREE.Mesh(groundGeo, groundMat);
groundMesh.position.set(0, -0.2, 0);
groundMesh.receiveShadow = true;
scene.add(groundMesh);

// 十字道路材質（深灰柏油）
const roadMat = new THREE.MeshStandardMaterial({ color: 0x374151, roughness: 0.85 });

// 南北向道路（沿 Z 軸）
const roadNS = new THREE.Mesh(new THREE.BoxGeometry(ROAD_WIDTH, 0.06, 40), roadMat);
roadNS.position.set(0, 0.03, 0);
roadNS.receiveShadow = true;
scene.add(roadNS);

// 東西向道路（沿 X 軸）
const roadEW = new THREE.Mesh(new THREE.BoxGeometry(40, 0.06, ROAD_WIDTH), roadMat);
roadEW.position.set(0, 0.03, 0);
roadEW.receiveShadow = true;
scene.add(roadEW);

// 道路中央白色虛線
const lineMat = new THREE.MeshStandardMaterial({ color: 0xf9fafb, roughness: 0.6 });
for (let z = -17.5; z <= 17.5; z += 3.5) {
  if (Math.abs(z) < ROAD_WIDTH * 0.65) continue; // 避開十字路口中心
  const dashNS = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.08, 1.5), lineMat);
  dashNS.position.set(0, 0.04, z);
  scene.add(dashNS);
}
for (let x = -17.5; x <= 17.5; x += 3.5) {
  if (Math.abs(x) < ROAD_WIDTH * 0.65) continue;
  const dashEW = new THREE.Mesh(new THREE.BoxGeometry(1.5, 0.08, 0.18), lineMat);
  dashEW.position.set(x, 0.04, 0);
  scene.add(dashEW);
}

// ==========================================
// 3. 碰撞箱系統與房子建構（含深紫色電玩店）
// ==========================================
const colliders = [];

function registerCollider(centerX, centerZ, width, depth) {
  colliders.push({
    minX: centerX - width / 2,
    maxX: centerX + width / 2,
    minZ: centerZ - depth / 2,
    maxZ: centerZ + depth / 2,
  });
}

// 一般房子建構函式：方塊牆體 + 四角錐屋頂（ConeGeometry 4 邊）
function createNormalHouse({ x, z, width, height, depth, wallColor, roofColor }) {
  const group = new THREE.Group();
  group.position.set(x, 0, z);

  const bodyMesh = new THREE.Mesh(
    new THREE.BoxGeometry(width, height, depth),
    new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.7 })
  );
  bodyMesh.position.y = height / 2;
  bodyMesh.castShadow = true;
  bodyMesh.receiveShadow = true;
  group.add(bodyMesh);

  const roofHeight = Math.min(width, depth) * 0.55;
  const roofRadius = Math.hypot(width / 2, depth / 2) * 1.05;
  const roofMesh = new THREE.Mesh(
    new THREE.ConeGeometry(roofRadius, roofHeight, 4),
    new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.65 })
  );
  roofMesh.position.y = height + roofHeight / 2;
  roofMesh.rotation.y = Math.PI / 4;
  roofMesh.castShadow = true;
  group.add(roofMesh);

  const decoDoor = new THREE.Mesh(
    new THREE.BoxGeometry(1.1, 2.0, 0.16),
    new THREE.MeshStandardMaterial({ color: 0x5c3a21 })
  );
  decoDoor.position.set(0, 1.0, depth / 2 + 0.06);
  group.add(decoDoor);

  scene.add(group);
  registerCollider(x, z, width, depth);
  return group;
}

// 4 棟顏色不同的房子
createNormalHouse({
  x: -11,
  z: -11,
  width: 5.5,
  height: 3.4,
  depth: 5.5,
  wallColor: 0xf59e0b,
  roofColor: 0xb91c1c,
});

createNormalHouse({
  x: 11,
  z: -11,
  width: 5.2,
  height: 3.2,
  depth: 5.2,
  wallColor: 0x38bdf8,
  roofColor: 0x1d4ed8,
});

createNormalHouse({
  x: -11,
  z: 11,
  width: 5.4,
  height: 3.3,
  depth: 5.4,
  wallColor: 0xfb7185,
  roofColor: 0x7c2d12,
});

// 第 4 棟：深紫色大房子「電玩店」
const arcadeInfo = {
  x: 11.5,
  z: 11.5,
  width: 7.4,
  height: 4.4,
  depth: 6.8,
  doorWidth: 1.8,
  doorHeight: 2.5,
  doorThickness: 0.22,
};

let doorPivot = null;
let doorWorldPos = new THREE.Vector3();

function createArcadeShop() {
  const { x, z, width, height, depth, doorWidth, doorHeight, doorThickness } = arcadeInfo;
  const shopGroup = new THREE.Group();
  shopGroup.position.set(x, 0, z);

  const purpleMat = new THREE.MeshStandardMaterial({
    color: 0x3b0764,
    roughness: 0.55,
  });

  const sideWallWidth = (width - doorWidth) / 2;
  const topWallHeight = height - doorHeight;

  const backWall = new THREE.Mesh(new THREE.BoxGeometry(width, height, 0.4), purpleMat);
  backWall.position.set(0, height / 2, depth / 2 - 0.2);
  backWall.castShadow = true;
  backWall.receiveShadow = true;
  shopGroup.add(backWall);

  const leftWall = new THREE.Mesh(new THREE.BoxGeometry(0.4, height, depth), purpleMat);
  leftWall.position.set(-width / 2 + 0.2, height / 2, 0);
  leftWall.castShadow = true;
  leftWall.receiveShadow = true;
  shopGroup.add(leftWall);

  const rightWall = new THREE.Mesh(new THREE.BoxGeometry(0.4, height, depth), purpleMat);
  rightWall.position.set(width / 2 - 0.2, height / 2, 0);
  rightWall.castShadow = true;
  rightWall.receiveShadow = true;
  shopGroup.add(rightWall);

  const frontLeftWall = new THREE.Mesh(
    new THREE.BoxGeometry(sideWallWidth, height, 0.4),
    purpleMat
  );
  frontLeftWall.position.set(
    -width / 2 + sideWallWidth / 2,
    height / 2,
    -depth / 2 + 0.2
  );
  frontLeftWall.castShadow = true;
  frontLeftWall.receiveShadow = true;
  shopGroup.add(frontLeftWall);

  const frontRightWall = new THREE.Mesh(
    new THREE.BoxGeometry(sideWallWidth, height, 0.4),
    purpleMat
  );
  frontRightWall.position.set(
    width / 2 - sideWallWidth / 2,
    height / 2,
    -depth / 2 + 0.2
  );
  frontRightWall.castShadow = true;
  frontRightWall.receiveShadow = true;
  shopGroup.add(frontRightWall);

  if (topWallHeight > 0.05) {
    const frontTopWall = new THREE.Mesh(
      new THREE.BoxGeometry(doorWidth, topWallHeight, 0.4),
      purpleMat
    );
    frontTopWall.position.set(
      0,
      doorHeight + topWallHeight / 2,
      -depth / 2 + 0.2
    );
    frontTopWall.castShadow = true;
    shopGroup.add(frontTopWall);
  }

  const innerFloor = new THREE.Mesh(
    new THREE.BoxGeometry(width - 0.8, 0.1, depth - 0.8),
    new THREE.MeshStandardMaterial({ color: 0x1e1b4b, roughness: 0.7 })
  );
  innerFloor.position.set(0, 0.06, 0);
  shopGroup.add(innerFloor);

  const roofHeight = 2.8;
  const roofRadius = Math.hypot(width / 2, depth / 2) * 1.05;
  const roofMesh = new THREE.Mesh(
    new THREE.ConeGeometry(roofRadius, roofHeight, 4),
    new THREE.MeshStandardMaterial({ color: 0x581c87, roughness: 0.6 })
  );
  roofMesh.position.y = height + roofHeight / 2;
  roofMesh.rotation.y = Math.PI / 4;
  roofMesh.castShadow = true;
  shopGroup.add(roofMesh);

  // CanvasTexture 招牌：「GAME 電玩店」（霓虹粉紅字）
  const signCanvas = document.createElement("canvas");
  signCanvas.width = 512;
  signCanvas.height = 160;
  const ctx = signCanvas.getContext("2d");

  ctx.fillStyle = "#160526";
  ctx.fillRect(0, 0, signCanvas.width, signCanvas.height);

  ctx.strokeStyle = "#ff4fd8";
  ctx.lineWidth = 8;
  ctx.strokeRect(10, 10, signCanvas.width - 20, signCanvas.height - 20);

  ctx.font = "bold 58px 'Microsoft JhengHei', 'Noto Sans TC', sans-serif";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.shadowColor = "#ff2ad4";
  ctx.shadowBlur = 24;
  ctx.fillStyle = "#ff77e9";
  ctx.fillText("GAME 電玩店", signCanvas.width / 2, signCanvas.height / 2 + 2);

  const signTexture = new THREE.CanvasTexture(signCanvas);
  signTexture.colorSpace = THREE.SRGBColorSpace;

  const signMesh = new THREE.Mesh(
    new THREE.BoxGeometry(5.2, 1.5, 0.25),
    new THREE.MeshStandardMaterial({
      map: signTexture,
      emissiveMap: signTexture,
      emissive: new THREE.Color(0xff4fd8),
      emissiveIntensity: 0.65,
      roughness: 0.3,
    })
  );
  signMesh.position.set(0, height + 0.95, -depth / 2 + 0.6);
  signMesh.castShadow = true;
  shopGroup.add(signMesh);

  // 門軸樞紐：繞著門邊轉開
  doorPivot = new THREE.Group();
  doorPivot.position.set(-doorWidth / 2, 0, -depth / 2 + 0.2);

  const doorMesh = new THREE.Mesh(
    new THREE.BoxGeometry(doorWidth, doorHeight, doorThickness),
    new THREE.MeshStandardMaterial({
      color: 0xa855f7,
      emissive: 0x3b0764,
      roughness: 0.4,
    })
  );
  doorMesh.position.set(doorWidth / 2, doorHeight / 2, 0);
  doorMesh.castShadow = true;
  doorPivot.add(doorMesh);
  shopGroup.add(doorPivot);

  scene.add(shopGroup);

  registerCollider(x, z + depth / 2 - 0.2, width, 0.5);
  registerCollider(x - width / 2 + 0.2, z, 0.5, depth);
  registerCollider(x + width / 2 - 0.2, z, 0.5, depth);
  registerCollider(x - width / 2 + sideWallWidth / 2, z - depth / 2 + 0.2, sideWallWidth, 0.5);
  registerCollider(x + width / 2 - sideWallWidth / 2, z - depth / 2 + 0.2, sideWallWidth, 0.5);

  doorWorldPos.set(x, 0, z - depth / 2 - 0.4);
}

createArcadeShop();

// ==========================================
// 4. 8 棵樹建構
// ==========================================
const trunkMat = new THREE.MeshStandardMaterial({ color: 0x78350f, roughness: 0.9 });
const foliageMat = new THREE.MeshStandardMaterial({ color: 0x16a34a, roughness: 0.8 });

const treePositions = [
  [-5.5, -5.5],
  [-16, -6],
  [5.5, -6],
  [16.5, -5.5],
  [-5.5, 6],
  [-16.5, 6.5],
  [5.5, 6.5],
  [17, 5.5],
];

for (const [tx, tz] of treePositions) {
  const tree = new THREE.Group();
  tree.position.set(tx, 0, tz);

  const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.25, 0.35, 1.5, 8), trunkMat);
  trunk.position.y = 0.75;
  trunk.castShadow = true;
  tree.add(trunk);

  const crown1 = new THREE.Mesh(new THREE.ConeGeometry(1.35, 2.2, 8), foliageMat);
  crown1.position.y = 2.3;
  crown1.castShadow = true;
  tree.add(crown1);

  const crown2 = new THREE.Mesh(new THREE.ConeGeometry(1.0, 1.8, 8), foliageMat);
  crown2.position.y = 3.3;
  crown2.castShadow = true;
  tree.add(crown2);

  scene.add(tree);
  registerCollider(tx, tz, 0.7, 0.7);
}

// ==========================================
// 5. 主角建構（方塊身體、球形頭、圓柱手腳、紅色帽子）
// ==========================================
const playerRoot = new THREE.Group();
playerRoot.position.set(2.5, 0, 2.5);
scene.add(playerRoot);

const playerRig = new THREE.Group();
playerRoot.add(playerRig);

const skinMat = new THREE.MeshStandardMaterial({ color: 0xffdbac, roughness: 0.6 });
const shirtMat = new THREE.MeshStandardMaterial({ color: 0x2563eb, roughness: 0.6 });
const pantsMat = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.7 });
const hatMat = new THREE.MeshStandardMaterial({ color: 0xdc2626, roughness: 0.5 });

const torsoMesh = new THREE.Mesh(new THREE.BoxGeometry(0.75, 0.9, 0.45), shirtMat);
torsoMesh.position.y = 1.25;
torsoMesh.castShadow = true;
playerRig.add(torsoMesh);

const headMesh = new THREE.Mesh(new THREE.SphereGeometry(0.36, 16, 16), skinMat);
headMesh.position.y = 2.08;
headMesh.castShadow = true;
playerRig.add(headMesh);

const hatCrown = new THREE.Mesh(new THREE.CylinderGeometry(0.36, 0.38, 0.24, 16), hatMat);
hatCrown.position.y = 2.38;
hatCrown.castShadow = true;
playerRig.add(hatCrown);

const hatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.46, 0.46, 0.05, 16), hatMat);
hatBrim.position.set(0, 2.28, 0.14);
hatBrim.castShadow = true;
playerRig.add(hatBrim);

function createArmPivot(sideSign) {
  const pivot = new THREE.Group();
  pivot.position.set(sideSign * 0.5, 1.62, 0);
  const armMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.11, 0.72, 10), skinMat);
  armMesh.position.y = -0.32;
  armMesh.castShadow = true;
  pivot.add(armMesh);
  playerRig.add(pivot);
  return pivot;
}

const leftArmPivot = createArmPivot(-1);
const rightArmPivot = createArmPivot(1);

function createLegPivot(sideSign) {
  const pivot = new THREE.Group();
  pivot.position.set(sideSign * 0.2, 0.8, 0);
  const legMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.12, 0.8, 10), pantsMat);
  legMesh.position.y = -0.4;
  legMesh.castShadow = true;
  pivot.add(legMesh);
  playerRig.add(pivot);
  return pivot;
}

const leftLegPivot = createLegPivot(-1);
const rightLegPivot = createLegPivot(1);

// ==========================================
// 6. 輸入控制（支援 e.code 與 e.key 雙保險 + 失焦重置）
// ==========================================
const keysPressed = {
  up: false,
  down: false,
  left: false,
  right: false,
};

let eJustPressed = false;

function triggerEPress() {
  eJustPressed = true;
}

function clearAllKeys() {
  keysPressed.up = false;
  keysPressed.down = false;
  keysPressed.left = false;
  keysPressed.right = false;
}

// 同時檢查 e.code 與小寫 e.key，避免輸入法或鍵盤佈局造成 WASD 漏抓
function matchMoveKey(e) {
  const code = e.code;
  const key = (e.key || "").toLowerCase();

  if (code === "ArrowUp" || code === "KeyW" || key === "w") return "up";
  if (code === "ArrowDown" || code === "KeyS" || key === "s") return "down";
  if (code === "ArrowLeft" || code === "KeyA" || key === "a") return "left";
  if (code === "ArrowRight" || code === "KeyD" || key === "d") return "right";
  return null;
}

window.addEventListener("keydown", (e) => {
  // 如果正在玩 iframe 遊戲，主視窗不攔截按鍵
  if (!gameModalEl.classList.contains("hidden")) return;

  const dir = matchMoveKey(e);
  if (dir) {
    keysPressed[dir] = true;
    e.preventDefault();
    return;
  }

  if (e.code === "KeyE" || (e.key || "").toLowerCase() === "e") {
    if (!e.repeat) triggerEPress();
  }
});

window.addEventListener("keyup", (e) => {
  const dir = matchMoveKey(e);
  if (dir) {
    keysPressed[dir] = false;
  }
});

// 視窗失去焦點或切換分頁時清空按鍵狀態，避免按鍵卡住
window.addEventListener("blur", clearAllKeys);
document.addEventListener("visibilitychange", () => {
  if (document.hidden) clearAllKeys();
});

// 手機方向鍵事件
document.querySelectorAll(".dpad-btn").forEach((btn) => {
  const dir = btn.dataset.dir;
  const setDir = (active) => {
    keysPressed[dir] = active;
    btn.classList.toggle("pressed", active);
  };

  btn.addEventListener("pointerdown", (e) => {
    e.preventDefault();
    btn.setPointerCapture(e.pointerId);
    setDir(true);
  });
  btn.addEventListener("pointerup", (e) => {
    e.preventDefault();
    setDir(false);
  });
  btn.addEventListener("pointercancel", () => setDir(false));
});

// 手機圓形 E 按鈕事件
const btnE = document.getElementById("btn-e");
btnE.addEventListener("pointerdown", (e) => {
  e.preventDefault();
  btnE.classList.add("pressed");
  triggerEPress();
});
btnE.addEventListener("pointerup", () => btnE.classList.remove("pressed"));
btnE.addEventListener("pointercancel", () => btnE.classList.remove("pressed"));

// ==========================================
// 7. 碰撞偵測與小鎮邊界限制
// ==========================================
const PLAYER_RADIUS = 0.42;

function canMoveTo(nextX, nextZ) {
  const limit = TOWN_HALF - PLAYER_RADIUS - 0.2;
  if (nextX < -limit || nextX > limit || nextZ < -limit || nextZ > limit) {
    return false;
  }

  for (const box of colliders) {
    const closestX = Math.max(box.minX, Math.min(nextX, box.maxX));
    const closestZ = Math.max(box.minZ, Math.min(nextZ, box.maxZ));
    const dx = nextX - closestX;
    const dz = nextZ - closestZ;
    if (dx * dx + dz * dz < PLAYER_RADIUS * PLAYER_RADIUS) {
      return false;
    }
  }
  return true;
}

// ==========================================
// 8. 遊戲狀態機與 p5.js iframe 通訊
// ==========================================
const GameState = {
  EXPLORE: "EXPLORE",
  OPENING_DOOR: "OPENING_DOOR",
  ENTERING: "ENTERING",
  PLAYING: "PLAYING",
  EXITING: "EXITING",
};

let state = GameState.EXPLORE;
let walkPhase = 0;
let doorAngle = 0;
const DOOR_OPEN_ANGLE = -Math.PI * 0.55;

let enterTimer = 0;
let exitTimer = 0;
let bannerTimeout = null;

function showPrompt(text) {
  promptEl.textContent = text;
  promptEl.classList.remove("hidden");
}

function hidePrompt() {
  promptEl.classList.add("hidden");
}

function showClearBanner(score) {
  clearBannerEl.textContent = `闖關完成！得分 ${score} / 3`;
  clearBannerEl.classList.remove("hidden");
  if (bannerTimeout) clearTimeout(bannerTimeout);
  bannerTimeout = setTimeout(() => {
    clearBannerEl.classList.add("hidden");
  }, 5000);
}

function openArcadeGame() {
  state = GameState.PLAYING;
  clearAllKeys();
  hidePrompt();
  gameModalEl.classList.remove("hidden");

  gameIframeEl.onload = () => {
    try {
      gameIframeEl.contentWindow.focus();
    } catch (_) {
      // 忽略同源例外
    }
  };
  gameIframeEl.src = "./game/index.html";
  fadeOverlayEl.classList.remove("active");
}

function closeArcadeGameAndExit(score) {
  gameModalEl.classList.add("hidden");
  gameIframeEl.src = "about:blank";
  clearAllKeys();

  playerRoot.position.set(arcadeInfo.x, 0, arcadeInfo.z - arcadeInfo.depth / 2 + 0.5);
  playerRoot.rotation.y = Math.PI;

  doorAngle = DOOR_OPEN_ANGLE;
  doorPivot.rotation.y = doorAngle;

  exitTimer = 0;
  state = GameState.EXITING;
  fadeOverlayEl.classList.remove("active");
  showClearBanner(score);

  // 讓主視窗重新取得焦點，確保鍵盤立刻可用
  window.focus();
}

window.addEventListener("message", (event) => {
  const data = event.data;
  if (data && data.type === "game-cleared") {
    const score = typeof data.score === "number" ? data.score : 0;
    closeArcadeGameAndExit(score);
  }
});

// ==========================================
// 9. 主迴圈：移動、動畫、門軸、相機跟隨
// ==========================================
const clock = new THREE.Clock();
const camDesiredPos = new THREE.Vector3();
const camLookTarget = new THREE.Vector3();

// 初始化相機位置，避免第一幀從原點飛過來
camera.position.set(playerRoot.position.x, 7.5, playerRoot.position.z + 9.5);

function animateLimbs(isMoving, delta, raiseHands = false) {
  if (raiseHands) {
    leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, -Math.PI * 0.85, delta * 10);
    rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, -Math.PI * 0.85, delta * 10);
    leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, delta * 10);
    rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, delta * 10);
    return;
  }

  if (isMoving) {
    walkPhase += delta * 11;
    const swing = Math.sin(walkPhase) * 0.65;
    leftLegPivot.rotation.x = swing;
    rightLegPivot.rotation.x = -swing;
    leftArmPivot.rotation.x = -swing * 0.8;
    rightArmPivot.rotation.x = swing * 0.8;
  } else {
    walkPhase = 0;
    leftLegPivot.rotation.x = THREE.MathUtils.lerp(leftLegPivot.rotation.x, 0, delta * 12);
    rightLegPivot.rotation.x = THREE.MathUtils.lerp(rightLegPivot.rotation.x, 0, delta * 12);
    leftArmPivot.rotation.x = THREE.MathUtils.lerp(leftArmPivot.rotation.x, 0, delta * 12);
    rightArmPivot.rotation.x = THREE.MathUtils.lerp(rightArmPivot.rotation.x, 0, delta * 12);
  }
}

function update(delta) {
  const distToDoor = Math.hypot(
    playerRoot.position.x - doorWorldPos.x,
    playerRoot.position.z - doorWorldPos.z
  );

  if (state === GameState.EXPLORE) {
    playerRig.position.y = 0;

    // 螢幕直覺方向：W/↑ 往畫面深處(-Z)、S/↓ 往畫面近處(+Z)、A/← 往左(-X)、D/→ 往右(+X)
    let moveX = 0;
    let moveZ = 0;
    if (keysPressed.up) moveZ -= 1;
    if (keysPressed.down) moveZ += 1;
    if (keysPressed.left) moveX -= 1;
    if (keysPressed.right) moveX += 1;

    const isMoving = moveX !== 0 || moveZ !== 0;
    if (isMoving) {
      const len = Math.hypot(moveX, moveZ);
      moveX /= len;
      moveZ /= len;

      const speed = 6.5;
      const nextX = playerRoot.position.x + moveX * speed * delta;
      const nextZ = playerRoot.position.z + moveZ * speed * delta;

      if (canMoveTo(nextX, playerRoot.position.z)) {
        playerRoot.position.x = nextX;
      }
      if (canMoveTo(playerRoot.position.x, nextZ)) {
        playerRoot.position.z = nextZ;
      }

      // 讓主角轉向移動方向
      const targetYaw = Math.atan2(moveX, moveZ);
      let diff = targetYaw - playerRoot.rotation.y;
      while (diff > Math.PI) diff -= Math.PI * 2;
      while (diff < -Math.PI) diff += Math.PI * 2;
      playerRoot.rotation.y += diff * Math.min(1, delta * 15);
    }

    animateLimbs(isMoving, delta, false);

    if (distToDoor <= 2.0) {
      showPrompt("按 E 開門");
      if (eJustPressed) {
        state = GameState.OPENING_DOOR;
        hidePrompt();
      }
    } else {
      hidePrompt();
    }
  } else if (state === GameState.OPENING_DOOR) {
    animateLimbs(false, delta, false);
    doorAngle = THREE.MathUtils.lerp(doorAngle, DOOR_OPEN_ANGLE, delta * 6);
    doorPivot.rotation.y = doorAngle;

    if (Math.abs(doorAngle - DOOR_OPEN_ANGLE) < 0.06) {
      doorAngle = DOOR_OPEN_ANGLE;
      doorPivot.rotation.y = doorAngle;
      enterTimer = 0;
      state = GameState.ENTERING;
      fadeOverlayEl.classList.add("active");
    }
  } else if (state === GameState.ENTERING) {
    enterTimer += delta;
    playerRoot.position.z += 2.6 * delta;
    playerRoot.rotation.y = 0;
    animateLimbs(true, delta, false);

    if (enterTimer >= 0.75) {
      openArcadeGame();
    }
  } else if (state === GameState.EXITING) {
    exitTimer += delta;

    if (exitTimer < 0.9) {
      playerRoot.position.z -= 4.2 * delta;
      playerRoot.rotation.y = Math.PI;
      playerRig.position.y = 0;
      animateLimbs(true, delta, false);
    } else if (exitTimer < 1.7) {
      const jumpProgress = (exitTimer - 0.9) / 0.8;
      playerRig.position.y = Math.sin(jumpProgress * Math.PI) * 1.1;
      animateLimbs(false, delta, true);
    } else {
      playerRig.position.y = 0;
      animateLimbs(false, delta, false);
      doorAngle = THREE.MathUtils.lerp(doorAngle, 0, delta * 6);
      doorPivot.rotation.y = doorAngle;

      if (Math.abs(doorAngle) < 0.03) {
        doorAngle = 0;
        doorPivot.rotation.y = 0;
        state = GameState.EXPLORE;
      }
    }
  }

  eJustPressed = false;

  // 採用穩定的俯視斜角跟隨（後上方略偏南），轉彎時 W/A/S/D 方向不會亂轉
  camDesiredPos.set(
    playerRoot.position.x,
    playerRoot.position.y + 7.5,
    playerRoot.position.z + 9.5
  );
  camera.position.lerp(camDesiredPos, Math.min(1, delta * 7));

  camLookTarget.set(
    playerRoot.position.x,
    playerRoot.position.y + 1.2,
    playerRoot.position.z
  );
  camera.lookAt(camLookTarget);
}

function renderLoop() {
  requestAnimationFrame(renderLoop);
  const delta = Math.min(clock.getDelta(), 0.05);
  update(delta);
  renderer.render(scene, camera);
}

window.addEventListener("resize", () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
});

renderLoop();
```
:::
:::info
**style.css**
```css=
/* 全螢幕重置與禁止預設捲動 */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  user-select: none;
  -webkit-user-select: none;
  -webkit-touch-callout: none;
}

html,
body {
  width: 100%;
  height: 100%;
  overflow: hidden;
  background-color: #141824;
  font-family: "Noto Sans TC", "Microsoft JhengHei", system-ui, sans-serif;
}

/* 3D 畫布全螢幕 */
#scene-container {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  z-index: 1;
}

/* 過關橫幅：畫面上方中央 */
#clear-banner {
  position: fixed;
  top: 24px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 25;
  padding: 12px 28px;
  border-radius: 999px;
  background: rgba(20, 16, 40, 0.9);
  border: 2px solid #ff4fd8;
  color: #fff2fc;
  font-size: clamp(18px, 2.6vw, 26px);
  font-weight: 700;
  letter-spacing: 1px;
  box-shadow: 0 0 24px rgba(255, 79, 216, 0.55);
  pointer-events: none;
  transition: opacity 0.35s ease, transform 0.35s ease;
}

#clear-banner.hidden {
  opacity: 0;
  transform: translate(-50%, -16px);
}

/* 提示文字：桌機預設在畫面下方中央 */
#prompt-text {
  position: fixed;
  bottom: 32px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 15;
  padding: 10px 22px;
  border-radius: 12px;
  background: rgba(15, 18, 30, 0.85);
  border: 1.5px solid rgba(255, 255, 255, 0.35);
  color: #ffffff;
  font-size: 18px;
  font-weight: 600;
  letter-spacing: 0.5px;
  pointer-events: none;
  transition: opacity 0.2s ease;
}

#prompt-text.hidden {
  opacity: 0;
}

/* 進出店鋪用的黑幕遮罩 */
#fade-overlay {
  position: fixed;
  inset: 0;
  z-index: 20;
  background: #000000;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.45s ease;
}

#fade-overlay.active {
  opacity: 1;
  pointer-events: auto;
}

/* 全螢幕蓋在 3D 畫面上方的 p5.js 遊戲容器 */
#game-modal {
  position: fixed;
  inset: 0;
  z-index: 30;
  background: #000000;
  display: flex;
}

#game-modal.hidden {
  display: none;
}

#game-iframe {
  width: 100%;
  height: 100%;
  border: none;
  display: block;
}

/* 桌機預設隱藏手機觸控按鈕 */
#mobile-controls {
  display: none;
}

/* 手機或窄螢幕 / 觸控模式（包含 F12 切換手機模式） */
@media (max-width: 900px), (hover: none) and (pointer: coarse) {
  #mobile-controls {
    display: block;
    position: fixed;
    inset: 0;
    z-index: 18;
    pointer-events: none;
  }

  /* 手機時提示文字改放畫面上方 */
  #prompt-text {
    top: 22px;
    bottom: auto;
    font-size: 16px;
    padding: 8px 18px;
  }

  /* 左下角 ↑↓←→ 方向按鈕 */
  #dpad {
    position: fixed;
    left: 22px;
    bottom: 22px;
    width: 156px;
    height: 156px;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(3, 1fr);
    gap: 6px;
    pointer-events: auto;
  }

  .dpad-btn {
    background: rgba(24, 28, 44, 0.78);
    border: 2px solid rgba(255, 255, 255, 0.4);
    border-radius: 12px;
    color: #ffffff;
    font-size: 22px;
    font-weight: 700;
    touch-action: none;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .dpad-btn:active,
  .dpad-btn.pressed {
    background: rgba(255, 79, 216, 0.85);
    border-color: #ffffff;
    transform: scale(0.95);
  }

  .dpad-btn.up {
    grid-column: 2;
    grid-row: 1;
  }
  .dpad-btn.left {
    grid-column: 1;
    grid-row: 2;
  }
  .dpad-btn.right {
    grid-column: 3;
    grid-row: 2;
  }
  .dpad-btn.down {
    grid-column: 2;
    grid-row: 3;
  }

  /* 右下角圓形 E 按鈕 */
  #btn-e {
    position: fixed;
    right: 26px;
    bottom: 34px;
    width: 78px;
    height: 78px;
    border-radius: 50%;
    background: rgba(138, 43, 226, 0.85);
    border: 3px solid #ff66e0;
    color: #ffffff;
    font-size: 28px;
    font-weight: 800;
    box-shadow: 0 0 18px rgba(255, 102, 224, 0.6);
    pointer-events: auto;
    touch-action: none;
  }

  #btn-e:active,
  #btn-e.pressed {
    background: rgba(255, 79, 216, 0.95);
    transform: scale(0.94);
  }
}
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 5 / 8 項（打包時間：2026/12/15 11:30:00）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [ ] 驗收條件全部通過（0 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（2 / 3）
- [x] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [x] 程式每一段都有中文註解　*自行勾選*
- [x] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [x] 繳交資料夾已上傳到學校作業區　*自行勾選*
