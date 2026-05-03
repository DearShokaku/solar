<template>
  <div class="solar-system" ref="containerRef">
    <canvas ref="canvasRef"></canvas>
    <div 
      v-if="selectedPlanet" 
      class="planet-info-card"
      :style="cardStyle"
    >
      <div class="card-header">
        <h3>{{ selectedPlanet.name }}</h3>
        <button class="close-btn" @click="closeCard">×</button>
      </div>
      <div class="card-body">
        <div class="info-item">
          <span class="label">直径：</span>
          <span class="value">{{ selectedPlanet.info.diameter }}</span>
        </div>
        <div class="info-item">
          <span class="label">公转周期：</span>
          <span class="value">{{ selectedPlanet.info.orbitPeriod }}</span>
        </div>
        <div class="info-item">
          <span class="label">自转周期：</span>
          <span class="value">{{ selectedPlanet.info.rotationPeriod }}</span>
        </div>
        <div class="info-item">
          <span class="label">距离太阳：</span>
          <span class="value">{{ selectedPlanet.info.distanceFromSun }}</span>
        </div>
        <div class="info-item">
          <span class="label">卫星数量：</span>
          <span class="value">{{ selectedPlanet.info.moons }}</span>
        </div>
        <div class="info-item">
          <span class="label">表面温度：</span>
          <span class="value">{{ selectedPlanet.info.temperature }}</span>
        </div>
      </div>
    </div>
    <div class="controls">
      <div class="control-item">
        <label>自转速度：</label>
        <input 
          type="range" 
          min="0" 
          max="5" 
          step="0.1" 
          :value="rotationSpeed"
          @input="onRotationSpeedChange"
        >
        <span>{{ rotationSpeedDisplay }}x</span>
      </div>
      <div class="control-item">
        <label>公转速度：</label>
        <input 
          type="range" 
          min="0" 
          max="5" 
          step="0.1" 
          :value="orbitSpeed"
          @input="onOrbitSpeedChange"
        >
        <span>{{ orbitSpeedDisplay }}x</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'

const containerRef = ref(null)
const canvasRef = ref(null)
const selectedPlanet = ref(null)
const mousePosition = ref({ x: 0, y: 0 })
const rotationSpeed = ref(1.0)
const orbitSpeed = ref(1.0)

let scene, camera, renderer, controls
let sun, sunMesh, sunGlowMesh, planets = []
let orbitLines = []
let animationId
let raycaster, mouse
let clickableObjects = []

const rotationSpeedDisplay = computed(() => {
  return Number(rotationSpeed.value).toFixed(1)
})

const orbitSpeedDisplay = computed(() => {
  return Number(orbitSpeed.value).toFixed(1)
})

const cardStyle = computed(() => ({
  left: `${Math.min(mousePosition.value.x, window.innerWidth - 350)}px`,
  top: `${Math.min(mousePosition.value.y, window.innerHeight - 400)}px`
}))

function onRotationSpeedChange(event) {
  rotationSpeed.value = parseFloat(event.target.value)
}

function onOrbitSpeedChange(event) {
  orbitSpeed.value = parseFloat(event.target.value)
}

