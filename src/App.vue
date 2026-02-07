<script setup>
import { onMounted, ref, onUnmounted } from "vue";
import gsap from "gsap";

// --- Assets ---
// User should replace these with their own URLs
const dogImage = "https://media.giphy.com/media/26BRL7YrutHKsHtjk/giphy.gif"; // Placeholder Dog
const cursorImage = "";

// --- Refs ---
const mainContainer = ref(null);
const customCursor = ref(null);
const dogRef = ref(null);
const yesButton = ref(null);
const noButton = ref(null);
const mobileSpot = ref(null);
const pleaseTooltip = ref(null); // New tooltip ref
const isMobile = ref(false);

// State
let mouseX = 0;
let mouseY = 0;
let cursorX = 0;
let cursorY = 0;
// let isGrabbed = false; // logic removed
// let dogDraggedOnce = false; // logic removed

onMounted(() => {
  document.body.style.cursor = "none";
  isMobile.value = window.matchMedia("(max-width: 768px)").matches;

  window.addEventListener("mousemove", onMouseMove);
  window.addEventListener("touchstart", onTouchStart);
  window.addEventListener("touchmove", onTouchMove);

  gsap.ticker.add(updateLoop);
});

onUnmounted(() => {
  document.body.style.cursor = "default";
  window.removeEventListener("mousemove", onMouseMove);
  window.removeEventListener("touchstart", onTouchStart);
  window.removeEventListener("touchmove", onTouchMove);
  gsap.ticker.remove(updateLoop);
});

// --- Event Handlers ---
function onMouseMove(e) {
  mouseX = e.clientX;
  mouseY = e.clientY;
  avoidNoButton(e.clientX, e.clientY);
}

function onTouchStart(e) {
  handleTouch(e.touches[0]);
}
function onTouchMove(e) {
  handleTouch(e.touches[0]);
}

function handleTouch(touch) {
  mouseX = touch.clientX;
  mouseY = touch.clientY;

  // Show red spot
  if (mobileSpot.value) {
    gsap.to(mobileSpot.value, {
      opacity: 1,
      x: mouseX,
      y: mouseY,
      duration: 0.2,
    });
  }
}

// --- Core Loop ---
function updateLoop() {
  updateCursor();
  updateDog();
}

function updateCursor() {
  // Smooth follow
  const dt = 1.0 - Math.pow(1.0 - 0.2, gsap.ticker.deltaRatio());
  cursorX += (mouseX - cursorX) * dt;
  cursorY += (mouseY - cursorY) * dt;

  if (customCursor.value) {
    gsap.set(customCursor.value, { x: cursorX, y: cursorY });
  }
}

function updateDog() {
  if (!dogRef.value) return;

  // Dog Chase Logic: Always run towards cursor
  // We want it to be relatively fast but smooth
  // Using a simpler lerp-like follow via gsap.to might stack up too many tweens if called every tick
  // Better to resolve position in the loop directly or use set

  // Let's use GSAP quickSetter or just set for performance if we do math ourselves,
  // OR just use a laggy tween. The previous one was duration: 2 which is slow.
  // User wants it to "run towards". Let's make it faster.

  gsap.to(dogRef.value, {
    x: cursorX - 50, // offset checks
    y: cursorY + 50,
    duration: 1.0,
    ease: "power1.out",
    overwrite: "auto",
  });

  // Check proximity for Tooltip
  // Dog's "center" approx vs cursor
  // dog is translate-based from 0,0.
  // We assume dogRef is at 0,0 and transformed.
  // The 'gsap.to' updates the transform.

  // We can just calculate distance from cursor to dog's CURRENT transform target (which is cursorX/Y basically)
  // But strictly, we should check actual distance if we want to know if it "reached" it.
  // Since we are tweening TO cursorX/Y, "reaching" means close enough.

  // However, gsap.getProperty(dogRef.value, "x") would give current pos.
  const currentDogX = gsap.getProperty(dogRef.value, "x");
  const currentDogY = gsap.getProperty(dogRef.value, "y");

  // Distance from cursor
  // Note: we offset dog by -50, +50 in the tween
  const targetX = cursorX - 50;
  const targetY = cursorY + 50;

  const dist = Math.hypot(currentDogX - targetX, currentDogY - targetY);

  // If close, show tooltip
  if (dist < 30) {
    showTooltip(true);
  } else {
    showTooltip(false);
  }
}

