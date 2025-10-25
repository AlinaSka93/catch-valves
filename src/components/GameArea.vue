<template>
  <div class="game-area-wrapper">
    <div class="game-area" tabindex="-1">
      <!-- Правая зеркальная картинка -->
  <div class="side-right"></div>
      <!-- Счётчик -->
      <div class="counters">
        <img src="/images/egg.png" alt="egg" style="width: 24px; height: auto;" /> Поймано: {{ caughtCount }} | 💥 Разбито: {{ brokenCount }}
      </div>

      <!-- Корзина -->
      <div class="basket" :style="basketStyle">
  <img
    class="basket-img"
    :src="basketImg"
    :style="{ transform: basketFlip ? 'scaleX(-1)' : 'scaleX(1)', width: '100%', height: '100%' }"
  />
</div>


      <!-- Яйца -->
      <div
  v-for="(egg, index) in eggs"
  :key="index"
  class="egg"
  :style="{
    opacity: egg.visible ? 1 : 0,
    left: egg.left !== undefined ? egg.left + 'px' : 'auto',
    right: egg.right !== undefined ? egg.right + 'px' : 'auto',
    top: egg.top + 'px',
    transform: `rotate(${egg.rotation}deg)`
  }"
>
  <img src="/images/egg.png" alt="egg" style="width: 30px; height: auto;" />
</div>


      <!-- Overlay при проигрыше -->
      <div v-if="gameOver" class="overlay">
        <div class="overlay-content">
          <h2>Вы проиграли!</h2>
          <button @click="restartGame">Сыграть ещё</button>
        </div>
      </div>
    </div>

    <!-- Мобильные кнопки -->
    <div class="mobile-controls">
      <button class="btn top-left" @click="moveToPosition(0)">↖</button>
      <button class="btn top-right" @click="moveToPosition(2)">↗</button>
      <button class="btn bottom-left" @click="moveToPosition(1)">↙</button>
      <button class="btn bottom-right" @click="moveToPosition(3)">↘</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { reactive, ref, onMounted, onBeforeUnmount } from 'vue'

function sleep(ms: number) {
  return new Promise(resolve => setTimeout(resolve, ms))
}

/* 🎵 Фоновая музыка */
let bgMusic: HTMLAudioElement | null = null
function playMusic() {
  if (!bgMusic) {
    bgMusic = new Audio('/sounds/bg-music.mp3') // добавь свой файл
    bgMusic.loop = true
    bgMusic.volume = 0.5
  }
  bgMusic.play().catch(() => {})
}

function stopMusic(){
  if (bgMusic) {
    bgMusic.pause()       // ставим на паузу
    bgMusic.currentTime = 0 // сбрасываем в начало
  }
}

// 🥚 яйца
const eggs = reactive([
  { num: 0, side: 'left', top: 40, left: 0, startTop: 40, startLeft: 0, state: 'rolling', step: 0, rotation: 0, visible: false },
  { num: 1, side: 'right', top: 40, right: 0, startTop: 40, startRight: 0, state: 'rolling', step: 0, rotation: 0, visible: false },
  { num: 2, side: 'left', top: 120, left: 0, startTop: 120, startLeft: 0, state: 'rolling', step: 0, rotation: 0, visible: false },
  { num: 3, side: 'right', top: 120, right: 0, startTop: 120, startRight: 0, state: 'rolling', step: 0, rotation: 0, visible: false }
])

const totalSteps = 5
let stepDuration = 500
let anticipationMs = stepDuration * (totalSteps - 1.5)

// Счётчики
const caughtCount = ref(0)
const brokenCount = ref(0)
const maxBroken = 3
const gameOver = ref(false)

// соответствие яйца -> позиции корзины
const eggBasketMap = [
  { left: true, top: true },
  { right: true, top: true },
  { left: true, bottom: true },
  { right: true, bottom: true }
]

// случайный порядок
function shuffleArray<T>(array: T[]): T[] {
  const copy = [...array]
  for (let i = copy.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[copy[i], copy[j]] = [copy[j], copy[i]]
  }
  return copy
}

// 🔹 Управление последовательностью
let gameRunning = true
let eggSequenceTimer: ReturnType<typeof setTimeout> | null = null
let lastEggNum: number | null = null