const planetData = [
  {
    name: '水星',
    color: 0x8C7853,
    emissive: 0x2C1C03,
    shininess: 10,
    size: 0.4,
    distance: 15,
    orbitTime: 88,
    rotationTime: 59,
    info: {
      diameter: '4,879 km',
      orbitPeriod: '88 地球日',
      rotationPeriod: '59 地球日',
      distanceFromSun: '5790 万 km',
      moons: '0',
      temperature: '-180°C ~ 430°C'
    }
  },
  {
    name: '金星',
    color: 0xFFD700,
    emissive: 0x4A3A00,
    shininess: 5,
    size: 0.6,
    distance: 20,
    orbitTime: 225,
    rotationTime: 243,
    info: {
      diameter: '12,104 km',
      orbitPeriod: '225 地球日',
      rotationPeriod: '243 地球日',
      distanceFromSun: '1.08 亿 km',
      moons: '0',
      temperature: '462°C'
    }
  },
  {
    name: '地球',
    color: 0x1E90FF,
    emissive: 0x0A1A2A,
    shininess: 80,
    specular: 0x333333,
    size: 0.65,
    distance: 26,
    orbitTime: 365,
    rotationTime: 1,
    info: {
      diameter: '12,742 km',
      orbitPeriod: '365 地球日',
      rotationPeriod: '24 小时',
      distanceFromSun: '1.5 亿 km',
      moons: '1',
      temperature: '-88°C ~ 58°C'
    },
    hasAtmosphere: true
  },
  {
    name: '火星',
    color: 0xCD5C5C,
    emissive: 0x3A1A1A,
    shininess: 20,
    size: 0.5,
    distance: 32,
    orbitTime: 687,
    rotationTime: 1.03,
    info: {
      diameter: '6,779 km',
      orbitPeriod: '687 地球日',
      rotationPeriod: '24.6 小时',
      distanceFromSun: '2.28 亿 km',
      moons: '2',
      temperature: '-140°C ~ 20°C'
    }
  },
  {
    name: '木星',
    color: 0xDAA520,
    emissive: 0x3A2A0A,
    shininess: 5,
    size: 1.8,
    distance: 45,
    orbitTime: 4333,
    rotationTime: 0.41,
    info: {
      diameter: '139,820 km',
      orbitPeriod: '11.86 地球年',
      rotationPeriod: '9.9 小时',
      distanceFromSun: '7.78 亿 km',
      moons: '95+',
      temperature: '-145°C'
    },
    hasBands: true
  },
  {
    name: '土星',
    color: 0xF4A460,
    emissive: 0x3A2A1A,
    shininess: 10,
    size: 1.5,
    distance: 58,
    orbitTime: 10759,
    rotationTime: 0.45,
    info: {
      diameter: '116,460 km',
      orbitPeriod: '29.46 地球年',
      rotationPeriod: '10.7 小时',
      distanceFromSun: '14.27 亿 km',
      moons: '146+',
      temperature: '-178°C'
    },
    hasRing: true
  },
  {
    name: '天王星',
    color: 0x40E0D0,
    emissive: 0x0A2A2A,
    shininess: 40,
    size: 1.1,
    distance: 72,
    orbitTime: 30687,
    rotationTime: 0.72,
    info: {
      diameter: '50,724 km',
      orbitPeriod: '84 地球年',
      rotationPeriod: '17.2 小时',
      distanceFromSun: '28.71 亿 km',
      moons: '27',
      temperature: '-224°C'
    }
  },
  {
    name: '海王星',
    color: 0x4169E1,
    emissive: 0x0A1A3A,
    shininess: 50,
    size: 1.05,
    distance: 85,
    orbitTime: 60190,
    rotationTime: 0.67,
    info: {
      diameter: '49,244 km',
      orbitPeriod: '164.8 地球年',
      rotationPeriod: '16.1 小时',
      distanceFromSun: '45 亿 km',
      moons: '14',
      temperature: '-218°C'
    }
  }
]

function createStarfield() {
  const starGeometry = new THREE.BufferGeometry()
  const starCount = 10000
  const positions = new Float32Array(starCount * 3)
  const colors = new Float32Array(starCount * 3)
  const sizes = new Float32Array(starCount)
  
  for (let i = 0; i < starCount; i++) {
    const i3 = i * 3
    positions[i3] = (Math.random() - 0.5) * 2000
    positions[i3 + 1] = (Math.random() - 0.5) * 2000
    positions[i3 + 2] = (Math.random() - 0.5) * 2000
    
    const brightness = 0.5 + Math.random() * 0.5
    colors[i3] = brightness
    colors[i3 + 1] = brightness
    colors[i3 + 2] = brightness
    
    sizes[i] = 0.5 + Math.random() * 2
  }
  
  starGeometry.setAttribute('position', new THREE.BufferAttribute(positions, 3))
  starGeometry.setAttribute('color', new THREE.BufferAttribute(colors, 3))
  starGeometry.setAttribute('size', new THREE.BufferAttribute(sizes, 1))
  
  const starMaterial = new THREE.PointsMaterial({
    size: 1.5,
    vertexColors: true,
    transparent: true,
    opacity: 0.9,
    sizeAttenuation: true
  })
  
  const starfield = new THREE.Points(starGeometry, starMaterial)
  scene.add(starfield)
}

