<!doctype html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="theme-color" content="#14161a" />
  <title>Peugeot 205 GT Restoration Simulator</title>
  <style>
    :root { --sat: env(safe-area-inset-top); --sar: env(safe-area-inset-right); --sab: env(safe-area-inset-bottom); --sal: env(safe-area-inset-left); }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; -webkit-touch-callout: none; user-select: none; -webkit-user-select: none; }
    html, body { margin: 0; height: 100%; overflow: hidden; background: #14161a; color: #eee; font-family: -apple-system, system-ui, Helvetica, Arial, sans-serif; touch-action: none; overscroll-behavior: none; }
    #game { position: fixed; inset: 0; display: block; width: 100%; height: 100%; }
    #ui { position: fixed; inset: 0; pointer-events: none; }
    #ui > * { pointer-events: auto; }
  </style>
</head>
<body>
  <canvas id="game"></canvas>
  <div id="ui"></div>
  <script>window.P205_SERVER_URL = ''; /* optionnel : mets ici l'URL de ton serveur */</script>
  <script type="importmap">{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"}}</script>
  <script type="module">
import * as THREE from 'three';
import { io } from 'https://cdn.socket.io/4.7.5/socket.io.esm.min.js';
const __vehicle_peugeot205 = (() => {

/**
 * Peugeot 205 GT (1989) — MODÈLE PROVISOIRE PROCÉDURAL.
 * Ce n'est PAS une modélisation fidèle : simples volumes pour valider échelle,
 * placement et architecture modulaire (capot, portes, hayon, roues = groupes
 * séparés prêts à devenir des pièces indépendantes en V3).
 * Dimensions : volontairement approximatives (non vérifiées) — à remplacer par un GLB sous licence.
 * Aucune donnée mécanique constructeur n'est présente ici.
 */

const CAR_MODEL_STATUS = 'PROVISOIRE';

const matCache = new Map();
function std(color, rough = 0.5, metal = 0.0) {
  const k = `${color}-${rough}-${metal}`;
  if (!matCache.has(k)) matCache.set(k, new THREE.MeshStandardMaterial({ color, roughness: rough, metalness: metal }));
  return matCache.get(k);
}

function box(w, h, d, mat, x = 0, y = 0, z = 0) {
  const m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mat);
  m.position.set(x, y, z);
  m.castShadow = true;
  m.receiveShadow = true;
  return m;
}

/**
 * Crée une voiture. Avant de la voiture = +Z.
 * @param {{id:string, paint:number, rim:number}} opts
 */
function createPeugeot205GT({ id, paint = 0xb01020, rim = 0xcccccc }) {
  const car = new THREE.Group();
  car.name = `car:${id}`;
  car.userData = { carId: id, model: 'peugeot-205-gt-1989', modelStatus: CAR_MODEL_STATUS, parts: {} };

  const paintMat = new THREE.MeshStandardMaterial({ color: paint, roughness: 0.28, metalness: 0.45 });
  const glass = new THREE.MeshStandardMaterial({ color: 0x20303a, roughness: 0.05, metalness: 0.2, transparent: true, opacity: 0.55 });
  const black = std(0x15161a, 0.8);
  const rubber = std(0x101010, 0.95);
  const chrome = std(0xdddddd, 0.15, 0.9);
  const rimMat = new THREE.MeshStandardMaterial({ color: rim, roughness: 0.25, metalness: 0.85 });

  // Dimensions approximatives en mètres (provisoires).
  const L = 3.7, W = 1.58, wheelR = 0.29;

  // Coque basse
  const shell = new THREE.Group(); shell.name = 'shell';
  shell.add(box(W, 0.5, L, paintMat, 0, 0.55, 0));
  // Habitacle / toit
  shell.add(box(W - 0.06, 0.5, 1.9, paintMat, 0, 1.05, -0.35));
  // Vitrage (volumes simples)
  shell.add(box(W - 0.04, 0.38, 1.7, glass, 0, 1.06, -0.35));
  // Pare-chocs
  shell.add(box(W + 0.04, 0.2, 0.12, black, 0, 0.42, L / 2 + 0.04));
  shell.add(box(W + 0.04, 0.2, 0.12, black, 0, 0.42, -L / 2 - 0.04));
  // Phares et feux (volumes)
  shell.add(box(0.38, 0.14, 0.05, std(0xfff2c0, 0.2, 0.2), 0.52, 0.66, L / 2 + 0.01));
  shell.add(box(0.38, 0.14, 0.05, std(0xfff2c0, 0.2, 0.2), -0.52, 0.66, L / 2 + 0.01));
  shell.add(box(0.3, 0.16, 0.05, std(0xaa1111, 0.3), 0.58, 0.72, -L / 2 - 0.01));
  shell.add(box(0.3, 0.16, 0.05, std(0xaa1111, 0.3), -0.58, 0.72, -L / 2 - 0.01));
  car.add(shell);

  // Capot (groupe pivot à l'arrière du capot, prêt pour V3)
  const hood = new THREE.Group(); hood.name = 'hood';
  hood.position.set(0, 0.82, 0.62);
  hood.add(box(W - 0.04, 0.05, 1.0, paintMat, 0, 0, 0.5));
  car.add(hood);
  car.userData.parts.hood = hood;

  // Portes (2 côtés, pivot avant) — provisoires
  for (const side of [-1, 1]) {
    const door = new THREE.Group(); door.name = side < 0 ? 'door_L' : 'door_R';
    door.position.set(side * (W / 2), 0.8, 0.55);
    door.add(box(0.05, 0.62, 1.0, paintMat, 0, 0, -0.5));
    car.add(door);
    car.userData.parts[door.name] = door;
  }

  // Hayon
  const hatch = new THREE.Group(); hatch.name = 'hatch';
  hatch.position.set(0, 1.2, -1.3);
  hatch.add(box(W - 0.1, 0.5, 0.05, glass, 0, -0.2, -0.0));
  car.add(hatch);
  car.userData.parts.hatch = hatch;

  // Roues
  const wheels = [];
  for (const [sx, sz] of [[1, 1.15], [-1, 1.15], [1, -1.1], [-1, -1.1]]) {
    const w = new THREE.Group(); w.name = `wheel_${sx > 0 ? 'R' : 'L'}${sz > 0 ? 'F' : 'R'}`;
    const tire = new THREE.Mesh(new THREE.CylinderGeometry(wheelR, wheelR, 0.19, 20), rubber);
    tire.rotation.z = Math.PI / 2; tire.castShadow = true;
    const disc = new THREE.Mesh(new THREE.CylinderGeometry(wheelR * 0.62, wheelR * 0.62, 0.2, 14), rimMat);
    disc.rotation.z = Math.PI / 2;
    w.add(tire, disc);
    w.position.set(sx * (W / 2 - 0.05), wheelR, sz);
    car.add(w);
    wheels.push(w);
    car.userData.parts[w.name] = w;
  }

  // Ombre de contact simple (plan sombre)
  const blob = new THREE.Mesh(new THREE.PlaneGeometry(W + 0.5, L + 0.5), new THREE.MeshBasicMaterial({ color: 0x000000, transparent: true, opacity: 0.28, depthWrite: false }));
  blob.rotation.x = -Math.PI / 2; blob.position.y = 0.01;
  car.add(blob);

  car.userData.size = { w: W, l: L };
  return car;
}

return { CAR_MODEL_STATUS, createPeugeot205GT };
})();

const __workshop_garage = (() => {

/**
 * Hangar provisoire (V1) : volumes simples.
 * Contient les emplacements prévus par le cahier des charges. Les éléments
 * « interactifs » (servantes, ordinateur, cabine de peinture…) ne sont que du décor
 * à ce stade ; leurs fonctions viennent aux versions 4 à 7.
 */

const HANGAR = { halfW: 22, halfD: 16, height: 9 };
const CAR_SPOTS = [
  { slot: 0, x: -7, z: -2, rotY: 0 },
  { slot: 1, x: 7, z: -2, rotY: 0 },
];
const SPAWNS = [
  { x: -7, z: 4 },
  { x: 7, z: 4 },
];

function mat(color, r = 0.7, m = 0) { return new THREE.MeshStandardMaterial({ color, roughness: r, metalness: m }); }
function box(w, h, d, material, x, y, z, shadow = true) {
  const mesh = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), material);
  mesh.position.set(x, y, z);
  mesh.castShadow = shadow; mesh.receiveShadow = true;
  return mesh;
}

/** Retourne { group, colliders } ; colliders = AABB 2D {minX,maxX,minZ,maxZ}. */
function buildGarage() {
  const g = new THREE.Group(); g.name = 'garage';
  const colliders = [];
  const { halfW, halfD, height } = HANGAR;
  const addCol = (x, z, w, d) => colliders.push({ minX: x - w / 2, maxX: x + w / 2, minZ: z - d / 2, maxZ: z + d / 2 });

  // Sol béton
  const floor = new THREE.Mesh(new THREE.PlaneGeometry(halfW * 2, halfD * 2), mat(0x5c5f63, 0.9));
  floor.rotation.x = -Math.PI / 2; floor.receiveShadow = true; g.add(floor);

  // Marquage au sol des deux zones
  for (const s of CAR_SPOTS) {
    const zone = new THREE.Mesh(new THREE.PlaneGeometry(7.5, 11), new THREE.MeshBasicMaterial({ color: s.slot === 0 ? 0x2b6cb0 : 0xc05621, transparent: true, opacity: 0.18 }));
    zone.rotation.x = -Math.PI / 2; zone.position.set(s.x, 0.012, s.z + 1); g.add(zone);
  }

  // Murs
  const wallMat = mat(0x8a8d90, 0.95);
  g.add(box(halfW * 2, height, 0.4, wallMat, 0, height / 2, -halfD, false));
  g.add(box(halfW * 2, height, 0.4, wallMat, 0, height / 2, halfD, false));
  g.add(box(0.4, height, halfD * 2, wallMat, -halfW, height / 2, 0, false));
  g.add(box(0.4, height, halfD * 2, wallMat, halfW, height / 2, 0, false));

  // Charpente
  const beam = mat(0x3a3d42, 0.6, 0.5);
  for (let x = -18; x <= 18; x += 6) g.add(box(0.3, 0.4, halfD * 2, beam, x, height - 0.2, 0, false));
  for (let z = -12; z <= 12; z += 6) g.add(box(halfW * 2, 0.3, 0.3, beam, 0, height - 0.6, z, false));

  // Ponts élévateurs (décor V1, non fonctionnels) sous/près des voitures
  const lift = mat(0xd69e2e, 0.5, 0.6);
  for (const s of CAR_SPOTS) {
    for (const sx of [-1.4, 1.4]) g.add(box(0.2, 3.2, 0.2, lift, s.x + sx, 1.6, s.z - 0.2));
    g.add(box(3.2, 0.1, 0.2, lift, s.x, 3.2, s.z - 0.2));
  }
  // Pont élévateur supplémentaire (zone dessous de caisse)
  g.add(box(0.2, 3.2, 0.2, lift, 0, 1.6, -9)); g.add(box(0.2, 3.2, 0.2, lift, 2.8, 1.6, -9)); g.add(box(3.0, 0.1, 0.2, lift, 1.4, 3.2, -9));

  // Servantes (une par joueur) — décor
  const toolbox = mat(0xb91c1c, 0.4, 0.5);
  const toolboxB = mat(0x1d4ed8, 0.4, 0.5);
  const tb1 = box(1.2, 1.0, 0.6, toolbox, -11.5, 0.5, 3); g.add(tb1); addCol(-11.5, 3, 1.2, 0.6);
  const tb2 = box(1.2, 1.0, 0.6, toolboxB, 11.5, 0.5, 3); g.add(tb2); addCol(11.5, 3, 1.2, 0.6);
  for (const t of [tb1, tb2]) for (let i = 0; i < 4; i++) {
    const front = box(1.1, 0.02, 0.02, mat(0xdddddd, 0.3, 0.9), t.position.x, 0.2 + i * 0.22, t.position.z + 0.31, false); g.add(front);
  }

  // Établis
  const wood = mat(0x8b6b43, 0.8);
  const steel = mat(0x4a4f55, 0.5, 0.6);
  for (const [x, z] of [[-17, -10], [17, -10], [-17, 8], [17, 8]]) {
    g.add(box(3, 0.1, 1.1, wood, x, 0.95, z));
    for (const [lx, lz] of [[-1.4, -0.45], [1.4, -0.45], [-1.4, 0.45], [1.4, 0.45]]) g.add(box(0.1, 0.95, 0.1, steel, x + lx, 0.47, z + lz));
    addCol(x, z, 3, 1.1);
  }

  // Étagères de stockage (mur du fond)
  for (let x = -16; x <= 16; x += 8) {
    for (let level = 0; level < 4; level++) g.add(box(3.4, 0.08, 0.8, steel, x, 0.5 + level * 0.9, -halfD + 0.8));
    for (const lx of [-1.7, 1.7]) g.add(box(0.08, 3.6, 0.8, steel, x + lx, 1.8, -halfD + 0.8));
    addCol(x, -halfD + 0.8, 3.5, 0.9);
  }

  // Bureau + ordinateur (décor — boutique en V6)
  g.add(box(2.2, 0.08, 1.0, wood, 0, 0.78, 13)); addCol(0, 13, 2.2, 1.0);
  g.add(box(0.7, 0.45, 0.05, mat(0x111111, 0.3, 0.2), 0, 1.1, 13.2));
  g.add(box(0.6, 0.35, 0.02, new THREE.MeshBasicMaterial({ color: 0x3b82f6 }), 0, 1.1, 13.17, false));

  // Cabine de peinture (décor — V7)
  const booth = mat(0xe5e7eb, 0.7);
  g.add(box(6, 4, 0.1, booth, 14, 2, -14.5)); g.add(box(0.1, 4, 4, booth, 11, 2, -12.5)); g.add(box(0.1, 4, 4, booth, 17, 2, -12.5));
  addCol(14, -14.5, 6, 0.3);

  // Zone de livraison (palettes/colis décor — V6)
  for (let i = 0; i < 3; i++) g.add(box(0.7, 0.5, 0.6, mat(0xb08455, 0.9), -19.3 + i * 0.1, 0.25 + i * 0.5, 13 - i * 0.2));
  addCol(-19.2, 12.5, 1.2, 1.4);

  // Éclairage
  g.add(new THREE.HemisphereLight(0xdfe8ff, 0x555555, 0.65));
  const sun = new THREE.DirectionalLight(0xffffff, 0.9);
  sun.position.set(8, 16, 6); sun.castShadow = true;
  sun.shadow.mapSize.set(1024, 1024);
  const sc = sun.shadow.camera; sc.left = -22; sc.right = 22; sc.top = 18; sc.bottom = -18; sc.near = 1; sc.far = 40;
  sun.shadow.bias = -0.0005;
  g.add(sun);
  for (const [x, z] of [[-7, -2], [7, -2], [0, 8]]) {
    const p = new THREE.PointLight(0xfff1d0, 0.7, 20, 2); p.position.set(x, height - 1.2, z); g.add(p);
    g.add(box(2.4, 0.1, 0.4, new THREE.MeshBasicMaterial({ color: 0xfffbe6 }), x, height - 1, z, false));
  }

  return { group: g, colliders };
}

return { HANGAR, CAR_SPOTS, SPAWNS, buildGarage };
})();

