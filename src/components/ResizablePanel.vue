<template>
  <div
    class="flex min-w-32 relative"
    :style="panelStyle"
    ref="panel"
  >
    <div
      v-if="resizable"
      class="resize-handle"
      @mousedown="startResize"
    ></div>
    <div class="panel flex-grow">
      <slot></slot>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, nextTick } from 'vue';

const props = defineProps({
  resizable: { type: Boolean, default: false },
});

const panel = ref(null);
const isResizing = ref(false);
const currentWidth = ref(null);

const panelStyle = computed(() => ({
  width: currentWidth ? currentWidth.value : 'auto',
}));

onMounted(async () => {
  await nextTick();
  if (panel.value) {
    const style = window.getComputedStyle(panel.value);
    currentWidth.value = style.width;
  }
});

function getPanelMinMax() {
  if (!panel.value) return { min: 32, max: 800 };
  const style = window.getComputedStyle(panel.value);
  const min = parseFloat(style.minWidth) || 32;
  const max = parseFloat(style.maxWidth) || Infinity;
  return { min, max };
}

onMounted(async () => {
  await nextTick();
  if (currentWidth.value === 'auto' && panel.value) {
    currentWidth.value = `${panel.value.offsetWidth}px`;
  }
});

function startResize(e) {
  if (!props.resizable) return;
  isResizing.value = true;
  e.preventDefault();
  document.addEventListener('mousemove', onResize);
  document.addEventListener('mouseup', stopResize);
  document.body.style.userSelect = 'none';
}

function onResize(e) {
  if (!isResizing.value || !panel.value) return;
  const panelRightX = panel.value.getBoundingClientRect().right;
  let newWidth = panelRightX - e.clientX;
  const { min, max } = getPanelMinMax();
  newWidth = Math.max(min, newWidth);
  newWidth = Math.min(max, newWidth);
  currentWidth.value = `${newWidth}px`;
}

function stopResize() {
  isResizing.value = false;
  document.removeEventListener('mousemove', onResize);
  document.removeEventListener('mouseup', stopResize);
  document.body.style.userSelect = '';
}
</script>

<style scoped>

@import "tailwindcss";
@layer components {
  .panel {
    @apply bg-white p-4 rounded-lg shadow-md;
  }

  .resize-handle {
    @apply absolute left-0 top-0 h-full w-2 cursor-col-resize bg-black/10 z-10;
    opacity: 0;
    transform: translateX(-50%);
  }
  .resize-handle:hover {
    opacity: 1;
  }
}
</style>