function createSun() {
  const sunGroup = new THREE.Group()
  
  const sunCoreGeometry = new THREE.SphereGeometry(4, 64, 64)
  const sunCoreMaterial = new THREE.MeshBasicMaterial({
    color: 0xFFFF00
  })
  sunMesh = new THREE.Mesh(sunCoreGeometry, sunCoreMaterial)
  sunMesh.userData = {
    name: '太阳',
    info: {
      diameter: '139.2 万 km',
      orbitPeriod: 'N/A',
      rotationPeriod: '25-35 地球日',
      distanceFromSun: 'N/A',
      moons: 'N/A',
      temperature: '表面 5500°C, 核心 1500万°C'
    }
  }
  clickableObjects.push(sunMesh)
  sunGroup.add(sunMesh)
  
  const sunGlowGeometry = new THREE.SphereGeometry(5, 64, 64)
  const sunGlowMaterial = new THREE.MeshBasicMaterial({
    color: 0xFFA500,
    transparent: true,
    opacity: 0.4
  })
  sunGlowMesh = new THREE.Mesh(sunGlowGeometry, sunGlowMaterial)
  sunGroup.add(sunGlowMesh)
  
  const sunOuterGlowGeometry = new THREE.SphereGeometry(6, 64, 64)
  const sunOuterGlowMaterial = new THREE.MeshBasicMaterial({
    color: 0xFF8C00,
    transparent: true,
    opacity: 0.2
  })
  const sunOuterGlow = new THREE.Mesh(sunOuterGlowGeometry, sunOuterGlowMaterial)
  sunGroup.add(sunOuterGlow)
  
  sun = sunGroup
  scene.add(sunGroup)
}

function createJupiterBands(planetGroup, data) {
  const bandColors = [0x8B4513, 0xD2691E, 0xDAA520, 0xF4A460]
  
  for (let i = 0; i < 5; i++) {
    const bandHeight = 0.15
    const yPosition = (-0.5 + i * 0.25) * data.size * 2
    
    const bandGeometry = new THREE.CylinderGeometry(
      data.size * 0.999,
      data.size * 0.999,
      bandHeight,
      64
    )
    const bandMaterial = new THREE.MeshPhongMaterial({
      color: bandColors[i % bandColors.length],
      shininess: 5,
      emissive: 0x1A0A00,
      transparent: true,
      opacity: 0.8
    })
    const band = new THREE.Mesh(bandGeometry, bandMaterial)
    band.position.y = yPosition
    planetGroup.add(band)
  }
}

function createPlanets() {
  planetData.forEach((data) => {
    const planetGroup = new THREE.Group()
    
    const planetGeometry = new THREE.SphereGeometry(data.size, 32, 32)
    
    const materialOptions = {
      color: data.color,
      shininess: data.shininess || 30,
      emissive: data.emissive || 0x000000
    }
    
    if (data.specular) {
      materialOptions.specular = data.specular
    }
    
    const planetMaterial = new THREE.MeshPhongMaterial(materialOptions)
    
    const planet = new THREE.Mesh(planetGeometry, planetMaterial)
    planet.userData = {
      name: data.name,
      info: data.info
    }
    clickableObjects.push(planet)
    
    planetGroup.add(planet)
    
    if (data.hasAtmosphere) {
      const atmosphereGeometry = new THREE.SphereGeometry(data.size * 1.1, 32, 32)
      const atmosphereMaterial = new THREE.MeshPhongMaterial({
        color: 0x87CEEB,
        transparent: true,
        opacity: 0.15,
        side: THREE.BackSide
      })
      const atmosphere = new THREE.Mesh(atmosphereGeometry, atmosphereMaterial)
      planetGroup.add(atmosphere)
    }
    
    if (data.hasRing) {
      const innerRadius = data.size * 1.3
      const outerRadius = data.size * 2.5
      
      const ringGeometry = new THREE.RingGeometry(innerRadius, outerRadius, 128)
      const ringMaterial = new THREE.MeshPhongMaterial({
        color: 0xD2B48C,
        side: THREE.DoubleSide,
        transparent: true,
        opacity: 0.7
      })
      const ring = new THREE.Mesh(ringGeometry, ringMaterial)
      ring.rotation.x = Math.PI / 2.2
      planetGroup.add(ring)
      
      const innerRingGeometry = new THREE.RingGeometry(data.size * 1.15, data.size * 1.25, 128)
      const innerRingMaterial = new THREE.MeshPhongMaterial({
        color: 0xC4A35A,
        side: THREE.DoubleSide,
        transparent: true,
        opacity: 0.5
      })
      const innerRing = new THREE.Mesh(innerRingGeometry, innerRingMaterial)
      innerRing.rotation.x = Math.PI / 2.2
      planetGroup.add(innerRing)
    }
    
    if (data.hasBands) {
      createJupiterBands(planetGroup, data)
    }
    
    const initialAngle = Math.random() * Math.PI * 2
    planetGroup.position.x = Math.cos(initialAngle) * data.distance
    planetGroup.position.z = Math.sin(initialAngle) * data.distance
    
    planetGroup.userData = {
      orbitTime: data.orbitTime,
      rotationTime: data.rotationTime,
      planetMesh: planet,
      currentAngle: initialAngle,
      distance: data.distance
    }
    
    planets.push(planetGroup)
    scene.add(planetGroup)
  })
}