const __player_character = (() => {

/**
 * Personnage mécanicien provisoire (volumes simples) avec animation procédurale.
 * Modèle face à +Z. États d'animation : 'idle' | 'walk' | 'run'. Accroupi : booléen.
 */

function limb(w, h, d, material, pivotY) {
  const pivot = new THREE.Group();
  const m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), material);
  m.position.y = -h / 2; m.castShadow = true;
  pivot.add(m); pivot.position.y = pivotY;
  return pivot;
}

function makeLabel(text) {
  const c = document.createElement('canvas'); c.width = 256; c.height = 64;
  const ctx = c.getContext('2d');
  ctx.fillStyle = 'rgba(0,0,0,0.55)'; ctx.roundRect(4, 8, 248, 48, 12); ctx.fill();
  ctx.fillStyle = '#fff'; ctx.font = 'bold 28px sans-serif'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
  ctx.fillText(text.slice(0, 14), 128, 33);
  const tex = new THREE.CanvasTexture(c);
  const s = new THREE.Sprite(new THREE.SpriteMaterial({ map: tex, depthTest: false, transparent: true }));
  s.scale.set(1.2, 0.3, 1); s.renderOrder = 10;
  return s;
}

class Character {
  constructor({ name = 'Joueur', suit = 0x1d4ed8, glove = 0x222222 } = {}) {
    this.root = new THREE.Group();
    this.body = new THREE.Group(); // contient tout, pour accroupissement
    this.root.add(this.body);
    this.phase = 0; this.crouch = 0; this.crouchTarget = 0;

    const suitMat = new THREE.MeshStandardMaterial({ color: suit, roughness: 0.8 });
    const skin = new THREE.MeshStandardMaterial({ color: 0xe0b08a, roughness: 0.7 });
    const boot = new THREE.MeshStandardMaterial({ color: 0x2a2018, roughness: 0.9 });
    const gloveMat = new THREE.MeshStandardMaterial({ color: glove, roughness: 0.9 });

    this.torso = new THREE.Mesh(new THREE.BoxGeometry(0.46, 0.6, 0.26), suitMat);
    this.torso.position.y = 1.2; this.torso.castShadow = true; this.body.add(this.torso);

    this.head = new THREE.Group(); this.head.position.y = 1.62;
    const headMesh = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.26, 0.24), skin); headMesh.castShadow = true;
    const cap = new THREE.Mesh(new THREE.BoxGeometry(0.26, 0.08, 0.28), new THREE.MeshStandardMaterial({ color: 0x111111 }));
    cap.position.set(0, 0.14, 0.01);
    this.head.add(headMesh, cap); this.body.add(this.head);

    this.armL = limb(0.12, 0.55, 0.12, suitMat, 1.47); this.armL.position.x = -0.3;
    this.armR = limb(0.12, 0.55, 0.12, suitMat, 1.47); this.armR.position.x = 0.3;
    for (const a of [this.armL, this.armR]) {
      const hand = new THREE.Mesh(new THREE.BoxGeometry(0.13, 0.12, 0.13), gloveMat); hand.position.y = -0.58; a.add(hand);
      this.body.add(a);
    }
    this.legL = limb(0.16, 0.8, 0.16, suitMat, 0.9); this.legL.position.x = -0.12;
    this.legR = limb(0.16, 0.8, 0.16, suitMat, 0.9); this.legR.position.x = 0.12;
    for (const l of [this.legL, this.legR]) {
      const shoe = new THREE.Mesh(new THREE.BoxGeometry(0.17, 0.1, 0.26), boot); shoe.position.set(0, -0.82, 0.04); l.add(shoe);
      this.body.add(l);
    }

    this.label = makeLabel(name); this.label.position.y = 2.05; this.root.add(this.label);
    this.eyeHeight = 1.62;
  }

  setName(name) {
    const old = this.label; this.root.remove(old); old.material.map.dispose(); old.material.dispose();
    this.label = makeLabel(name); this.label.position.y = 2.05; this.root.add(this.label);
  }

  setCrouch(on) { this.crouchTarget = on ? 1 : 0; }

  /** @param {'idle'|'walk'|'run'} anim */
  update(dt, anim) {
    const speedF = anim === 'run' ? 11 : anim === 'walk' ? 7 : 0;
    const amp = anim === 'run' ? 0.9 : anim === 'walk' ? 0.55 : 0;
    this.phase += dt * speedF;
    const s = Math.sin(this.phase) * amp;
    const k = 1 - Math.min(1, dt * 10);
    this.legL.rotation.x = this.legL.rotation.x * k + s * (1 - k);
    this.legR.rotation.x = this.legR.rotation.x * k - s * (1 - k);
    this.armL.rotation.x = this.armL.rotation.x * k - s * 0.8 * (1 - k);
    this.armR.rotation.x = this.armR.rotation.x * k + s * 0.8 * (1 - k);
    if (anim === 'idle') { this.body.position.y += (0 - this.body.position.y) * 0.2; }

    this.crouch += (this.crouchTarget - this.crouch) * Math.min(1, dt * 10);
    this.body.scale.y = 1 - 0.3 * this.crouch;
    this.eyeHeight = 1.62 * (1 - 0.3 * this.crouch);
    this.label.position.y = 2.05 * (1 - 0.3 * this.crouch) + 0.05;
  }
}

