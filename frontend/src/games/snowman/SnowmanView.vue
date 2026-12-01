<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import { useI18n } from 'vue-i18n'
import { apiGet, apiPost } from '../../api/client'
import { playSfx } from '../../audio/sound'
import { useAuthStore } from '../../stores/auth'
import { startPresencePing, stopPresencePing } from '../../telemetry/presence'

const WIDTH = 1000
const HEIGHT = 600
const PLAYER_W = 94
const PLAYER_H = 130
const ICICLE_W = 37
const ICICLE_H = 89
const BALL = 60
const COOKIE_W = 68
const COOKIE_H = 60
const STEP_MS = 1000 / 60
const SPEED_GAIN = 0.002
const COOKIE_SPEED = 3.2
const COOKIE_INTERVAL_MS = 10_000
const MAX_HEARTS = 5
const HIT_FX_MS = 320
const HEAL_FX_MS = 780
const BTN_PRESS_MS = 160
const ASSET = '/assets/games/snowman'
const GAME_KEY = 'snowman'
const MUSIC_COUNT = 8
const MUSIC_VOLUME = 0.1
const GAMEOVER_MUSIC_PAUSE_MS = 2800

type Mode = 'menu' | 'game' | 'gameover' | 'top'
type Rect = { x: number; y: number; w: number; h: number }
type Hazard = { x: number; y: number; w: number; h: number; speed: number; kind: 'icicle' | 'snowball' }
type BtnId = 'start' | 'exit' | 'top' | 'back' | 'mute'
type HealSpark = {
  x: number
  y: number
  vx: number
  vy: number
  size: number
  life: number
  maxLife: number
  hue: number
}

const START_BTN: Rect = { x: 280, y: 170, w: 440, h: 70 }
const EXIT_BTN: Rect = { x: 450, y: 325, w: 100, h: 50 }
/** Одна геометрия и стиль для TOP в меню и BACK в игре/топе/game over. */
const NAV_BTN: Rect = { x: 20, y: 536, w: 128, h: 40 }
const TOP_BTN = NAV_BTN
const BACK_BTN = NAV_BTN
const MUTE_BTN: Rect = { x: WIDTH - 68, y: 528, w: 48, h: 48 }
const MUSIC_MUTE_KEY = 'snowman_music_muted'

const auth = useAuthStore()
const router = useRouter()
const { t } = useI18n()

const canvasRef = ref<HTMLCanvasElement | null>(null)
const stageRef = ref<HTMLElement | null>(null)
const mode = ref<Mode>('menu')
const seconds = ref(0)
const survived = ref(0)
const diamondsAwarded = ref<number | null>(null)
const saveError = ref('')
const topUsers = ref<Array<{ username: string; other_data?: { games?: Record<string, { high_score_seconds?: number }> } }>>([])
const topLoading = ref(false)

const player = { x: 470, y: HEIGHT - PLAYER_H }
const hazards: Hazard[] = []
const cookie = { x: 0, y: -COOKIE_H * 2, active: false, speed: COOKIE_SPEED }
let hearts = MAX_HEARTS
let playerSpeed = 5
let simMs = 0
let cookieNextSpawnMs = COOKIE_INTERVAL_MS
let raf = 0
let acc = 0
let lastTs = 0
let finishedPosted = false
let starting = false
let runToken = 0
let startPromise: Promise<boolean> | null = null
let hitFxMs = 0
let healFxMs = 0
let uiRaf = 0
let pressedBtn: BtnId | null = null
let pressedUntil = 0
const healSparks: HealSpark[] = []
const keys = new Set<string>()

const images: Record<string, HTMLImageElement> = {}
let music: HTMLAudioElement | null = null
let musicIndex = 0
let musicSwitchTimer = 0
let musicPausedForGameover = false
let musicMuted = localStorage.getItem(MUSIC_MUTE_KEY) === '1'

function loadImage(name: string): Promise<void> {
  return new Promise((resolve) => {
    const img = new Image()
    img.onload = () => {
      images[name] = img
      resolve()
    }
    img.onerror = () => resolve()
    img.src = `${ASSET}/${name}.png`
  })
}

function hit(rect: Rect, x: number, y: number): boolean {
  return x >= rect.x && x <= rect.x + rect.w && y >= rect.y && y <= rect.y + rect.h
}

function randX(width: number): number {
  return Math.floor(Math.random() * (WIDTH - width))
}

function resetHazard(h: Hazard): void {
  h.x = randX(h.w)
  h.y = -h.h - Math.random() * 500
}

function hideCookie(): void {
  cookie.active = false
  cookie.x = 0
  cookie.y = -COOKIE_H * 2
  cookie.speed = COOKIE_SPEED
}

function spawnCookie(): void {
  cookie.active = true
  cookie.x = randX(COOKIE_W)
  cookie.y = -COOKIE_H - Math.random() * 80
  cookie.speed = COOKIE_SPEED
}