function createOrbitLines() {
  planetData.forEach((data) => {
    const orbitGeometry = new THREE.RingGeometry(
      data.distance - 0.08, 
      data.distance + 0.08, 
      128
    )
    const orbitMaterial = new THREE.MeshBasicMaterial({
      color: 0x555555,
      side: THREE.DoubleSide,
      transparent: true,
      opacity: 0.4
    })
    const orbitLine = new THREE.Mesh(orbitGeometry, orbitMaterial)
    orbitLine.rotation.x = Math.PI / 2
    orbitLines.push(orbitLine)
    scene.add(orbitLine)
  })
}

function createLighting() {
  const ambientLight = new THREE.AmbientLight(0x222222)
  scene.add(ambientLight)
  
  const pointLight = new THREE.PointLight(0xFFFFFF, 2.5, 300)
  pointLight.position.set(0, 0, 0)
  scene.add(pointLight)
  
  const pointLight2 = new THREE.PointLight(0xFFD700, 1.5, 200)
  pointLight2.position.set(0, 0, 0)
  scene.add(pointLight2)
}

function init() {
  clickableObjects = []
  planets = []
  orbitLines = []
  
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0x000005)
  
  camera = new THREE.PerspectiveCamera(
    60,
    window.innerWidth / window.innerHeight,
    0.1,
    2000
  )
  camera.position.set(0, 40, 120)
  camera.lookAt(0, 0, 0)
  
  renderer = new THREE.WebGLRenderer({
    canvas: canvasRef.value,
    antialias: true,
    alpha: true
  })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
  
  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.05
  controls.minDistance = 20
  controls.maxDistance = 250
  controls.target.set(0, 0, 0)
  
  raycaster = new THREE.Raycaster()
  mouse = new THREE.Vector2()
  
  createStarfield()
  createSun()
  createPlanets()
  createOrbitLines()
  createLighting()
  
  window.addEventListener('resize', onWindowResize)
  renderer.domElement.addEventListener('click', onMouseClick)
  renderer.domElement.addEventListener('mousemove', onMouseMove)
  
  animate()
}

function onWindowResize() {
  camera.aspect = window.innerWidth / window.innerHeight
  camera.updateProjectionMatrix()
  renderer.setSize(window.innerWidth, window.innerHeight)
}

function onMouseMove(event) {
  mousePosition.value = {
    x: event.clientX + 20,
    y: event.clientY + 20
  }
}

function onMouseClick(event) {
  mouse.x = (event.clientX / window.innerWidth) * 2 - 1
  mouse.y = -(event.clientY / window.innerHeight) * 2 + 1
  
  raycaster.setFromCamera(mouse, camera)
  
  const intersects = raycaster.intersectObjects(clickableObjects, false)
  
  if (intersects.length > 0) {
    const clickedObject = intersects[0].object
    if (clickedObject.userData && clickedObject.userData.name) {
      selectedPlanet.value = {
        name: clickedObject.userData.name,
        info: clickedObject.userData.info
      }
      mousePosition.value = {
        x: event.clientX + 20,
        y: event.clientY + 20
      }
    }
  } else {
    selectedPlanet.value = null
  }
}

