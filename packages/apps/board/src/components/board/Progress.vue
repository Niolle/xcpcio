<script setup lang="ts">
import { getTimeDiff } from "@xcpcio/core";
import { ContestState } from "@xcpcio/types";

const props = defineProps<{
  width: number;
  state: ContestState;
  duration?: number;
  seekLimit?: number;
  elapsedTime?: string;
}>();

const emit = defineEmits<{
  seekStart: [];
  seek: [width: number];
}>();

const barClass = computed(() => {
  switch (props.state) {
    case ContestState.PENDING:
      return "am-progress-bar-secondary";
    case ContestState.RUNNING:
      return "am-progress-bar-success";
    case ContestState.FROZEN:
      return "am-progress-bar-danger";
    case ContestState.FINISHED:
      return "am-progress-bar-primary";
    case ContestState.PAUSED:
      return "am-progress-bar-danger";
  }
  return "";
});

const scroll = ref<HTMLElement>();
const bar = ref<HTMLElement>();
const dragWidth = ref<number>();
const cursorWidth = computed(() => dragWidth.value ?? props.width);
const tooltipTime = computed(() => {
  if (dragWidth.value === undefined) {
    return props.elapsedTime;
  }
  return getTimeDiff(Math.floor((props.duration ?? 0) * dragWidth.value / 100));
});
const cursorLeft = computed(() => `calc(${cursorWidth.value}% - ${cursorWidth.value / 10}px)`);

let removeDragListeners: (() => void) | undefined;

function startDrag(event: MouseEvent) {
  const track = scroll.value;
  const handle = bar.value;
  if (event.button !== 0 || !track || !handle || props.seekLimit === undefined) {
    return;
  }

  event.preventDefault();
  removeDragListeners?.();
  emit("seekStart");
  const grabOffset = event.clientX - handle.getBoundingClientRect().left;

  const updateProgress = (event: MouseEvent) => {
    const bounds = track.getBoundingClientRect();
    const travelWidth = bounds.width - handle.offsetWidth;
    if (travelWidth <= 0 || props.seekLimit === undefined) {
      return;
    }

    const width = 100 * (event.clientX - bounds.left - grabOffset) / travelWidth;
    dragWidth.value = Math.max(0, Math.min(props.seekLimit, width));
  };

  function stopDrag() {
    removeDragListeners?.();
    const width = dragWidth.value;
    dragWidth.value = undefined;
    if (width !== undefined) {
      emit("seek", width);
    }
  }

  document.addEventListener("mousemove", updateProgress);
  document.addEventListener("mouseup", stopDrag);
  window.addEventListener("blur", stopDrag);
  removeDragListeners = () => {
    document.removeEventListener("mousemove", updateProgress);
    document.removeEventListener("mouseup", stopDrag);
    window.removeEventListener("blur", stopDrag);
    removeDragListeners = undefined;
  };
}

onUnmounted(() => removeDragListeners?.());
</script>

<template>
  <div
    ref="scroll"
    class="am-progress am-progress-striped am-active group relative"
    w-full
  >
    <div
      class="am-progress-bar"
      :class="[barClass]"
      :style="{
        width: `${cursorWidth}%`,
      }"
    >
      <template v-if="props.seekLimit !== undefined">
        <div
          class="tooltip tooltip-top pointer-events-none"
          :style="{
            marginLeft: '-32px',
            bottom: '22px',
            left: cursorLeft,
          }"
        >
          <div
            class="tooltip-inner"
          >
            {{ tooltipTime }}
          </div>
        </div>

        <div
          ref="bar"
          class="am-progress-bar am-progress-cursor am-progress-scroll-size z-99"
          :class="[barClass]"
          :style="{
            left: cursorLeft,
          }"
          @mousedown="startDrag"
        />
      </template>
    </div>
  </div>
</template>

<style scoped lang="less">
@import "./Progress.less";

.group:hover .tooltip {
  display: block;
  opacity: 1;
}

.am-progress-scroll-size {
  width: 10px;
  height: 25px;
}
</style>
