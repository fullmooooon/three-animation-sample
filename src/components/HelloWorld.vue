<script setup lang="ts">
import { onMounted, onBeforeUnmount } from 'vue'
import * as THREE from 'three'
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'

// model path
const MODEL_URL = '/models/test.glb'
// const MODEL_URL = '/models/workaround.glb'

let renderer: THREE.WebGLRenderer
let scene: THREE.Scene
let camera: THREE.PerspectiveCamera
let mixer: THREE.AnimationMixer | null = null
let clock = new THREE.Clock()

let container: HTMLDivElement

onMounted(() => {
  // 1️⃣ Scene
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0x222222)

  // 2️⃣ Camera
  camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 1000)
  camera.position.set(10, 0, 0)
  camera.lookAt(0, 0, 0)

  // 3️⃣ Renderer
  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(window.innerWidth, window.innerHeight)
  container.appendChild(renderer.domElement)

  // 4️⃣ Lights
  const light = new THREE.DirectionalLight(0xffffff, 1)
  light.position.set(5, 5, 5)
  scene.add(light)

  const ambient = new THREE.AmbientLight(0xffffff, 0.5)
  scene.add(ambient)

  // 5️⃣ Load model
  const loader = new GLTFLoader()
  loader.load(MODEL_URL, (gltf) => {
    const model = gltf.scene
    scene.add(model)

    mixer = new THREE.AnimationMixer(model)

    // collect all actions
    const actions: THREE.AnimationAction[] = []

    gltf.animations.forEach((clip) => {
      const action = mixer!.clipAction(clip)
      actions.push(action)
    })

    // animation controller
    const playAnimation = (reverse = false) => {
      actions.forEach((action) => {
        const clip = action.getClip()
        const duration = clip.duration

        action.stop()
        action.reset()

        if (reverse) {
          // reverse playback
          action.time = 3 // start from 3 seconds for reverse playback
          action.timeScale = -1
        } else {
          // forward playback
          action.time = 0
          action.timeScale = 1
        }

        action.setLoop(THREE.LoopOnce, 1)
        action.clampWhenFinished = true

        action.play()
      })
    }

    // play forward first
    playAnimation(false)

    // reverse after 5 seconds
    setTimeout(() => {
      playAnimation(true)
    }, 5000)
  })

  // 6️⃣ Render loop
  const animate = () => {
    requestAnimationFrame(animate)

    const delta = clock.getDelta()
    mixer?.update(delta)

    renderer.render(scene, camera)
  }

  animate()
})

onBeforeUnmount(() => {
  renderer.dispose()
})
</script>

<template>
  <div ref="container" style="width: 100vw; height: 100vh"></div>
</template>