function armCookieSpawn(fromMs: number): void {
  // ±1.5 с, чтобы появление было «примерно раз в 10 секунд», а не по метроному
  const jitter = (Math.random() * 3 - 1.5) * 1000
  cookieNextSpawnMs = fromMs + COOKIE_INTERVAL_MS + jitter
}

function spawnHealBurst(): void {
  healSparks.length = 0
  const cx = player.x + PLAYER_W / 2
  const cy = player.y + PLAYER_H * 0.55
  for (let i = 0; i < 28; i += 1) {
    const angle = (Math.PI * 2 * i) / 28 + Math.random() * 0.35
    const speed = 1.6 + Math.random() * 3.4
    healSparks.push({
      x: cx + (Math.random() - 0.5) * 18,
      y: cy + (Math.random() - 0.5) * 22,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed * 0.55 - (2.2 + Math.random() * 2.8),
      size: 3 + Math.random() * 5,
      life: HEAL_FX_MS,
      maxLife: HEAL_FX_MS * (0.55 + Math.random() * 0.45),
      hue: 120 + Math.floor(Math.random() * 55),
    })
  }
  for (let i = 0; i < 12; i += 1) {
    healSparks.push({
      x: cx + (Math.random() - 0.5) * 40,
      y: player.y + PLAYER_H - 8,
      vx: (Math.random() - 0.5) * 1.2,
      vy: -(3.5 + Math.random() * 4.5),
      size: 2 + Math.random() * 3.5,
      life: HEAL_FX_MS,
      maxLife: HEAL_FX_MS * (0.7 + Math.random() * 0.3),
      hue: 95 + Math.floor(Math.random() * 40),
    })
  }
}

function resetRun(): void {
  runToken += 1
  startPromise = null
  player.x = 470
  player.y = HEIGHT - PLAYER_H
  playerSpeed = 5
  hearts = MAX_HEARTS
  simMs = 0
  hazards.splice(
    0,
    hazards.length,
    { x: randX(ICICLE_W), y: -ICICLE_H - Math.random() * 500, w: ICICLE_W, h: ICICLE_H, speed: 3, kind: 'icicle' },
    { x: randX(ICICLE_W), y: -ICICLE_H - Math.random() * 500, w: ICICLE_W, h: ICICLE_H, speed: 3, kind: 'icicle' },
    { x: randX(BALL), y: -BALL - Math.random() * 500, w: BALL, h: BALL, speed: 3, kind: 'snowball' },
    { x: randX(BALL), y: -BALL - Math.random() * 500, w: BALL, h: BALL, speed: 3, kind: 'snowball' },
  )
  hideCookie()
  armCookieSpawn(0)
  hitFxMs = 0
  healFxMs = 0
  healSparks.length = 0
  seconds.value = 0
  survived.value = 0
  diamondsAwarded.value = null
  saveError.value = ''
  finishedPosted = false
  acc = 0
}

function clampPlayer(): void {
  player.x = Math.max(0, Math.min(WIDTH - PLAYER_W, player.x))
  player.y = Math.max(0, Math.min(HEIGHT - PLAYER_H, player.y))
}

function step(): void {
  playerSpeed = keys.has('Space') ? 10 : 5
  if (keys.has('KeyD')) player.x += playerSpeed
  if (keys.has('KeyA')) player.x -= playerSpeed
  if (keys.has('KeyS')) player.y += playerSpeed
  if (keys.has('KeyW')) player.y -= playerSpeed
  clampPlayer()
  let lostHeart = false
  for (const h of hazards) {
    const prevY = h.y
    h.y += h.speed
    h.speed += SPEED_GAIN
    const crossed =
      h.x < player.x + PLAYER_W &&
      h.x + h.w > player.x &&
      prevY < player.y + PLAYER_H &&
      h.y + h.h > player.y
    if (crossed) {
      resetHazard(h)
      lostHeart = true
    } else if (h.y > HEIGHT) {
      resetHazard(h)
    }
  }
  if (lostHeart) {
    hearts -= 1
    hitFxMs = HIT_FX_MS
    healFxMs = 0
    healSparks.length = 0
    playSfx('damage')
  }

  if (!cookie.active && simMs >= cookieNextSpawnMs) {
    spawnCookie()
  } else if (cookie.active) {
    const prevY = cookie.y
    cookie.y += cookie.speed
    const caught =
      cookie.x < player.x + PLAYER_W &&
      cookie.x + COOKIE_W > player.x &&
      prevY < player.y + PLAYER_H &&
      cookie.y + COOKIE_H > player.y
    if (caught) {
      hearts = Math.min(MAX_HEARTS, hearts + 2)
      hideCookie()
      armCookieSpawn(simMs)
      healFxMs = HEAL_FX_MS
      hitFxMs = 0
      spawnHealBurst()
      playSfx('heal')
    } else if (cookie.y > HEIGHT) {
      hideCookie()
      armCookieSpawn(simMs)
    }
  }

  if (hitFxMs > 0) hitFxMs = Math.max(0, hitFxMs - STEP_MS)
  if (healFxMs > 0) healFxMs = Math.max(0, healFxMs - STEP_MS)
  for (let i = healSparks.length - 1; i >= 0; i -= 1) {
    const s = healSparks[i]
    s.x += s.vx
    s.y += s.vy
    s.vy -= 0.04
    s.vx *= 0.985
    s.life -= STEP_MS
    if (s.life <= 0) healSparks.splice(i, 1)
  }

  simMs += STEP_MS
  seconds.value = Math.floor(simMs / 1000)
  if (hearts <= 0) {
    hearts = 0
    void endRun()
  }
}

