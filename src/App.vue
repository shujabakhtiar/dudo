<script setup>
import { onMounted, ref, onUnmounted } from "vue";
import gsap from "gsap";

// --- Assets (Placeholders) ---
// User should replace these with their own URLs
const catImage =
  "https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExM3Q1OGw0eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eS9jYXQucG5n/giphy.gif"; // Placeholder Cat
const dogImage =
  "https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExM3Q1OGw0eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eS9kb2cucG5n/giphy.gif"; // Placeholder Dog
// Using a simple div for cursor, but could be an image
const cursorImage = "";

// --- Refs ---
const mainContainer = ref(null);
const customCursor = ref(null);
const catRef = ref(null);
const dogRef = ref(null);
const yesButton = ref(null);
const noButton = ref(null);
const mobileSpot = ref(null);
const isMobile = ref(false);

// State
let mouseX = 0;
let mouseY = 0;
let cursorX = 0;
let cursorY = 0;
let isGrabbed = false; // If true, animals control the cursor
let lastMouseMoveTime = Date.now();
const dogIdleTimeout = 1000; // 1 second
const catDelay = 2000; // 2 seconds
let dogChaseAnim = null;

onMounted(() => {
  // 1. Hide system cursor
  document.body.style.cursor = "none";

  // check mobile
  isMobile.value = window.matchMedia("(max-width: 768px)").matches;

  // 2. Mouse Movement Tracking
  window.addEventListener("mousemove", onMouseMove);
  window.addEventListener("touchstart", onTouchStart);
  window.addEventListener("touchmove", onTouchMove);

  // 3. Main Animation Loop for Smooth Cursor
  gsap.ticker.add(updateCursor);

  // 4. Start Cat Sequence
  setTimeout(startCatSequence, catDelay);

  // 5. Start Dog Watcher
  if (!isMobile.value) {
    gsap.ticker.add(checkDogLogic);
  }
});

onUnmounted(() => {
  document.body.style.cursor = "default";
  window.removeEventListener("mousemove", onMouseMove);
  window.removeEventListener("touchstart", onTouchStart);
  window.removeEventListener("touchmove", onTouchMove);
  gsap.ticker.remove(updateCursor);
  gsap.ticker.remove(checkDogLogic);
});

// --- Event Handlers ---
function onMouseMove(e) {
  if (isGrabbed) return;
  mouseX = e.clientX;
  mouseY = e.clientY;
  lastMouseMoveTime = Date.now();

  // Make "No" button jump away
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
  lastMouseMoveTime = Date.now();

  // Show red spot
  if (mobileSpot.value) {
    gsap.to(mobileSpot.value, {
      opacity: 1,
      x: mouseX,
      y: mouseY,
      duration: 0.2,
    });

    // Trigger Dog Logic for Mobile
    if (!isGrabbed) {
      dogGrabSequence(mouseX, mouseY);
    }
  }
}

// --- Core Logic ---
function updateCursor() {
  if (isGrabbed) return; // Animated by GSAP when grabbed

  // Smooth follow
  const dt = 1.0 - Math.pow(1.0 - 0.2, gsap.ticker.deltaRatio());
  cursorX += (mouseX - cursorX) * dt;
  cursorY += (mouseY - cursorY) * dt;

  if (customCursor.value) {
    gsap.set(customCursor.value, { x: cursorX, y: cursorY });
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
    // Detection radius
    // Move button to random spot
    const x = Math.random() * (window.innerWidth - rect.width);
    const y = Math.random() * (window.innerHeight - rect.height);
    gsap.to(noButton.value, {
      x: x - rect.left,
      y: y - rect.top,
      duration: 0.3,
    });
  }
}

// --- Anim Logic: Cat ---
function startCatSequence() {
  if (isGrabbed) return;

  isGrabbed = true;

  // 1. Move Cat to Cursor
  gsap.to(catRef.value, {
    x: cursorX,
    y: cursorY,
    duration: 1,
    ease: "power2.out",
    onComplete: () => {
      // 2. "Grab" cursor (parent visuals conceptually)
      // drag both to Yes button
      const yesRect = yesButton.value.getBoundingClientRect();
      const targetX = yesRect.left + yesRect.width / 2;
      const targetY = yesRect.top + yesRect.height / 2;

      gsap.to([catRef.value, customCursor.value], {
        x: targetX,
        y: targetY,
        duration: 1.5,
        ease: "power1.inOut",
        onComplete: () => {
          isGrabbed = false;
          // Reset cat or keeping him there? Let's move him back to corner
          gsap.to(catRef.value, { x: 0, y: 0, duration: 1, delay: 0.5 });
        },
      });
    },
  });
}