function showTooltip(show) {
  if (!pleaseTooltip.value) return;

  if (show) {
    // Position tooltip near dog head? or cursor?
    // Let's create it near cursor
    gsap.to(pleaseTooltip.value, {
      x: cursorX,
      y: cursorY - 50, // above cursor
      opacity: 1,
      scale: 1,
      duration: 0.2,
    });
  } else {
    gsap.to(pleaseTooltip.value, {
      opacity: 0,
      scale: 0.8,
      duration: 0.2,
    });
  }
}

// --- No Button Avoidance ---
function avoidNoButton(mx, my) {
  if (!noButton.value) return;
  const rect = noButton.value.getBoundingClientRect();
  const centerX = rect.left + rect.width / 2;
  const centerY = rect.top + rect.height / 2;

  const dist = Math.hypot(mx - centerX, my - centerY);
  if (dist < 150) {
    const x = Math.random() * (window.innerWidth - rect.width);
    const y = Math.random() * (window.innerHeight - rect.height);
    // Use fixed position or transform.
    // Button is in flow, so better to use transform or set position absolute if not already.
    // The previous implementation used gsap.to taking x/y which implies transforms if using CSSPlugin
    // BUT the buttons are in a flex container.
    // Ideally we'd set position: fixed/absolute on the button once it starts jumping.
    // Let's just use transforms.
    gsap.to(noButton.value, {
      x: (Math.random() - 0.5) * 500, // Jump wildly
      y: (Math.random() - 0.5) * 500,
      duration: 0.3,
      overwrite: true,
    });
  }
}
</script>

<template>
  <div class="valentine-container" ref="mainContainer">
    <div class="content">
      <h1 class="title">Sandy, will you be my valentine?</h1>
      <div class="buttons">
        <button class="btn yes-btn" ref="yesButton" @click="$emit('yes')">
          Yes
        </button>
        <button class="btn no-btn" ref="noButton">No</button>
      </div>
    </div>

    <img ref="dogRef" class="character dog" :src="dogImage" alt="Dog" />

    <div class="custom-cursor" ref="customCursor"></div>
    <div class="mobile-spot" ref="mobileSpot"></div>

    <!-- Tooltip -->
    <div class="please-tooltip" ref="pleaseTooltip">Please?</div>
  </div>
</template>

<style scoped>
.valentine-container {
  width: 100vw;
  height: 100vh;
  background-color: #ffd1dc;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  position: relative;
  cursor: none;
}

.content {
  text-align: center;
  z-index: 10;
}

.title {
  font-family: "Comic Sans MS", "Chalkboard SE", sans-serif;
  font-size: 3rem;
  color: #d6336c;
  margin-bottom: 2rem;
}

.buttons {
  display: flex;
  gap: 2rem;
  justify-content: center;
}

.btn {
  padding: 1rem 3rem;
  font-size: 1.5rem;
  border: none;
  border-radius: 50px;
  cursor: none;
  transition: transform 0.2s;
  font-weight: bold;
}

.yes-btn {
  background-color: #ff6b6b;
  color: white;
  box-shadow: 0 4px 15px rgba(255, 107, 107, 0.4);
}

.yes-btn:hover {
  transform: scale(1.1);
}

.no-btn {
  background-color: #fff;
  color: #ff6b6b;
}

.character {
  position: absolute;
  width: 100px;
  height: 100px;
  pointer-events: none;
  z-index: 5;
  top: 0;
  left: 0;
}

.custom-cursor {
  position: fixed;
  top: 0;
  left: 0;
  width: 20px;
  height: 20px;
  background-color: #333;
  border-radius: 50%;
  pointer-events: none;
  z-index: 9999;
  transform: translate(-50%, -50%);
}

.mobile-spot {
  position: fixed;
  top: 0;
  left: 0;
  width: 30px;
  height: 30px;
  background-color: rgba(255, 0, 0, 0.5);
  border-radius: 50%;
  pointer-events: none;
  z-index: 9998;
  transform: translate(-50%, -50%);
  opacity: 0;
}

.please-tooltip {
  position: fixed;
  top: 0;
  left: 0;
  background: white;
  padding: 5px 10px;
  border-radius: 10px;
  font-family: "Comic Sans MS", sans-serif;
  font-weight: bold;
  color: #ff6b6b;
  pointer-events: none;
  z-index: 10000;
  opacity: 0;
  transform: translate(-50%, -50%) scale(0.8);
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}
</style>