async function endRun(): Promise<void> {
  if (mode.value !== 'game') return
  const token = runToken
  survived.value = seconds.value
  mode.value = 'gameover'
  stopLoop()
  silenceThenNextTrack()
  draw()
  if (finishedPosted) return
  finishedPosted = true
  const pending = startPromise
  const started = pending ? await pending : false
  if (token !== runToken || mode.value !== 'gameover') return
  if (!started) {
    saveError.value = t('snowman.saveError')
    draw()
    return
  }
  try {
    const data = await apiPost<{ diamonds_awarded: number; diamonds: number }>(
      '/snowman/finish',
      { seconds: survived.value },
      auth.token,
    )
    try {
      await auth.refreshProfile()
    } catch {
      auth.mergeOtherData({ diamonds: data.diamonds })
    }
    if (token !== runToken || mode.value !== 'gameover') return
    diamondsAwarded.value = data.diamonds_awarded
  } catch {
    if (token !== runToken || mode.value !== 'gameover') return
    saveError.value = t('snowman.saveError')
  }
  draw()
}

function stopLoop(): void {
  if (raf) cancelAnimationFrame(raf)
  raf = 0
}

function stopUiRaf(): void {
  if (uiRaf) cancelAnimationFrame(uiRaf)
  uiRaf = 0
}

function kickUiRaf(): void {
  if (mode.value === 'game' || uiRaf) return
  if (!pressedBtn || performance.now() >= pressedUntil) return
  const tick = (): void => {
    uiRaf = 0
    draw()
    if (pressedBtn && performance.now() < pressedUntil && mode.value !== 'game') {
      uiRaf = requestAnimationFrame(tick)
    } else if (!(pressedBtn && performance.now() < pressedUntil)) {
      pressedBtn = null
    }
  }
  uiRaf = requestAnimationFrame(tick)
}

function pressBtn(id: BtnId): void {
  playSfx('button')
  pressedBtn = id
  pressedUntil = performance.now() + BTN_PRESS_MS
  if (mode.value !== 'game') kickUiRaf()
  else draw()
}

function loop(now: number): void {
  if (mode.value !== 'game') return
  const dt = Math.min(100, now - lastTs)
  lastTs = now
  acc += dt
  while (acc >= STEP_MS && mode.value === 'game') {
    step()
    acc -= STEP_MS
  }
  draw()
  if (mode.value === 'game') raf = requestAnimationFrame(loop)
}

async function startGame(): Promise<void> {
  if (starting || mode.value === 'game') return
  starting = true
  resetRun()
  mode.value = 'game'
  stopLoop()
  stopUiRaf()
  draw()
  if (!musicMuted) {
    if (musicPausedForGameover || !music) {
      playTrack(randomMusicIndex(musicIndex || undefined))
    } else {
      ensureMusic()
    }
  }
  try {
    startPromise = apiPost('/snowman/start', {}, auth.token).then(() => true).catch(() => false)
    lastTs = performance.now()
    raf = requestAnimationFrame(loop)
    await startPromise
  } finally {
    starting = false
  }
}

async function openTop(): Promise<void> {
  mode.value = 'top'
  stopLoop()
  topLoading.value = true
  draw()
  kickUiRaf()
  try {
    const data = await apiGet<{ users: typeof topUsers.value }>(
      `/leaderboard?limit=10&game=${GAME_KEY}`,
      auth.token,
    )
    topUsers.value = data.users
  } catch {
    topUsers.value = []
  } finally {
    topLoading.value = false
    draw()
    kickUiRaf()
  }
}

function goMenu(): void {
  mode.value = 'menu'
  stopLoop()
  draw()
  kickUiRaf()
}

function exitGame(): void {
  router.push('/games')
}

function ctx(): CanvasRenderingContext2D | null {
  const canvas = canvasRef.value
  if (!canvas) return null
  return canvas.getContext('2d')
}

function drawImage(context: CanvasRenderingContext2D, name: string, x: number, y: number, w: number, h: number): void {
  const img = images[name]
  if (img) context.drawImage(img, x, y, w, h)
}

function chipPressed(id: BtnId): boolean {
  return pressedBtn === id && performance.now() < pressedUntil
}

function drawMenuPressFlash(context: CanvasRenderingContext2D): void {
  if (!pressedBtn || performance.now() >= pressedUntil) return
  const rect = pressedBtn === 'start' ? START_BTN : pressedBtn === 'exit' ? EXIT_BTN : null
  if (!rect) return
  const t = (pressedUntil - performance.now()) / BTN_PRESS_MS
  context.save()
  context.fillStyle = `rgba(255, 255, 255, ${0.18 * t})`
  if (typeof context.roundRect === 'function') {
    context.beginPath()
    context.roundRect(rect.x, rect.y, rect.w, rect.h, 14)
    context.fill()
  } else {
    context.fillRect(rect.x, rect.y, rect.w, rect.h)
  }
  context.restore()
}