return { Character };
})();

const __camera_cameraRig = (() => {

/**
 * Caméra 1re / 3e personne avec transition fluide.
 * blend : 0 = première personne, 1 = troisième personne.
 * yaw/pitch pilotés par les contrôles ; en 3e personne on tourne autour du personnage.
 */
class CameraRig {
  constructor(camera) {
    this.camera = camera;
    this.yaw = 0; this.pitch = 0.25;
    this.dist = 3.6; this.targetDist = 3.6;
    this.blend = 1; this.blendTarget = 1;
    this._fp = new THREE.Vector3(); this._tp = new THREE.Vector3();
    this._look = new THREE.Vector3(); this._lookFp = new THREE.Vector3(); this._lookTp = new THREE.Vector3();
  }

  get isFirstPerson() { return this.blendTarget === 0; }
  toggle() { this.blendTarget = this.blendTarget === 1 ? 0 : 1; }

  /** Rotation par glissement (px → rad). */
  rotate(dx, dy) {
    this.yaw -= dx * 0.005;
    const sign = this.blendTarget === 0 ? -1 : 1; // 1re personne : glisser vers le bas = regarder en bas
    this.pitch += dy * 0.004 * sign;
    this.pitch = THREE.MathUtils.clamp(this.pitch, this.blendTarget === 0 ? -1.3 : -0.1, this.blendTarget === 0 ? 1.3 : 1.2);
  }

  zoom(delta) { this.targetDist = THREE.MathUtils.clamp(this.targetDist + delta, 1.8, 9); }

  update(dt, pos, eyeHeight) {
    this.blend += (this.blendTarget - this.blend) * Math.min(1, dt * 8);
    this.dist += (this.targetDist - this.dist) * Math.min(1, dt * 8);

    const sy = Math.sin(this.yaw), cy = Math.cos(this.yaw);
    // 1re personne
    this._fp.set(pos.x, pos.y + eyeHeight, pos.z);
    const cp = Math.cos(this.pitch), sp = Math.sin(this.pitch);
    this._lookFp.set(this._fp.x - sy * cp * 5, this._fp.y + sp * 5, this._fp.z - cy * cp * 5);
    // 3e personne
    const tx = pos.x, ty = pos.y + eyeHeight * 0.9, tz = pos.z;
    const p3 = THREE.MathUtils.clamp(this.pitch, -0.1, 1.2);
    this._tp.set(tx + sy * Math.cos(p3) * this.dist, ty + Math.sin(p3) * this.dist + 0.3, tz + cy * Math.cos(p3) * this.dist);
    this._lookTp.set(tx, ty, tz);

    this.camera.position.lerpVectors(this._fp, this._tp, this.blend);
    this._look.lerpVectors(this._lookFp, this._lookTp, this.blend);
    this.camera.lookAt(this._look);
  }

  /** Le personnage local est masqué quand la caméra est (quasi) à ses yeux. */
  get hideLocalBody() { return this.blend < 0.12; }
}

return { CameraRig };
})();

