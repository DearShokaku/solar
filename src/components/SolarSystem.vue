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
          v-model="rotationSpeed"
        >
        <span>{{ rotationSpeed.toFixed(1) }}x</span>
      </div>
      <div class="control-item">
        <label>公转速度：</label>
        <input 
          type="range" 
          min="0" 
          max="5" 
          step="0.1" 
          v-model="orbitSpeed"
        >
        <span>{{ orbitSpeed.toFixed(1) }}x</span>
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
const rotationSpeed = ref(1)
const orbitSpeed = ref(1)

let scene, camera, renderer, controls
let sun, planets = []
let orbitLines = []
let animationId
let raycaster, mouse

const cardStyle = computed(() => ({
  left: `${Math.min(mousePosition.value.x, window.innerWidth - 350)}px`,
  top: `${Math.min(mousePosition.value.y, window.innerHeight - 400)}px`
}))

const planetData = [
  {
    name: '水星',
    color: 0x8C7853,
    size: 0.4,
    distance: 12,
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
    color: 0xFFC649,
    size: 0.9,
    distance: 18,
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
    size: 1,
    distance: 25,
    orbitTime: 365,
    rotationTime: 1,
    info: {
      diameter: '12,742 km',
      orbitPeriod: '365 地球日',
      rotationPeriod: '24 小时',
      distanceFromSun: '1.5 亿 km',
      moons: '1',
      temperature: '-88°C ~ 58°C'
    }
  },
  {
    name: '火星',
    color: 0xCD5C5C,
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
    size: 2.5,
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
    }
  },
  {
    name: '土星',
    color: 0xF4A460,
    size: 2.2,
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
    size: 1.6,
    distance: 70,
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
    size: 1.5,
    distance: 82,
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
  
  for (let i = 0; i < starCount * 3; i += 3) {
    positions[i] = (Math.random() - 0.5) * 2000
    positions[i + 1] = (Math.random() - 0.5) * 2000
    positions[i + 2] = (Math.random() - 0.5) * 2000
    
    const brightness = 0.5 + Math.random() * 0.5
    colors[i] = brightness
    colors[i + 1] = brightness
    colors[i + 2] = brightness
  }
  
  starGeometry.setAttribute('position', new THREE.BufferAttribute(positions, 3))
  starGeometry.setAttribute('color', new THREE.BufferAttribute(colors, 3))
  
  const starMaterial = new THREE.PointsMaterial({
    size: 1.5,
    vertexColors: true,
    transparent: true,
    opacity: 0.8
  })
  
  const starfield = new THREE.Points(starGeometry, starMaterial)
  scene.add(starfield)
}