function drawChip(context: CanvasRenderingContext2D, rect: Rect, label: string, id?: BtnId): void {
  const radius = 12
  const pressed = id ? chipPressed(id) : false
  const scale = pressed ? 0.92 : 1
  const cx = rect.x + rect.w / 2
  const cy = rect.y + rect.h / 2
  context.save()
  context.translate(cx, cy)
  context.scale(scale, scale)
  context.translate(-cx, -cy)
  context.shadowColor = pressed ? 'rgba(8, 18, 36, 0.2)' : 'rgba(8, 18, 36, 0.35)'
  context.shadowBlur = pressed ? 6 : 12
  context.shadowOffsetY = pressed ? 2 : 4
  const fill = context.createLinearGradient(rect.x, rect.y, rect.x, rect.y + rect.h)
  if (pressed) {
    fill.addColorStop(0, 'rgba(180, 220, 255, 0.45)')
    fill.addColorStop(1, 'rgba(90, 150, 210, 0.38)')
  } else {
    fill.addColorStop(0, 'rgba(255, 255, 255, 0.28)')
    fill.addColorStop(1, 'rgba(120, 170, 220, 0.22)')
  }
  context.fillStyle = fill
  context.strokeStyle = pressed ? 'rgba(255, 255, 255, 0.85)' : 'rgba(255, 255, 255, 0.55)'
  context.lineWidth = 1.5
  if (typeof context.roundRect === 'function') {
    context.beginPath()
    context.roundRect(rect.x, rect.y, rect.w, rect.h, radius)
    context.fill()
    context.shadowColor = 'transparent'
    context.stroke()
  } else {
    context.fillRect(rect.x, rect.y, rect.w, rect.h)
    context.shadowColor = 'transparent'
    context.strokeRect(rect.x, rect.y, rect.w, rect.h)
  }
  context.shadowColor = 'transparent'
  context.fillStyle = '#f4f9ff'
  context.font = '600 15px "Segoe UI", system-ui, sans-serif'
  context.letterSpacing = '0.06em'
  context.textAlign = 'center'
  context.textBaseline = 'middle'
  context.fillText(label.toUpperCase(), rect.x + rect.w / 2, rect.y + rect.h / 2 + 1)
  context.restore()
}

function healProgress(): number {
  return healFxMs > 0 ? 1 - healFxMs / HEAL_FX_MS : 0
}