// --- Anim Logic: Dog ---
function checkDogLogic() {
  if (isGrabbed) return;

  // Dog Chase Effect (Always creeping towards cursor)
  // We'll map dog position slowly to cursor
  gsap.to(dogRef.value, {
    x: cursorX - 50, // offset slightly
    y: cursorY + 50,
    duration: 2, // slow follow
    ease: "linear",
  });

  // Check idle time
  if (Date.now() - lastMouseMoveTime > dogIdleTimeout) {
    dogGrabSequence(cursorX, cursorY);
  }
}

function dogGrabSequence(targetX, targetY) {
  if (isGrabbed) return;
  isGrabbed = true;

  // Dog pounces on cursor
  gsap.to(dogRef.value, {
    x: targetX,
    y: targetY,
    duration: 0.3,
    ease: "back.out(1.7)",
    onComplete: () => {
      // Drag to Yes
      const yesRect = yesButton.value.getBoundingClientRect();
      const yesX = yesRect.left + yesRect.width / 2;
      const yesY = yesRect.top + yesRect.height / 2;

      gsap.to([dogRef.value, customCursor.value], {
        x: yesX,
        y: yesY,
        duration: 1,
        ease: "power2.inOut",
        onComplete: () => {
          isGrabbed = false;
          // Reset Mouse vars so it doesn't snap back immediately
          mouseX = yesX;
          mouseY = yesY;
          cursorX = yesX;
          cursorY = yesY;
        },
      });
    },
  });
}
</script>

<template>
  <div class="valentine-container" ref="mainContainer">
    <!-- Center Content -->
    <div class="content">
      <h1 class="title">Sandy, will you be my valentine?</h1>
      <div class="buttons">
        <button class="btn yes-btn" ref="yesButton" @click="$emit('yes')">
          Yes
        </button>
        <button class="btn no-btn" ref="noButton">No</button>
      </div>
    </div>

    <!-- Characters -->
    <img
      ref="catRef"
      class="character cat"
      src="https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExM3Q1OGw0eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eS9jYXQucG5n/giphy.gif"
      alt="Cat"
    />
    <!-- Using a generic placeholder URL, user to replace -->
    <img
      ref="dogRef"
      class="character dog"
      src="https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExM3Q1OGw0eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eXQ4eS9kb2cucG5n/giphy.gif"
      alt="Dog"
    />
    <!-- Using a generic placeholder URL, user to replace -->

    <!-- Custom Pointer -->
    <div class="custom-cursor" ref="customCursor"></div>

    <!-- Mobile Touch Spot -->
    <div class="mobile-spot" ref="mobileSpot"></div>
  </div>
</template>

<style scoped>
/* Reset & Base */
.valentine-container {
  width: 100vw;
  height: 100vh;
  background-color: #ffd1dc; /* Soft Pink */
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  position: relative;
  /* Hide default cursor here too just in case */
  cursor: none;
}

.content {
  text-align: center;
  z-index: 10;
}

.title {
  font-family: "Comic Sans MS", "Chalkboard SE", sans-serif; /* Playful font */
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
  cursor: none; /* Hide default cursor on hover too */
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

/* Characters */
.character {
  position: absolute;
  width: 100px;
  height: 100px;
  pointer-events: none;
  z-index: 5;
  top: 0;
  left: 0;
}
.cat {
  /* Initial pos: Top Left Corner? or fixed somewhere */
  /* We actally let GSAP handle position mainly, but let's default it to top-left offscreen-ish or corner */
}
.dog {
  /* Dog starts somewhere else */
  top: auto;
  bottom: 0;
  right: 0;
}

/* Custom Cursor */
.custom-cursor {
  position: fixed;
  top: 0;
  left: 0;
  width: 20px;
  height: 20px;
  background-color: #333; /* Dark spot as pointer */
  border-radius: 50%;
  pointer-events: none;
  z-index: 9999;
  transform: translate(-50%, -50%); /* Center on coords */
  /* If using an image, set background-image here */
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
</style>