const __controls_touchControls = (() => {
/**
 * Commandes tactiles — MODE A (classique) :
 *  - joystick virtuel à gauche (déplacement)
 *  - glisser sur la moitié droite de l'écran = caméra
 *  - pincement à deux doigts = zoom (3e personne)
 *  - boutons : caméra, courir (bascule), s'accroupir (bascule)
 * Clavier (tests sur ordinateur) : ZQSD/WASD/flèches, Maj = courir, C = accroupi, V = caméra.
 * Le MODE B (tactile direct) n'est pas encore implémenté et n'est pas proposé dans l'interface.
 */
class TouchControls {
  constructor(uiRoot, callbacks) {
    this.cb = callbacks; // { onLook(dx,dy), onZoom(d), onToggleCamera(), onToggleCrouch() }
    this.move = { x: 0, y: 0 };
    this.run = false;
    this.keys = new Set();
    this.joy = { id: null, cx: 0, cy: 0 };
    this.look = { id: null, x: 0, y: 0 };
    this.pinch = new Map();
    this.pinchDist = 0;
    this.enabled = false;

    this.root = document.createElement('div');
    this.root.style.cssText = 'position:fixed;inset:0;pointer-events:none;display:none;';
    this.root.innerHTML = `
      <style>
        .tc-zone{position:absolute;top:0;bottom:0;pointer-events:auto;touch-action:none}
        .tc-left{left:0;width:45%}.tc-right{right:0;width:55%}
        .tc-base{position:absolute;width:120px;height:120px;border-radius:50%;background:rgba(255,255,255,.10);border:2px solid rgba(255,255,255,.3);display:none;transform:translate(-50%,-50%)}
        .tc-knob{position:absolute;left:50%;top:50%;width:54px;height:54px;border-radius:50%;background:rgba(255,255,255,.45);transform:translate(-50%,-50%)}
        .tc-hint{position:absolute;left:calc(var(--sal) + 36px);bottom:calc(var(--sab) + 40px);width:110px;height:110px;border-radius:50%;border:2px dashed rgba(255,255,255,.2)}
        .tc-btns{position:absolute;right:calc(var(--sar) + 14px);bottom:calc(var(--sab) + 14px);display:flex;flex-direction:column;gap:12px;pointer-events:auto}
        .tc-btn{width:64px;height:64px;border-radius:50%;border:2px solid rgba(255,255,255,.5);background:rgba(20,22,26,.6);color:#fff;font-size:12px;font-weight:600;display:flex;align-items:center;justify-content:center;text-align:center;line-height:1.1;touch-action:manipulation}
        .tc-btn.on{background:rgba(59,130,246,.8)}
      </style>
      <div class="tc-zone tc-left" id="tcL"><div class="tc-hint"></div><div class="tc-base" id="tcBase"><div class="tc-knob" id="tcKnob"></div></div></div>
      <div class="tc-zone tc-right" id="tcR"></div>
      <div class="tc-btns">
        <button class="tc-btn" id="tcCam">Vue</button>
        <button class="tc-btn" id="tcRun">Courir</button>
        <button class="tc-btn" id="tcCrouch">Accroupi</button>
      </div>`;
    uiRoot.appendChild(this.root);

    this.base = this.root.querySelector('#tcBase');
    this.knob = this.root.querySelector('#tcKnob');
    const L = this.root.querySelector('#tcL'), R = this.root.querySelector('#tcR');
    L.addEventListener('pointerdown', (e) => this._joyDown(e));
    L.addEventListener('pointermove', (e) => this._joyMove(e));
    L.addEventListener('pointerup', (e) => this._joyUp(e));
    L.addEventListener('pointercancel', (e) => this._joyUp(e));
    R.addEventListener('pointerdown', (e) => this._lookDown(e));
    R.addEventListener('pointermove', (e) => this._lookMove(e));
    R.addEventListener('pointerup', (e) => this._lookUp(e));
    R.addEventListener('pointercancel', (e) => this._lookUp(e));

    const camBtn = this.root.querySelector('#tcCam');
    const runBtn = this.root.querySelector('#tcRun');
    const crBtn = this.root.querySelector('#tcCrouch');
    camBtn.addEventListener('click', () => this.cb.onToggleCamera());
    runBtn.addEventListener('click', () => { this.run = !this.run; runBtn.classList.toggle('on', this.run); });
    crBtn.addEventListener('click', () => { const on = this.cb.onToggleCrouch(); crBtn.classList.toggle('on', !!on); });

    window.addEventListener('keydown', (e) => {
      if (!this.enabled || e.target instanceof HTMLInputElement) return;
      this.keys.add(e.code);
      if (e.code === 'KeyV') this.cb.onToggleCamera();
      if (e.code === 'KeyC') { const on = this.cb.onToggleCrouch(); crBtn.classList.toggle('on', !!on); }
    });
    window.addEventListener('keyup', (e) => this.keys.delete(e.code));
    window.addEventListener('wheel', (e) => { if (this.enabled) this.cb.onZoom(Math.sign(e.deltaY) * 0.4); }, { passive: true });
  }

  setEnabled(on) { this.enabled = on; this.root.style.display = on ? 'block' : 'none'; if (!on) { this.move.x = this.move.y = 0; this.keys.clear(); } }

  _joyDown(e) {
    if (this.joy.id !== null) return;
    this.joy.id = e.pointerId; e.currentTarget.setPointerCapture(e.pointerId);
    const r = e.currentTarget.getBoundingClientRect();
    this.joy.cx = e.clientX; this.joy.cy = e.clientY;
    this.base.style.display = 'block'; this.base.style.left = (e.clientX - r.left) + 'px'; this.base.style.top = (e.clientY - r.top) + 'px';
    this.knob.style.transform = 'translate(-50%,-50%)';
  }
  _joyMove(e) {
    if (e.pointerId !== this.joy.id) return;
    let dx = e.clientX - this.joy.cx, dy = e.clientY - this.joy.cy;
    const max = 55, len = Math.hypot(dx, dy);
    if (len > max) { dx = dx / len * max; dy = dy / len * max; }
    this.knob.style.transform = `translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px))`;
    const dead = 0.12; let nx = dx / max, ny = -dy / max;
    const m = Math.hypot(nx, ny);
    if (m < dead) { nx = 0; ny = 0; } else { const s = (m - dead) / (1 - dead) / m; nx *= s; ny *= s; }
    this.move.x = nx; this.move.y = ny;
  }
  _joyUp(e) {
    if (e.pointerId !== this.joy.id) return;
    this.joy.id = null; this.base.style.display = 'none'; this.move.x = this.move.y = 0;
  }

  _lookDown(e) {
    e.currentTarget.setPointerCapture(e.pointerId);
    this.pinch.set(e.pointerId, { x: e.clientX, y: e.clientY });
    if (this.pinch.size === 2) { this.pinchDist = this._pinchDistance(); this.look.id = null; }
    else if (this.look.id === null) { this.look.id = e.pointerId; this.look.x = e.clientX; this.look.y = e.clientY; }
  }
  _lookMove(e) {
    if (!this.pinch.has(e.pointerId)) return;
    this.pinch.set(e.pointerId, { x: e.clientX, y: e.clientY });
    if (this.pinch.size === 2) {
      const d = this._pinchDistance();
      this.cb.onZoom((this.pinchDist - d) * 0.02); this.pinchDist = d; return;
    }
    if (e.pointerId === this.look.id) {
      this.cb.onLook(e.clientX - this.look.x, e.clientY - this.look.y);
      this.look.x = e.clientX; this.look.y = e.clientY;
    }
  }
  _lookUp(e) {
    this.pinch.delete(e.pointerId);
    if (e.pointerId === this.look.id) this.look.id = null;
    if (this.pinch.size === 1 && this.look.id === null) {
      const [id, p] = [...this.pinch.entries()][0]; this.look.id = id; this.look.x = p.x; this.look.y = p.y;
    }
  }
  _pinchDistance() { const [a, b] = [...this.pinch.values()]; return Math.hypot(a.x - b.x, a.y - b.y); }

  /** Vecteur de déplacement combiné (tactile + clavier) et état de course. */
  read() {
    let x = this.move.x, y = this.move.y;
    const k = this.keys;
    if (k.has('KeyW') || k.has('KeyZ') || k.has('ArrowUp')) y += 1;
    if (k.has('KeyS') || k.has('ArrowDown')) y -= 1;
    if (k.has('KeyD') || k.has('ArrowRight')) x += 1;
    if (k.has('KeyA') || k.has('KeyQ') || k.has('ArrowLeft')) x -= 1;
    const m = Math.hypot(x, y); if (m > 1) { x /= m; y /= m; }
    return { x, y, run: this.run || k.has('ShiftLeft') || k.has('ShiftRight') };
  }
}

return { TouchControls };
})();