function drawHealBurst(context: CanvasRenderingContext2D): void {
  if (healFxMs <= 0 && healSparks.length === 0) return
  const p = healProgress()
  const remain = healFxMs / HEAL_FX_MS
  const cx = player.x + PLAYER_W / 2
  const cy = player.y + PLAYER_H * 0.55

  // Экранная вспышка целителя в первые ~180мс
  const flashPeak = Math.max(0, 1 - p / 0.22)
  if (flashPeak > 0) {
    context.save()
    const flash = context.createRadialGradient(cx, cy, 20, cx, cy, 520)
    flash.addColorStop(0, `rgba(180, 255, 210, ${0.55 * flashPeak})`)
    flash.addColorStop(0.35, `rgba(40, 255, 140, ${0.28 * flashPeak})`)
    flash.addColorStop(1, `rgba(0, 180, 80, 0)`)
    context.fillStyle = flash
    context.fillRect(0, 0, WIDTH, HEIGHT)
    context.fillStyle = `rgba(120, 255, 180, ${0.18 * flashPeak})`
    context.fillRect(0, 0, WIDTH, HEIGHT)
    context.restore()
  }

  // Столб света
  if (remain > 0) {
    const beamAlpha = Math.min(1, remain * 1.4) * (0.55 + 0.45 * Math.sin(p * Math.PI))
    context.save()
    const beam = context.createLinearGradient(cx, player.y - 90, cx, player.y + PLAYER_H + 30)
    beam.addColorStop(0, `rgba(220, 255, 235, 0)`)
    beam.addColorStop(0.2, `rgba(160, 255, 200, ${0.55 * beamAlpha})`)
    beam.addColorStop(0.55, `rgba(50, 255, 140, ${0.35 * beamAlpha})`)
    beam.addColorStop(1, `rgba(20, 200, 100, 0)`)
    context.fillStyle = beam
    context.beginPath()
    context.moveTo(cx - 18 - p * 10, player.y - 90)
    context.lineTo(cx + 18 + p * 10, player.y - 90)
    context.lineTo(cx + 42 + p * 28, player.y + PLAYER_H + 20)
    context.lineTo(cx - 42 - p * 28, player.y + PLAYER_H + 20)
    context.closePath()
    context.fill()
    context.restore()
  }

  // Расширяющиеся кольца
  for (let i = 0; i < 3; i += 1) {
    const local = Math.max(0, Math.min(1, (p - i * 0.12) / 0.55))
    if (local <= 0) continue
    const radius = 28 + local * (90 + i * 28)
    const alpha = (1 - local) * 0.75 * remain
    context.save()
    context.strokeStyle = `rgba(${60 - i * 10}, ${255 - i * 20}, ${140 + i * 20}, ${alpha})`
    context.lineWidth = 3.5 - i * 0.6
    context.shadowColor = `rgba(80, 255, 160, ${alpha})`
    context.shadowBlur = 18
    context.beginPath()
    context.ellipse(cx, cy + 18, radius * 1.15, radius * 0.42, 0, 0, Math.PI * 2)
    context.stroke()
    context.restore()
  }

  // Искры / орбы
  for (const s of healSparks) {
    const lifeRatio = Math.max(0, Math.min(1, s.life / s.maxLife))
    const alpha = lifeRatio * 0.95
    context.save()
    context.globalAlpha = alpha
    context.fillStyle = `hsl(${s.hue} 95% 62%)`
    context.shadowColor = `hsl(${s.hue} 100% 55%)`
    context.shadowBlur = 14
    context.beginPath()
    context.arc(s.x, s.y, s.size * (0.6 + 0.4 * lifeRatio), 0, Math.PI * 2)
    context.fill()
    context.fillStyle = 'rgba(255,255,255,0.85)'
    context.beginPath()
    context.arc(s.x - s.size * 0.15, s.y - s.size * 0.15, s.size * 0.35, 0, Math.PI * 2)
    context.fill()
    context.restore()
  }

  // Крупный крит-хил текст
  if (remain > 0) {
    const rise = p * 70
    const pop = Math.min(1, p / 0.15)
    const fade = Math.min(1, remain * 1.6)
    context.save()
    context.globalAlpha = fade
    context.textAlign = 'center'
    context.textBaseline = 'middle'
    context.font = `bold ${Math.round(34 + 18 * pop)}px "Segoe UI", system-ui, sans-serif`
    context.shadowColor = 'rgba(40, 255, 140, 0.95)'
    context.shadowBlur = 22
    context.fillStyle = '#e8ffe8'
    context.strokeStyle = 'rgba(10, 120, 60, 0.85)'
    context.lineWidth = 4
    const tx = cx
    const ty = player.y - 18 - rise
    context.strokeText('+2 HP', tx, ty)
    context.fillStyle = '#6CFFB0'
    context.fillText('+2 HP', tx, ty)
    context.restore()
  }
}

function drawPlayer(context: CanvasRenderingContext2D): void {
  let ox = 0
  let oy = 0
  let scale = 1
  if (hitFxMs > 0) {
    const t = hitFxMs / HIT_FX_MS
    ox = Math.sin(t * Math.PI * 10) * 10 * t
    oy = Math.cos(t * Math.PI * 7) * 4 * t
  } else if (healFxMs > 0) {
    const p = healProgress()
    scale = 1 + 0.18 * Math.sin(Math.min(1, p / 0.35) * Math.PI) * Math.min(1, healFxMs / HEAL_FX_MS * 1.4)
  }
  const w = PLAYER_W * scale
  const h = PLAYER_H * scale
  const x = player.x + ox + (PLAYER_W - w) / 2
  const y = player.y + oy + (PLAYER_H - h) / 2

  if (hitFxMs > 0) {
    context.save()
    context.globalAlpha = 0.35 * (hitFxMs / HIT_FX_MS)
    context.fillStyle = '#ff2a2a'
    context.beginPath()
    context.ellipse(x + w / 2, y + h * 0.55, w * 0.42, h * 0.46, 0, 0, Math.PI * 2)
    context.fill()
    context.restore()
  } else if (healFxMs > 0) {
    const remain = healFxMs / HEAL_FX_MS
    context.save()
    const aura = context.createRadialGradient(
      x + w / 2,
      y + h * 0.55,
      8,
      x + w / 2,
      y + h * 0.55,
      w * 0.95,
    )
    aura.addColorStop(0, `rgba(210, 255, 230, ${0.7 * remain})`)
    aura.addColorStop(0.45, `rgba(60, 255, 150, ${0.4 * remain})`)
    aura.addColorStop(1, 'rgba(20, 180, 90, 0)')
    context.fillStyle = aura
    context.beginPath()
    context.ellipse(x + w / 2, y + h * 0.55, w * 0.7, h * 0.62, 0, 0, Math.PI * 2)
    context.fill()
    context.restore()
  }

  context.save()
  if (hitFxMs > 0) {
    context.shadowColor = `rgba(255, 40, 40, ${0.55 * (hitFxMs / HIT_FX_MS)})`
    context.shadowBlur = 22
  } else if (healFxMs > 0) {
    const remain = healFxMs / HEAL_FX_MS
    context.shadowColor = `rgba(70, 255, 160, ${0.95 * remain})`
    context.shadowBlur = 36 + 20 * remain
  }
  drawImage(context, 'snowman', x, y, w, h)
  context.restore()

  if (hitFxMs > 0) {
    const fade = hitFxMs / HIT_FX_MS
    context.save()
    context.globalAlpha = fade
    context.fillStyle = '#ff3b3b'
    context.font = 'bold 28px "Segoe UI", system-ui, sans-serif'
    context.textAlign = 'center'
    context.fillText('-1', player.x + PLAYER_W / 2 + ox, player.y - 8 - (1 - fade) * 28)
    context.restore()
  }
}

