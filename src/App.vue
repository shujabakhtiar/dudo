<script setup>
import { onMounted, ref, onUnmounted, nextTick } from "vue";
import gsap from "gsap";
import confetti from "canvas-confetti";

// --- Assets ---
// User should replace these with their own URLs
const DOG_RUN = "/dogrun.png";
const DOG_STAND = "/dogstand.png";
const DOG_SIT = "/dogsit.png"; // Placeholder Dog
const cursorImage = "";

// --- Refs ---
const mainContainer = ref(null);
const customCursor = ref(null);
const dogRef = ref(null);
const yesButton = ref(null);
const noButton = ref(null);
const mobileSpot = ref(null);
const pleaseTooltip = ref(null); // New tooltip ref
const successOverlay = ref(null);
const isMobile = ref(false);
const showSuccess = ref(false);

const currentDogImage = ref(DOG_STAND);

// State
let mouseX = 0;
let mouseY = 0;
let cursorX = 0;
let cursorY = 0;
let lastMouseMoveTime = Date.now();
// let isGrabbed = false; // logic removed
// let dogDraggedOnce = false; // logic removed

let lastAnimationToggle = 0;
let isRunnerState = false;

onMounted(() => {
  document.body.style.cursor = "none";
  window.gsap = gsap; // Expose for debugging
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
  lastMouseMoveTime = Date.now();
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

  const idleTime = Date.now() - lastMouseMoveTime;
  const currentDogX = gsap.getProperty(dogRef.value, "x");
  const currentDogY = gsap.getProperty(dogRef.value, "y");
  
  const targetX = cursorX - 50;
  const targetY = cursorY + 50;
  
  const dist = Math.hypot(currentDogX - targetX, currentDogY - targetY);

  // Behavior Logic
  if (dist < 30) {
      // Close to cursor -> SIT
      currentDogImage.value = DOG_SIT;
      showTooltip(true);
      
      // Stop moving
      gsap.killTweensOf(dogRef.value);
      // Face the cursor while sitting (instant flip)
      gsap.set(dogRef.value, {
        scaleX: targetX > currentDogX ? -1 : 1
      });
  } else if (idleTime > 500) {
      // Chase mode -> RUN/STAND animation
      
      // Move towards cursor (no flipping during the run)
      gsap.to(dogRef.value, {
          x: targetX, 
          y: targetY,
          duration: 3.0, // Slower duration (3s)
          ease: "power1.out",
          overwrite: "auto"
      });

      // Show tooltip is hidden when chasing
      showTooltip(false);

      // Animate: Toggle between Run and Stand
      const now = Date.now();
      if (now - lastAnimationToggle > 200) { // Slower toggle
          isRunnerState = !isRunnerState;
          currentDogImage.value = isRunnerState ? DOG_RUN : DOG_STAND;
          lastAnimationToggle = now;
      }
  } else {
      // Idle/Stopped -> STAND
      currentDogImage.value = DOG_STAND;
      gsap.killTweensOf(dogRef.value);
      showTooltip(false);

      // Face the cursor while idle (instant flip)
      gsap.set(dogRef.value, {
        scaleX: cursorX > currentDogX ? -1 : 1
      });
  }
}

function showTooltip(show) {
  if (!pleaseTooltip.value) return;

  if (show) {
    // Position tooltip relative to the dog
    if (!dogRef.value) return;
    const dogX = gsap.getProperty(dogRef.value, "x");
    const dogY = gsap.getProperty(dogRef.value, "y");

    gsap.to(pleaseTooltip.value, {
      x: dogX + 50, // Center on dog (dog width is 100px)
      y: dogY - 30, // Above dog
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
// --- Success Action ---
async function onYes() {
  showSuccess.value = true;
  
  // Confetti burst
  confetti({
    particleCount: 150,
    spread: 70,
    origin: { y: 0.6 },
    colors: ["#ff6b6b", "#ff9ff3", "#feca57", "#ff9f43", "#ff6b6b"]
  });

  await nextTick();

  if (successOverlay.value) {
    gsap.fromTo(successOverlay.value, 
      { opacity: 0, scale: 0.5 },
      { opacity: 1, scale: 1, duration: 0.5, ease: "back.out(1.7)" }
    );
  }
}
</script>

<template>
  <div class="valentine-container" ref="mainContainer">
    <div class="content">
      <h1 class="title">Sandy, will you be my valentine?</h1>
      <div class="buttons" v-if="!showSuccess">
        <button class="btn yes-btn" ref="yesButton" @click="onYes">
          Yes
        </button>
        <button class="btn no-btn" ref="noButton">No</button>
      </div>
    </div>

    <img ref="dogRef" class="character dog" :src="currentDogImage" alt="Dog" />

    <div class="custom-cursor" ref="customCursor"></div>
    <div class="mobile-spot" ref="mobileSpot"></div>

    <!-- Tooltip -->
    <div class="please-tooltip" ref="pleaseTooltip">Please?</div>

    <!-- Success Overlay -->
    <div v-if="showSuccess" class="success-overlay" ref="successOverlay">
      <div class="success-content">
        <h2 class="success-title">Yay!!! ❤️</h2>
        <video 
          src="/celebration.mp4" 
          autoplay 
          loop 
          muted 
          playsinline
          class="celebration-video"
        ></video>
        <p class="success-text">I knew you'd say yes!</p>
      </div>
    </div>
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
  padding: 8px 15px;
  border-radius: 20px;
  border: 2px solid #ff6b6b;
  font-family: "Comic Sans MS", sans-serif;
  font-weight: bold;
  color: #ff6b6b;
  pointer-events: none;
  z-index: 10000;
  opacity: 0;
  transform: translate(-50%, -50%) scale(0.8);
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

.please-tooltip::after {
  content: "";
  position: absolute;
  bottom: -6px;
  left: 50%;
  transform: translateX(-50%);
  border-width: 6px 6px 0;
  border-style: solid;
  border-color: #ff6b6b transparent transparent transparent;
}

/* Success Overlay */
.success-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: rgba(255, 209, 220, 0.95);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 20000;
}

.success-content {
  text-align: center;
  padding: 1.5rem;
  background: white;
  border-radius: 30px;
  box-shadow: 0 10px 30px rgba(214, 51, 108, 0.2);
  border: 5px solid #ff6b6b;
  max-width: 90vw;
  max-height: 90vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.success-title {
  font-family: "Comic Sans MS", cursive;
  font-size: 2.5rem;
  color: #d6336c;
  margin-bottom: 0.5rem;
}

.celebration-video {
  width: 100%;
  max-width: 350px;
  max-height: 50vh;
  object-fit: cover;
  border-radius: 20px;
  margin: 0.5rem 0;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.success-text {
  font-family: "Comic Sans MS", cursive;
  font-size: 1.5rem;
  color: #ff6b6b;
}
</style>