function createSun() {
  const sunGeometry = new THREE.SphereGeometry(5, 64, 64)
  const sunMaterial = new THREE.MeshBasicMaterial({
    color: 0xFFD700
  })
  
  sun = new THREE.Mesh(sunGeometry, sunMaterial)
  sun.userData = {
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
  scene.add(sun)
  
  const glowGeometry = new THREE.SphereGeometry(6, 64, 64)
  const glowMaterial = new THREE.MeshBasicMaterial({
    color: 0xFFA500,
    transparent: true,
    opacity: 0.3
  })
  const sunGlow = new THREE.Mesh(glowGeometry, glowMaterial)
  scene.add(sunGlow)
}

function createPlanets() {
  planetData.forEach((data) => {
    const planetGroup = new THREE.Group()
    
    const planetGeometry = new THREE.SphereGeometry(data.size, 32, 32)
    const planetMaterial = new THREE.MeshPhongMaterial({
      color: data.color,
      shininess: 30
    })
    
    const planet = new THREE.Mesh(planetGeometry, planetMaterial)
    planet.userData = {
      name: data.name,
      info: data.info
    }
    planet.position.x = data.distance
    
    planetGroup.add(planet)
    
    if (data.hasRing) {
      const ringGeometry = new THREE.RingGeometry(data.size * 1.4, data.size * 2.2, 64)
      const ringMaterial = new THREE.MeshPhongMaterial({
        color: 0xD2B48C,
        side: THREE.DoubleSide,
        transparent: true,
        opacity: 0.7
      })
      const ring = new THREE.Mesh(ringGeometry, ringMaterial)
      ring.rotation.x = Math.PI / 2.5
      planetGroup.add(ring)
    }
    
    planetGroup.userData = {
      orbitTime: data.orbitTime,
      rotationTime: data.rotationTime,
      planetMesh: planet,
      currentAngle: Math.random() * Math.PI * 2
    }
    
    planets.push(planetGroup)
    scene.add(planetGroup)
  })
}

function createOrbitLines() {
  planetData.forEach((data) => {
    const orbitGeometry = new THREE.RingGeometry(data.distance - 0.05, data.distance + 0.05, 128)
    const orbitMaterial = new THREE.MeshBasicMaterial({
      color: 0x444444,
      side: THREE.DoubleSide,
      transparent: true,
      opacity: 0.3
    })
    const orbitLine = new THREE.Mesh(orbitGeometry, orbitMaterial)
    orbitLine.rotation.x = Math.PI / 2
    orbitLines.push(orbitLine)
    scene.add(orbitLine)
  })
}

function createLighting() {
  const ambientLight = new THREE.AmbientLight(0x333333)
  scene.add(ambientLight)
  
  const pointLight = new THREE.PointLight(0xFFFFFF, 2, 500)
  pointLight.position.set(0, 0, 0)
  scene.add(pointLight)
}

function init() {
  scene = new THREE.Scene()
  
  camera = new THREE.PerspectiveCamera(
    60,
    window.innerWidth / window.innerHeight,
    0.1,
    2000
  )
  camera.position.set(0, 50, 150)
  camera.lookAt(0, 0, 0)
  
  renderer = new THREE.WebGLRenderer({
    canvas: canvasRef.value,
    antialias: true,
    alpha: true
  })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(window.devicePixelRatio)
  
  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.05
  controls.minDistance = 30
  controls.maxDistance = 300
  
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
  
  const allObjects = [sun]
  planets.forEach(planetGroup => {
    planetGroup.traverse(child => {
      if (child.isMesh) {
        allObjects.push(child)
      }
    })
  })
  
  const intersects = raycaster.intersectObjects(allObjects)
  
  if (intersects.length > 0) {
    const clickedObject = intersects[0].object
    if (clickedObject.userData.name) {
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
  
  const time = Date.now() * 0.001
  
  sun.rotation.y += 0.002 * rotationSpeed.value
  
  planets.forEach((planetGroup, index) => {
    const data = planetData[index]
    const { orbitTime, rotationTime, planetMesh, currentAngle } = planetGroup.userData
    
    const orbitSpeedFactor = orbitSpeed.value * 0.001
    const rotationSpeedFactor = rotationSpeed.value * 0.01
    
    planetGroup.userData.currentAngle += orbitSpeedFactor / (orbitTime / 365)
    const angle = planetGroup.userData.currentAngle
    
    planetGroup.position.x = Math.cos(angle) * data.distance
    planetGroup.position.z = Math.sin(angle) * data.distance
    
    if (planetMesh) {
      planetMesh.rotation.y += rotationSpeedFactor / rotationTime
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
}

.planet-info-card {
  position: fixed;
  background: rgba(20, 20, 40, 0.95);
  border: 1px solid rgba(100, 150, 255, 0.3);
  border-radius: 12px;
  padding: 20px;
  min-width: 300px;
  z-index: 1000;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(10px);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
  padding-bottom: 10px;
  border-bottom: 1px solid rgba(100, 150, 255, 0.2);
}

.card-header h3 {
  color: #88ccff;
  font-size: 1.5rem;
  margin: 0;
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
}

.label {
  color: #aaaaaa;
  font-size: 0.9rem;
}

.value {
  color: #ffffff;
  font-size: 0.95rem;
  font-weight: 500;
}

.controls {
  position: fixed;
  bottom: 20px;
  left: 20px;
  background: rgba(20, 20, 40, 0.9);
  border: 1px solid rgba(100, 150, 255, 0.3);
  border-radius: 12px;
  padding: 15px 20px;
  z-index: 100;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.control-item {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #aaaaaa;
  font-size: 0.9rem;
}

.control-item label {
  min-width: 80px;
}

.control-item input[type="range"] {
  width: 120px;
  height: 4px;
  -webkit-appearance: none;
  background: rgba(100, 150, 255, 0.3);
  border-radius: 2px;
  outline: none;
}

.control-item input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 16px;
  height: 16px;
  background: #88ccff;
  border-radius: 50%;
  cursor: pointer;
}

.control-item span {
  min-width: 50px;
  text-align: right;
  color: #88ccff;
  font-weight: 500;
}
</style>