const __multiplayer_client = (() => {

/**
 * Client multijoueur (Socket.IO). Le mode solo n'utilise jamais ce module.
 * Événements émis : 'state' (≈ 15 Hz). Reçus : 'room', 'peer-state', 'peer-left', 'chat'.
 * Reconnexion : Socket.IO retente automatiquement ; on renvoie 'resume' avec le jeton
 * stocké pour retrouver sa place dans le salon.
 */
class NetClient {
  constructor() {
    this.socket = null;
    this.handlers = {};
    this.session = null; // { code, token, slot }
    this.status = 'off'; // off | connecting | online | reconnecting | error
  }

  on(evt, fn) { this.handlers[evt] = fn; return this; }
  _emit(evt, data) { this.handlers[evt]?.(data); }
  _setStatus(s) { this.status = s; this._emit('status', s); }

  connect(url) {
    return new Promise((resolve, reject) => {
      this._setStatus('connecting');
      this.socket = io(url, { transports: ['websocket', 'polling'], reconnection: true, reconnectionDelayMax: 4000, timeout: 8000 });
      let first = true;
      this.socket.on('connect', () => {
        this._setStatus('online');
        if (first) { first = false; resolve(); }
        else if (this.session) this.socket.emit('resume', { code: this.session.code, token: this.session.token });
      });
      this.socket.on('connect_error', (err) => { if (first) { this._setStatus('error'); reject(err); } else this._setStatus('reconnecting'); });
      this.socket.on('disconnect', () => this._setStatus('reconnecting'));
      this.socket.on('room', (r) => this._emit('room', r));
      this.socket.on('peer-state', (s) => this._emit('peer-state', s));
      this.socket.on('peer-left', (s) => this._emit('peer-left', s));
      this.socket.on('chat', (m) => this._emit('chat', m));
    });
  }

  request(evt, payload) {
    return new Promise((resolve) => this.socket.timeout(8000).emit(evt, payload, (err, res) => resolve(err ? { ok: false, error: 'Délai dépassé' } : res)));
  }

  async createRoom(name) {
    const res = await this.request('create-room', { name });
    if (res.ok) this.session = { code: res.code, token: res.token, slot: res.slot };
    return res;
  }

  async joinRoom(code, name) {
    const res = await this.request('join-room', { code: code.trim().toUpperCase(), name });
    if (res.ok) this.session = { code: res.code, token: res.token, slot: res.slot };
    return res;
  }

  sendState(state) { if (this.socket?.connected) this.socket.volatile.emit('state', state); }
  sendChat(text) { this.socket?.emit('chat', { text }); }

  leave() {
    this.socket?.emit('leave-room');
    this.socket?.disconnect();
    this.socket = null; this.session = null; this._setStatus('off');
  }
}

return { NetClient };
})();