function closeCard() {
  selectedPlanet.value = null
}

function animate() {
  animationId = requestAnimationFrame(animate)
  
  const currentRotationSpeed = Number(rotationSpeed.value) || 1
  const currentOrbitSpeed = Number(orbitSpeed.value) || 1
  
  if (sunMesh) {
    sunMesh.rotation.y += 0.0015 * currentRotationSpeed
  }
  if (sunGlowMesh) {
    sunGlowMesh.rotation.y += 0.001 * currentRotationSpeed
  }
  
  planets.forEach((planetGroup, index) => {
    const userData = planetGroup.userData
    const data = planetData[index]
    
    const orbitSpeedFactor = currentOrbitSpeed * 0.002
    const rotationSpeedFactor = currentRotationSpeed * 0.015
    
    userData.currentAngle += orbitSpeedFactor / (data.orbitTime / 365)
    const angle = userData.currentAngle
    
    planetGroup.position.x = Math.cos(angle) * data.distance
    planetGroup.position.z = Math.sin(angle) * data.distance
    
    if (userData.planetMesh) {
      userData.planetMesh.rotation.y += rotationSpeedFactor / data.rotationTime
    }
  })
  
  controls.update()
  renderer.render(scene, camera)
}

function dispose() {
  cancelAnimationFrame(animationId)
  
  window.removeEventListener('resize', onWindowResize)
  if (renderer && renderer.domElement) {
    renderer.domElement.removeEventListener('click', onMouseClick)
    renderer.domElement.removeEventListener('mousemove', onMouseMove)
  }
  
  if (renderer) {
    renderer.dispose()
  }
}

onMounted(() => {
  init()
})

onUnmounted(() => {
  dispose()
})
</script>

<style scoped>
.solar-system {
  width: 100%;
  height: 100vh;
  position: relative;
  overflow: hidden;
}

canvas {
  display: block;
  cursor: grab;
}

canvas:active {
  cursor: grabbing;
}

.planet-info-card {
  position: fixed;
  background: rgba(15, 15, 35, 0.98);
  border: 1px solid rgba(100, 150, 255, 0.4);
  border-radius: 12px;
  padding: 20px;
  min-width: 300px;
  max-width: 350px;
  z-index: 1000;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(12px);
  pointer-events: auto;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
  padding-bottom: 10px;
  border-bottom: 1px solid rgba(100, 150, 255, 0.25);
}

.card-header h3 {
  color: #88ccff;
  font-size: 1.5rem;
  margin: 0;
  text-shadow: 0 0 10px rgba(136, 204, 255, 0.5);
}

.close-btn {
  background: rgba(100, 150, 255, 0.2);
  border: none;
  color: #88ccff;
  font-size: 1.5rem;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
}

.close-btn:hover {
  background: rgba(100, 150, 255, 0.4);
  transform: scale(1.1);
}

.card-body {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.info-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 4px 0;
}

.label {
  color: #9999aa;
  font-size: 0.9rem;
}

.value {
  color: #e0e0ff;
  font-size: 0.95rem;
  font-weight: 500;
}

.controls {
  position: fixed;
  bottom: 20px;
  left: 20px;
  background: rgba(15, 15, 35, 0.92);
  border: 1px solid rgba(100, 150, 255, 0.35);
  border-radius: 12px;
  padding: 15px 20px;
  z-index: 100;
  display: flex;
  flex-direction: column;
  gap: 12px;
  backdrop-filter: blur(10px);
}

.control-item {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #9999aa;
  font-size: 0.9rem;
}

.control-item label {
  min-width: 80px;
}

.control-item input[type="range"] {
  width: 120px;
  height: 4px;
  -webkit-appearance: none;
  background: rgba(100, 150, 255, 0.25);
  border-radius: 2px;
  outline: none;
  cursor: pointer;
}

.control-item input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 16px;
  height: 16px;
  background: linear-gradient(135deg, #88ccff, #6699ff);
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0 0 10px rgba(102, 153, 255, 0.5);
}

.control-item input[type="range"]::-webkit-slider-thumb:hover {
  transform: scale(1.2);
}

.control-item span {
  min-width: 50px;
  text-align: right;
  color: #88ccff;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}
</style>