async function startRollingSequence(egg: any) {
  if (egg.state === 'falling' || !gameRunning) return

  egg.step = 0
  egg.rotation = 0
  egg.state = 'rolling'
  egg.visible = true

  for (let i = 1; i <= totalSteps; i++) {
    if (!gameRunning) return
    egg.step = i
    const deltaX = (150 - 80) / totalSteps
    const deltaY = (90 - 40) / totalSteps

    if (egg.side === 'left') {
      egg.left = egg.startLeft + deltaX * i
      egg.top = egg.startTop + deltaY * i
      egg.rotation += 60
    } else {
      egg.right = egg.startRight + deltaX * i
      egg.top = egg.startTop + deltaY * i
      egg.rotation -= 60
    }

    await sleep(stepDuration)
  }

  egg.state = 'falling'
  fallEgg(egg)
}

function fallEgg(egg: any) {
  if (!gameRunning) return

  const target = eggBasketMap[egg.num]
  const caught =
  (target.left ? basketStyle.left !== undefined : basketStyle.left === undefined) &&
  (target.right ? basketStyle.right !== undefined : basketStyle.right === undefined) &&
  (target.top ? basketStyle.top !== undefined : basketStyle.top === undefined) &&
  (target.bottom ? basketStyle.bottom !== undefined : basketStyle.bottom === undefined)

  if (caught) {
    caughtCount.value++
    resetEgg(egg)
  } else {
    brokenCount.value++
    egg.top = 380
    setTimeout(() => resetEgg(egg), stepDuration)
  }

  if (brokenCount.value >= maxBroken) {
    gameOver.value = true
    stopMusic()
    gameRunning = false
  }
}

function resetEgg(egg: any) {
  egg.visible = false
  egg.state = 'rolling'
  egg.step = 0
  egg.rotation = 0
  egg.top = egg.startTop
  if (egg.side === 'left') {
    egg.left = egg.startLeft
    egg.right = undefined
  } else {
    egg.right = egg.startRight
    egg.left = undefined
  }
}

async function startEggSequence() {
  if (!gameRunning) return

  let sequence = shuffleArray(eggs)
  if (lastEggNum !== null && sequence[0].num === lastEggNum && sequence.length > 1) {
    ;[sequence[0], sequence[1]] = [sequence[1], sequence[0]]
  }

  for (let i = 0; i < sequence.length; i++) {
    const egg = sequence[i]
    if (!gameRunning) return
    if (i > 0) await sleep(anticipationMs)
    lastEggNum = egg.num
    startRollingSequence(egg)
  }

  if (!gameRunning) return
  eggSequenceTimer = setTimeout(startEggSequence, anticipationMs)
}

// Перезапуск игры
function restartGame() {
  // 1️⃣ остановить старую последовательность
  gameRunning = false
  if (eggSequenceTimer) clearTimeout(eggSequenceTimer)

  // 2️⃣ сброс яиц
  eggs.forEach(resetEgg)

  // 3️⃣ сброс счётчиков и флагов
  caughtCount.value = 0
  brokenCount.value = 0
  gameOver.value = false
  anticipationMs = stepDuration * (totalSteps - 1.5)

  // 4️⃣ запуск новой игры
  gameRunning = true
  startEggSequence()

  // 5️⃣ музыка не останавливается и продолжает играть
  playMusic()
}

// 🎮 Корзина с картинками
// Позиции корзины
const positions = [
  { left: '10%', top: 360 },   // верхний левый (flip)
  { right: '10%', top: 360 },   // верхний правый
  { left: '10%', bottom: 20 },// нижний левый (flip)
  { right: '10%', bottom: 20 } // нижний правый
]



// Состояние корзины
const basketImg = ref('/images/up.png')
const basketFlip = ref(false)
//const basketStyle = reactive({ left: 0, top: 0, right: undefined, bottom: undefined })

// Текущая позиция корзины
// Текущая позиция корзины — правый верхний угол
const currentPositionIndex = ref(1) // index 1 = правый верхний (см. positions)

// Инициализация корзины
const basketStyle = reactive({ ...positions[currentPositionIndex.value] })
updateBasketFlip(currentPositionIndex.value)


// Обновление картинки и зеркалирования по позиции
function updateBasketFlip(index: number) {
  const pos = positions[index]
  basketFlip.value = pos.left !== undefined // зеркалим, если слева
  basketImg.value = pos.top !== undefined ? '/images/up.png' : '/images/down.png'
}