const __interface_menu = (() => {
/**
 * Menu principal + HUD minimal. Aucun bouton fictif : seules les actions
 * réellement implémentées (solo, créer/rejoindre un salon) sont proposées.
 */
const STORE = 'p205.settings';

function loadSettings() {
  try { return { name: 'Mécano', server: window.P205_SERVER_URL || '', ...JSON.parse(localStorage.getItem(STORE) || '{}') }; }
  catch { return { name: 'Mécano', server: window.P205_SERVER_URL || '' }; }
}
function saveSettings(s) { try { localStorage.setItem(STORE, JSON.stringify(s)); } catch { /* stockage indisponible */ } }

class Menu {
  constructor(uiRoot, { onSolo, onCreate, onJoin }) {
    this.cb = { onSolo, onCreate, onJoin };
    this.settings = loadSettings();
    this.el = document.createElement('div');
    this.el.style.cssText = 'position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:linear-gradient(160deg,#0f1115cc,#1b2330cc);padding:calc(var(--sat) + 12px) calc(var(--sar) + 12px) calc(var(--sab) + 12px) calc(var(--sal) + 12px);overflow:auto;';
    this.el.innerHTML = `
      <style>
        .mn-card{width:min(440px,100%);background:#171a20;border:1px solid #2c323c;border-radius:18px;padding:18px;display:flex;flex-direction:column;gap:10px}
        .mn-card h1{margin:0;font-size:20px;line-height:1.15}.mn-card small{color:#9aa3b2}
        .mn-card input{width:100%;padding:14px;border-radius:12px;border:1px solid #394150;background:#0f1115;color:#fff;font-size:16px;user-select:text;-webkit-user-select:text}
        .mn-btn{padding:15px;border-radius:12px;border:0;font-size:16px;font-weight:700;color:#fff;background:#2563eb;touch-action:manipulation}
        .mn-btn.alt{background:#374151}.mn-btn.warn{background:#b45309}
        .mn-row{display:flex;gap:8px}.mn-row>*{flex:1}
        .mn-msg{min-height:18px;font-size:13px;color:#fca5a5}
        .mn-note{font-size:12px;color:#9aa3b2;border-top:1px solid #2c323c;padding-top:8px}
      </style>
      <div class="mn-card">
        <h1>Peugeot 205 GT<br>Restoration Simulator</h1>
        <small>V2 — hangar, 2 voitures provisoires, personnages, multijoueur de base</small>
        <label><small>Pseudonyme</small><input id="mnName" maxlength="14" autocomplete="off" /></label>
        <button class="mn-btn" id="mnSolo">Jouer en solo</button>
        <div class="mn-note">Multijoueur (serveur requis)</div>
        <label><small>Adresse du serveur</small><input id="mnServer" placeholder="https://mon-serveur.example.com" autocapitalize="off" autocorrect="off" inputmode="url" /></label>
        <button class="mn-btn alt" id="mnCreate">Créer un garage</button>
        <div class="mn-row"><input id="mnCode" placeholder="Code (ex. 205GT482)" maxlength="12" autocapitalize="characters" autocomplete="off" /><button class="mn-btn alt" id="mnJoin" style="flex:0 0 40%">Rejoindre</button></div>
        <div class="mn-msg" id="mnMsg"></div>
        <div class="mn-note">Pas encore disponible : démontage, outils, boutique, peinture, sauvegarde. Modèles de voiture et de personnage provisoires.</div>
      </div>`;
    uiRoot.appendChild(this.el);
    const q = (s) => this.el.querySelector(s);
    this.nameI = q('#mnName'); this.serverI = q('#mnServer'); this.codeI = q('#mnCode'); this.msg = q('#mnMsg');
    this.nameI.value = this.settings.name; this.serverI.value = this.settings.server;
    q('#mnSolo').onclick = () => this._go(() => this.cb.onSolo(this._cfg()));
    q('#mnCreate').onclick = () => this._go(() => this.cb.onCreate(this._cfg()));
    q('#mnJoin').onclick = () => this._go(() => this.cb.onJoin(this._cfg(), this.codeI.value));
    this.btns = [...this.el.querySelectorAll('button')];
  }

  _cfg() {
    this.settings = { name: (this.nameI.value.trim() || 'Mécano').slice(0, 14), server: this.serverI.value.trim().replace(/\/+$/, '') };
    saveSettings(this.settings);
    return this.settings;
  }

  async _go(fn) {
    this.msg.style.color = '#9aa3b2'; this.msg.textContent = 'Connexion…';
    this.btns.forEach((b) => (b.disabled = true));
    try { const err = await fn(); if (err) { this.msg.style.color = '#fca5a5'; this.msg.textContent = err; } }
    catch (e) { this.msg.style.color = '#fca5a5'; this.msg.textContent = 'Erreur : ' + (e?.message || e); }
    this.btns.forEach((b) => (b.disabled = false));
  }

  hide() { this.el.style.display = 'none'; }
  show() { this.el.style.display = 'flex'; this.msg.textContent = ''; }
}

class Hud {
  constructor(uiRoot, { onLeave }) {
    this.el = document.createElement('div');
    this.el.style.cssText = 'position:fixed;left:calc(var(--sal) + 10px);top:calc(var(--sat) + 8px);display:none;gap:8px;align-items:center;pointer-events:auto;font-size:13px;';
    this.el.innerHTML = `<span id="hdDot" style="width:10px;height:10px;border-radius:50%;background:#9ca3af;display:inline-block"></span>
      <span id="hdTxt" style="background:rgba(0,0,0,.5);padding:6px 10px;border-radius:10px"></span>
      <button id="hdLeave" style="background:rgba(0,0,0,.5);color:#fff;border:1px solid #555;border-radius:10px;padding:6px 10px">Quitter</button>`;
    uiRoot.appendChild(this.el);
    this.dot = this.el.querySelector('#hdDot'); this.txt = this.el.querySelector('#hdTxt');
    this.el.querySelector('#hdLeave').onclick = onLeave;
  }
  show() { this.el.style.display = 'flex'; }
  hide() { this.el.style.display = 'none'; }
  set({ mode, code, peers, status }) {
    const colors = { online: '#22c55e', connecting: '#eab308', reconnecting: '#f97316', error: '#ef4444', off: '#9ca3af' };
    this.dot.style.background = mode === 'solo' ? '#60a5fa' : colors[status] || '#9ca3af';
    this.txt.textContent = mode === 'solo' ? 'Solo' : `Salon ${code} · ${peers + 1}/2 · ${status === 'online' ? 'connecté' : status === 'reconnecting' ? 'reconnexion…' : status}`;
  }
}

return { loadSettings, saveSettings, Menu, Hud };
})();