function drawHearts(context: CanvasRenderingContext2D): void {
  for (let i = 0; i < hearts; i += 1) {
    const hx = 760 + i * 50
    const hy = 10
    let s = 1
    if (healFxMs > 0 && i >= hearts - 2) {
      const p = healProgress()
      s = 1 + 0.4 * Math.sin(Math.min(1, p / 0.4) * Math.PI) * (healFxMs / HEAL_FX_MS)
    } else if (hitFxMs > 0) {
      s = 1 - 0.08 * (hitFxMs / HIT_FX_MS)
    }
    const size = 40 * s
    if (healFxMs > 0 && i >= hearts - 2) {
      context.save()
      context.shadowColor = `rgba(80, 255, 150, ${0.8 * (healFxMs / HEAL_FX_MS)})`
      context.shadowBlur = 16
      drawImage(context, 'heart', hx + (40 - size) / 2, hy + (40 - size) / 2, size, size)
      context.restore()
    } else {
      drawImage(context, 'heart', hx + (40 - size) / 2, hy + (40 - size) / 2, size, size)
    }
  }
}

function draw(): void {
  const context = ctx()
  if (!context) return
  context.clearRect(0, 0, WIDTH, HEIGHT)
  if (mode.value === 'menu') {
    drawImage(context, 'menu_background', 0, 0, WIDTH, HEIGHT)
    drawMenuPressFlash(context)
    drawChip(context, TOP_BTN, t('snowman.topBtn'), 'top')
    drawMuteBtn(context)
    return
  }
  if (mode.value === 'top') {
    drawImage(context, 'game_background', 0, 0, WIDTH, HEIGHT)
    context.fillStyle = 'rgba(245, 250, 255, 0.82)'
    context.fillRect(160, 70, 680, 420)
    context.fillStyle = '#16324f'
    context.font = 'bold 36px sans-serif'
    context.textAlign = 'center'
    context.fillText(t('snowman.topTitle'), WIDTH / 2, 115)
    drawChip(context, BACK_BTN, t('common.back'), 'back')
    return
  }
  if (mode.value === 'game') {
    drawImage(context, 'game_background', 0, 0, WIDTH, HEIGHT)
    if (cookie.active) drawImage(context, 'cookie', cookie.x, cookie.y, COOKIE_W, COOKIE_H)
    for (const h of hazards) {
      drawImage(context, h.kind === 'icicle' ? 'icicle' : 'snow_ball', h.x, h.y, h.w, h.h)
    }
    drawPlayer(context)
    drawHealBurst(context)
    drawHearts(context)
    context.fillStyle = '#16324f'
    context.font = '28px sans-serif'
    context.textAlign = 'right'
    context.fillText(t('snowman.timer', { seconds: seconds.value }), WIDTH - 20, HEIGHT - 24)
    drawChip(context, BACK_BTN, t('common.back'), 'back')
    return
  }
  drawImage(context, 'gameover_background', 0, 0, WIDTH, HEIGHT)
  context.fillStyle = 'rgba(10, 20, 40, 0.45)'
  context.fillRect(180, 180, 640, 220)
  context.fillStyle = '#fff'
  context.font = '36px sans-serif'
  context.textAlign = 'center'
  context.fillText(t('snowman.survived', { seconds: survived.value }), WIDTH / 2, 250)
  if (diamondsAwarded.value !== null) {
    context.font = '28px sans-serif'
    context.fillText(t('snowman.reward', { count: diamondsAwarded.value }), WIDTH / 2, 310)
  }
  if (saveError.value) {
    context.font = '22px sans-serif'
    context.fillText(saveError.value, WIDTH / 2, 360)
  }
  drawChip(context, BACK_BTN, t('common.back'), 'back')
}

function logicalPoint(event: PointerEvent): { x: number; y: number } | null {
  const canvas = canvasRef.value
  if (!canvas) return null
  const box = canvas.getBoundingClientRect()
  if (!box.width || !box.height) return null
  return {
    x: ((event.clientX - box.left) / box.width) * WIDTH,
    y: ((event.clientY - box.top) / box.height) * HEIGHT,
  }
}

function onPointerDown(event: PointerEvent): void {
  const point = logicalPoint(event)
  if (!point) return
  if (mode.value === 'menu' && hit(MUTE_BTN, point.x, point.y)) {
    pressBtn('mute')
    toggleMusicMute()
    return
  }
  ensureMusic()
  if (mode.value === 'menu') {
    if (hit(START_BTN, point.x, point.y)) {
      pressBtn('start')
      void startGame()
    } else if (hit(TOP_BTN, point.x, point.y)) {
      pressBtn('top')
      void openTop()
    } else if (hit(EXIT_BTN, point.x, point.y)) {
      pressBtn('exit')
      exitGame()
    }
    return
  }
  if (hit(BACK_BTN, point.x, point.y)) {
    pressBtn('back')
    goMenu()
  }
}