// Перемещение корзины
function moveToPosition(index: number) {
  currentPositionIndex.value = index
  const pos = positions[index]
  basketStyle.left = undefined
  basketStyle.right = undefined
  basketStyle.top = undefined
  basketStyle.bottom = undefined
  Object.assign(basketStyle, pos)

  updateBasketFlip(index)
}

// Стрелки и соответствие клавишам
function onArrow(key: string) {
  let newIndex = currentPositionIndex.value
  switch (key) {
    case 'ArrowUp': newIndex = newIndex < 2 ? newIndex : newIndex - 2; break
    case 'ArrowDown': newIndex = newIndex >= 2 ? newIndex : newIndex + 2; break
    case 'ArrowLeft': newIndex = newIndex % 2 === 0 ? newIndex : newIndex - 1; break
    case 'ArrowRight': newIndex = newIndex % 2 === 0 ? newIndex + 1 : newIndex; break
  }
  moveToPosition(newIndex)
}

// Клавиши q a e d
function onKey(e: KeyboardEvent) {
  switch (e.code) {
    case 'KeyQ': moveToPosition(0); break
    case 'KeyA': moveToPosition(2); break
    case 'KeyE': moveToPosition(1); break
    case 'KeyD': moveToPosition(3); break
    case 'ArrowUp':
    case 'ArrowDown':
    case 'ArrowLeft':
    case 'ArrowRight':
      onArrow(e.key); break
  }
}


onMounted(() => {
  window.addEventListener('keydown', onKey)
  playMusic()
  startEggSequence()
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', onKey)
})
</script>

<style scoped>
.game-area-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  min-height: 100vh;
}
.game-area {
  width: calc(572px * 1.25);
  height: calc(350px * 1.25);
  border: 2px solid #333;
  background-size: cover;
  position: relative;
  caret-color: transparent;
  outline: none;
  user-select: none;
  overflow: hidden;
}

/* Фоновая картинка с прозрачностью */
.game-area::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  background: url('/images/bg.png') no-repeat center center;
  background-size: cover; /* помещает картинку полностью */
  opacity: 0.5; /* прозрачность только картинки */
  z-index: 0; /* слой позади всех игровых элементов */
}

/* Все остальные элементы остаются над фоном */
.game-area > * {
  position: relative;
  z-index: 1;
}

/* Левая картинка поверх фона */
.game-area::after {
  content: '';
  position: absolute;
  top: -20px;
  left: -120px;
  width: 300px;   /* задаём размер картинки */
  height: 75%;
  background: url('/images/shelves.png') no-repeat center center;
  background-size: contain;
  z-index: 0; /* всё ещё позади игровых элементов */
}

/* Правая зеркальная картинка */
.game-area .side-right {
  position: absolute;
  top: -20px;
  right: -120px;
  width: 300px;
  height: 75%;
  background: url('/images/shelves.png') no-repeat center center;
  background-size: contain;
  transform: scaleX(-1); /* зеркально отразить */
  z-index: 0;
}

.counters {
  position: absolute;
  top: 10px;
  left: 10px;
  font-size: 18px;
  background: rgba(255,255,255,0.7);
  padding: 4px 8px;
  border-radius: 5px;
}
.basket {
  position: absolute;
  height: 300px;
  display: flex;
  align-items: center;
  justify-content: center;
  bottom: 20px;
}
.egg {
  position: absolute;
  /*font-size: 24px;*/
  width: 30px;
}
.mobile-controls { display: none; }
.overlay {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  background: rgba(0,0,0,0.6);
  display: flex; justify-content: center; align-items: center;
  z-index: 10;
}
.overlay-content {
  background: #fff;
  padding: 30px 50px;
  border-radius: 12px;
  text-align: center;
}
.overlay-content button {
  font-size: 20px;
  padding: 10px 20px;
  margin-top: 15px;
  cursor: pointer;
  border: none;
  border-radius: 8px;
  background-color: #EA383D;
  color: #fff;
}
@media (max-width: 768px) {
  .mobile-controls { display: block; position: absolute; width: 100%; height: 155px; bottom: 100px; }
  .mobile-controls .btn { position: absolute; width: 80px; height: 80px; border-radius: 50%; background-color: #EA383D; color: #fff; font-size: 28px; border: none; }
  .mobile-controls .top-left { top: 0; left: -34px; }
  .mobile-controls .top-right { top: 0; right: -34px; }
  .mobile-controls .bottom-left { bottom: 0; left: -34px; }
  .mobile-controls .bottom-right { bottom: 0; right: -34px; }
}
</style>