{
const { buildGarage, CAR_SPOTS, SPAWNS, HANGAR } = __workshop_garage;
const { createPeugeot205GT } = __vehicle_peugeot205;
const { Character } = __player_character;
const { CameraRig } = __camera_cameraRig;
const { TouchControls } = __controls_touchControls;
const { NetClient } = __multiplayer_client;
const { Menu, Hud } = __interface_menu;

const canvas = document.getElementById('game');
const ui = document.getElementById('ui');

// --- Rendu (réglages prudents pour iPhone) ---
const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.outputColorSpace = THREE.SRGBColorSpace;
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x20242b);
scene.fog = new THREE.Fog(0x20242b, 30, 70);
const camera = new THREE.PerspectiveCamera(65, 1, 0.05, 120);
const rig = new CameraRig(camera);

function resize() {
  const w = window.innerWidth, h = window.innerHeight;
  renderer.setSize(w, h, false); camera.aspect = w / h; camera.updateProjectionMatrix();
}
window.addEventListener('resize', resize); window.addEventListener('orientationchange', resize); resize();

// --- Monde ---
const garage = buildGarage();
scene.add(garage.group);
const cars = [];
const carColors = [{ paint: 0xb01020, rim: 0xd0d0d0 }, { paint: 0x1e4fa8, rim: 0xd0d0d0 }];
CAR_SPOTS.forEach((s, i) => {
  const car = createPeugeot205GT({ id: `car-${i + 1}`, ...carColors[i] });
  car.position.set(s.x, 0, s.z); car.rotation.y = s.rotY;
  scene.add(car); cars.push(car);
  const w = car.userData.size.w + 0.2, l = car.userData.size.l + 0.2;
  garage.colliders.push({ minX: s.x - w / 2, maxX: s.x + w / 2, minZ: s.z - l / 2, maxZ: s.z + l / 2 });
});

// --- État de jeu ---
const net = new NetClient();
let mode = null; // 'solo' | 'online'
let mySlot = 0;
let myName = 'Mécano';
const me = { pos: new THREE.Vector3(), yaw: 0, anim: 'idle', crouch: false, char: null };
const peers = new Map(); // id -> { char, target:{x,z,yaw,anim,crouch}, name }
let running = false;

const controls = new TouchControls(ui, {
  onLook: (dx, dy) => rig.rotate(dx, dy),
  onZoom: (d) => rig.zoom(d),
  onToggleCamera: () => rig.toggle(),
  onToggleCrouch: () => { me.crouch = !me.crouch; me.char?.setCrouch(me.crouch); return me.crouch; },
});

function clearPeers() { for (const p of peers.values()) scene.remove(p.char.root); peers.clear(); }

function startGame(slot, name) {
  mySlot = slot; myName = name;
  if (me.char) scene.remove(me.char.root);
  me.char = new Character({ name, suit: slot === 0 ? 0x1d4ed8 : 0xc2410c });
  scene.add(me.char.root);
  me.pos.set(SPAWNS[slot].x, 0, SPAWNS[slot].z); me.yaw = Math.PI; rig.yaw = 0; rig.pitch = 0.25;
  me.crouch = false; running = true;
  controls.setEnabled(true); menu.hide(); hud.show(); refreshHud();
}

function stopGame() {
  running = false; controls.setEnabled(false); hud.hide(); menu.show();
  if (me.char) { scene.remove(me.char.root); me.char = null; }
  clearPeers(); net.leave(); mode = null;
}