function onKeyDown(event: KeyboardEvent): void {
  keys.add(event.code)
  if (event.code === 'Space') event.preventDefault()
}

function onKeyUp(event: KeyboardEvent): void {
  keys.delete(event.code)
}

function onBlur(): void {
  keys.clear()
}

function musicSrc(index: number): string {
  return `${ASSET}/music/main_theme${index}.mp3`
}

function randomMusicIndex(exclude?: number): number {
  if (MUSIC_COUNT <= 1) return 1
  let next = 1 + Math.floor(Math.random() * MUSIC_COUNT)
  if (exclude && exclude >= 1 && exclude <= MUSIC_COUNT) {
    while (next === exclude) {
      next = 1 + Math.floor(Math.random() * MUSIC_COUNT)
    }
  }
  return next
}

function clearMusicSwitchTimer(): void {
  if (musicSwitchTimer) {
    window.clearTimeout(musicSwitchTimer)
    musicSwitchTimer = 0
  }
}

function onMusicEnded(): void {
  if (musicPausedForGameover || musicMuted) return
  playTrack(randomMusicIndex(musicIndex))
}

function disposeMusic(): void {
  clearMusicSwitchTimer()
  musicPausedForGameover = false
  if (!music) return
  music.removeEventListener('ended', onMusicEnded)
  music.pause()
  music.src = ''
  music = null
}

function playTrack(index: number): void {
  clearMusicSwitchTimer()
  musicPausedForGameover = false
  if (music) {
    music.removeEventListener('ended', onMusicEnded)
    music.pause()
    music.src = ''
  }
  musicIndex = ((index - 1) % MUSIC_COUNT) + 1
  music = new Audio(musicSrc(musicIndex))
  music.loop = false
  music.volume = MUSIC_VOLUME
  music.addEventListener('ended', onMusicEnded)
  if (musicMuted) {
    music.pause()
    return
  }
  void music.play().catch(() => {})
}

function ensureMusic(): void {
  if (musicMuted || musicPausedForGameover) return
  if (!music) {
    playTrack(randomMusicIndex())
    return
  }
  if (music.paused) void music.play().catch(() => {})
}

function toggleMusicMute(): void {
  musicMuted = !musicMuted
  localStorage.setItem(MUSIC_MUTE_KEY, musicMuted ? '1' : '0')
  if (musicMuted) {
    clearMusicSwitchTimer()
    musicPausedForGameover = false
    music?.pause()
  } else {
    ensureMusic()
  }
  draw()
  kickUiRaf()
}

function drawMuteBtn(context: CanvasRenderingContext2D): void {
  const rect = MUTE_BTN
  const pressed = chipPressed('mute')
  const scale = pressed ? 0.9 : 1
  const cx = rect.x + rect.w / 2
  const cy = rect.y + rect.h / 2
  context.save()
  context.translate(cx, cy)
  context.scale(scale, scale)
  context.translate(-cx, -cy)
  context.shadowColor = 'rgba(8, 18, 36, 0.35)'
  context.shadowBlur = pressed ? 6 : 12
  context.shadowOffsetY = pressed ? 2 : 4
  const fill = context.createLinearGradient(rect.x, rect.y, rect.x, rect.y + rect.h)
  fill.addColorStop(0, musicMuted ? 'rgba(255, 180, 180, 0.35)' : 'rgba(255, 255, 255, 0.28)')
  fill.addColorStop(1, musicMuted ? 'rgba(200, 100, 100, 0.28)' : 'rgba(120, 170, 220, 0.22)')
  context.fillStyle = fill
  context.strokeStyle = 'rgba(255, 255, 255, 0.55)'
  context.lineWidth = 1.5
  if (typeof context.roundRect === 'function') {
    context.beginPath()
    context.roundRect(rect.x, rect.y, rect.w, rect.h, 12)
    context.fill()
    context.shadowColor = 'transparent'
    context.stroke()
  } else {
    context.fillRect(rect.x, rect.y, rect.w, rect.h)
    context.shadowColor = 'transparent'
    context.strokeRect(rect.x, rect.y, rect.w, rect.h)
  }

  // Иконка динамика
  const ix = cx
  const iy = cy
  context.fillStyle = '#f4f9ff'
  context.strokeStyle = '#f4f9ff'
  context.lineWidth = 2.2
  context.lineCap = 'round'
  context.lineJoin = 'round'
  context.beginPath()
  context.moveTo(ix - 10, iy - 5)
  context.lineTo(ix - 4, iy - 5)
  context.lineTo(ix + 3, iy - 11)
  context.lineTo(ix + 3, iy + 11)
  context.lineTo(ix - 4, iy + 5)
  context.lineTo(ix - 10, iy + 5)
  context.closePath()
  context.fill()
  if (!musicMuted) {
    context.beginPath()
    context.arc(ix + 5, iy, 5, -0.7, 0.7)
    context.stroke()
    context.beginPath()
    context.arc(ix + 5, iy, 9, -0.7, 0.7)
    context.stroke()
  } else {
    context.beginPath()
    context.moveTo(ix - 12, iy + 12)
    context.lineTo(ix + 12, iy - 12)
    context.stroke()
  }
  context.restore()
}