// --- Réseau ---
function upsertPeer(s) {
  let p = peers.get(s.id);
  if (!p) {
    p = { char: new Character({ name: s.name, suit: s.slot === 0 ? 0x1d4ed8 : 0xc2410c }), target: { x: s.x, z: s.z, yaw: s.yaw, anim: s.anim, crouch: s.crouch }, name: s.name };
    p.char.root.position.set(s.x, 0, s.z); scene.add(p.char.root); peers.set(s.id, p); refreshHud();
  }
  if (p.name !== s.name) { p.char.setName(s.name); p.name = s.name; }
  p.target = { x: s.x, z: s.z, yaw: s.yaw, anim: s.anim, crouch: s.crouch };
}
net.on('room', (r) => { for (const pl of r.players) if (pl.id !== net.socket.id) upsertPeer({ ...pl, x: pl.x ?? SPAWNS[pl.slot].x, z: pl.z ?? SPAWNS[pl.slot].z, yaw: pl.yaw ?? 0, anim: 'idle', crouch: false }); refreshHud(); });
net.on('peer-state', upsertPeer);
net.on('peer-left', ({ id }) => { const p = peers.get(id); if (p) { scene.remove(p.char.root); peers.delete(id); refreshHud(); } });
net.on('status', () => refreshHud());

function refreshHud() { hud.set({ mode, code: net.session?.code, peers: peers.size, status: net.status }); }

function needServer(cfg) { return cfg.server ? null : 'Indique l’adresse de ton serveur multijoueur.'; }

const menu = new Menu(ui, {
  onSolo: (cfg) => { mode = 'solo'; startGame(0, cfg.name); return null; },
  onCreate: async (cfg) => {
    const e = needServer(cfg); if (e) return e;
    try { await net.connect(cfg.server); } catch { return 'Serveur injuignable.'; }
    const res = await net.createRoom(cfg.name); if (!res.ok) { net.leave(); return res.error; }
    mode = 'online'; startGame(res.slot, cfg.name); return null;
  },
  onJoin: async (cfg, code) => {
    const e = needServer(cfg); if (e) return e;
    if (!code.trim()) return 'Saisis le code du salon.';
    try { await net.connect(cfg.server); } catch { return 'Serveur injuignable.'; }
    const res = await net.joinRoom(code, cfg.name); if (!res.ok) { net.leave(); return res.error; }
    mode = 'online'; startGame(res.slot, cfg.name); return null;
  },
});
const hud = new Hud(ui, { onLeave: stopGame });

// --- Boucle ---
const AABB_R = 0.3;
function collide(pos) {
  const lim = { x: HANGAR.halfW - 0.8, z: HANGAR.halfD - 0.8 };
  pos.x = THREE.MathUtils.clamp(pos.x, -lim.x, lim.x); pos.z = THREE.MathUtils.clamp(pos.z, -lim.z, lim.z);
  for (const c of garage.colliders) {
    if (pos.x > c.minX - AABB_R && pos.x < c.maxX + AABB_R && pos.z > c.minZ - AABB_R && pos.z < c.maxZ + AABB_R) {
      const dl = pos.x - (c.minX - AABB_R), dr = (c.maxX + AABB_R) - pos.x, dt = pos.z - (c.minZ - AABB_R), db = (c.maxZ + AABB_R) - pos.z;
      const m = Math.min(dl, dr, dt, db);
      if (m === dl) pos.x = c.minX - AABB_R; else if (m === dr) pos.x = c.maxX + AABB_R; else if (m === dt) pos.z = c.minZ - AABB_R; else pos.z = c.maxZ + AABB_R;
    }
  }
}

let last = performance.now(), netTimer = 0, fpsAcc = 0, fpsN = 0;
function frame(now) {
  requestAnimationFrame(frame);
  const dt = Math.min(0.05, (now - last) / 1000); last = now;

  // Adaptation dynamique de la résolution si la fluidité chute
  fpsAcc += dt; fpsN++;
  if (fpsAcc > 2) {
    const fps = fpsN / fpsAcc; fpsAcc = 0; fpsN = 0;
    const pr = renderer.getPixelRatio();
    if (fps < 30 && pr > 1) { renderer.setPixelRatio(Math.max(1, pr - 0.25)); resize(); }
  }

  if (running && me.char) {
    const inp = controls.read();
    const mag = Math.hypot(inp.x, inp.y);
    if (mag > 0.01) {
      const sy = Math.sin(rig.yaw), cy = Math.cos(rig.yaw);
      // avant caméra = (-sin, -cos) ; droite = (cos, -sin)
      const dx = -sy * inp.y + cy * inp.x, dz = -cy * inp.y - sy * inp.x;
      const speed = (me.crouch ? 1.2 : inp.run ? 4.6 : 2.4) * Math.min(1, mag);
      me.pos.x += dx / mag * speed * dt; me.pos.z += dz / mag * speed * dt;
      collide(me.pos);
      const target = Math.atan2(dx, dz);
      let d = target - me.yaw; d = Math.atan2(Math.sin(d), Math.cos(d));
      me.yaw += d * Math.min(1, dt * 12);
      me.anim = me.crouch ? 'walk' : inp.run ? 'run' : 'walk';
    } else me.anim = 'idle';

    me.char.root.position.copy(me.pos); me.char.root.rotation.y = me.yaw;
    me.char.update(dt, me.anim);
    rig.update(dt, me.pos, me.char.eyeHeight);
    me.char.root.visible = !rig.hideLocalBody;

    if (mode === 'online') {
      netTimer += dt;
      if (netTimer > 1 / 15) {
        netTimer = 0;
        net.sendState({ x: +me.pos.x.toFixed(3), z: +me.pos.z.toFixed(3), yaw: +me.yaw.toFixed(3), anim: me.anim, crouch: me.crouch, name: myName });
      }
    }
  } else {
    // Caméra d'ambiance derrière le menu
    const t = now / 8000;
    camera.position.set(Math.sin(t) * 16, 6, Math.cos(t) * 16); camera.lookAt(0, 1, -2);
  }

  for (const p of peers.values()) {
    const r = p.char.root, t = p.target, k = Math.min(1, dt * 10);
    const px = r.position.x, pz = r.position.z;
    r.position.x += (t.x - r.position.x) * k; r.position.z += (t.z - r.position.z) * k;
    let d = t.yaw - r.rotation.y; d = Math.atan2(Math.sin(d), Math.cos(d)); r.rotation.y += d * k;
    p.char.setCrouch(t.crouch);
    p.char.update(dt, t.anim);
  }
  renderer.render(scene, camera);
}
requestAnimationFrame(frame);

}

  </script>
</body>
</html>