/** После поражения: тишина несколько секунд, затем другая песня для смены настроения. */
function silenceThenNextTrack(): void {
  if (musicMuted) return
  musicPausedForGameover = true
  clearMusicSwitchTimer()
  if (music) {
    music.pause()
  }
  const fromIndex = musicIndex || 0
  musicSwitchTimer = window.setTimeout(() => {
    musicSwitchTimer = 0
    if (musicMuted) return
    playTrack(randomMusicIndex(fromIndex || undefined))
  }, GAMEOVER_MUSIC_PAUSE_MS)
}

function rowScore(user: { other_data?: { games?: Record<string, { high_score_seconds?: number }> } }): number {
  return Number(user.other_data?.games?.[GAME_KEY]?.high_score_seconds ?? 0)
}

function medal(index: number): string {
  if (index === 0) return '🥇'
  if (index === 1) return '🥈'
  if (index === 2) return '🥉'
  return String(index + 1)
}

const showTopList = computed(() => mode.value === 'top')

function resizeCanvas(): void {
  const canvas = canvasRef.value
  const stage = stageRef.value
  if (!canvas || !stage) return
  const dpr = Math.min(window.devicePixelRatio || 1, 2)
  canvas.width = Math.floor(WIDTH * dpr)
  canvas.height = Math.floor(HEIGHT * dpr)
  const context = canvas.getContext('2d')
  context?.setTransform(dpr, 0, 0, dpr, 0, 0)
  draw()
}

onMounted(async () => {
  startPresencePing(auth.token, GAME_KEY)
  await Promise.all(
    ['menu_background', 'game_background', 'gameover_background', 'snowman', 'icicle', 'snow_ball', 'cookie', 'heart'].map(
      loadImage,
    ),
  )
  resizeCanvas()
  window.addEventListener('keydown', onKeyDown)
  window.addEventListener('keyup', onKeyUp)
  window.addEventListener('blur', onBlur)
  window.addEventListener('resize', resizeCanvas)
  ensureMusic()
})

onBeforeUnmount(() => {
  stopLoop()
  stopUiRaf()
  stopPresencePing()
  disposeMusic()
  window.removeEventListener('keydown', onKeyDown)
  window.removeEventListener('keyup', onKeyUp)
  window.removeEventListener('blur', onBlur)
  window.removeEventListener('resize', resizeCanvas)
})
</script>

<template>
  <main class="sm-page">
    <div ref="stageRef" class="sm-stage">
      <canvas ref="canvasRef" class="sm-canvas" @pointerdown="onPointerDown" />
      <div v-if="showTopList" class="sm-top">
        <p v-if="topLoading" class="sm-top-empty">{{ t('common.loading') }}</p>
        <p v-else-if="!topUsers.length" class="sm-top-empty">{{ t('snowman.empty') }}</p>
        <ol v-else class="sm-top-list">
          <li
            v-for="(user, index) in topUsers"
            :key="user.username"
            :class="{ 'sm-top-me': user.username === auth.username }"
          >
            <span>{{ medal(index) }}</span>
            <span class="sm-top-name">{{ user.username }}</span>
            <span class="sm-top-score">{{ rowScore(user) }}</span>
          </li>
        </ol>
      </div>
    </div>
    <p class="sm-help">{{ t('snowman.controls') }}</p>
  </main>
</template>

<style scoped>
.sm-page {
  min-height: 100vh;
  background: #0d1520;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 12px;
}
.sm-stage {
  position: relative;
  width: min(1000px, 100%);
  aspect-ratio: 1000 / 600;
}
.sm-canvas {
  width: 100%;
  height: 100%;
  display: block;
  touch-action: none;
  border-radius: 8px;
}
.sm-top {
  position: absolute;
  left: 20%;
  top: 24%;
  width: 60%;
  height: 48%;
  overflow: auto;
  color: #16324f;
  pointer-events: auto;
}
.sm-top-list {
  margin: 0;
  padding: 0;
  list-style: none;
  display: grid;
  gap: 4px;
}
.sm-top-list li {
  display: grid;
  grid-template-columns: 42px 1fr auto;
  gap: 8px;
  align-items: center;
  font-weight: 800;
  font-size: clamp(14px, 2vw, 22px);
}
.sm-top-me {
  background: rgba(120, 190, 255, 0.35);
  border-radius: 8px;
}
.sm-top-name {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.sm-top-score {
  font-variant-numeric: tabular-nums;
}
.sm-top-empty {
  margin: 0;
  text-align: center;
  font-weight: 800;
  font-size: 20px;
}
.sm-help {
  margin: 0;
  color: rgba(255, 255, 255, 0.78);
  font-size: 13px;
  text-align: center;
}
</style>
