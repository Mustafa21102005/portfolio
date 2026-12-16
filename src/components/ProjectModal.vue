<script setup>
import { ref, watch } from 'vue'
import { useModalEscape } from '@/composables/useModalEscape'

const props = defineProps({
  project: Object,
  open: Boolean,
})

const emit = defineEmits(['close'])

useModalEscape(
  () => props.open,
  () => emit('close'),
)

const videoFailed = ref(false)
const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches

// Give every newly opened project a fresh try
watch(
  () => props.open,
  () => (videoFailed.value = false),
)
</script>

<template>
  <Transition name="modal">
    <div
      v-if="open"
      class="modal-overlay"
      role="dialog"
      aria-modal="true"
      :aria-labelledby="`modal-title-${project?.key}`"
      @click.self="emit('close')"
    >
      <button class="modal-close" @click="emit('close')" aria-label="Close modal">
        <img
          src="../assets/icons/icon-close.svg"
          :alt="$t('work.projects.close')"
          :title="$t('work.projects.close')"
        />
      </button>

      <div class="modal-popup">
        <div class="modal-popup__media">
          <video
            v-if="project.video && !videoFailed"
            :key="project.key"
            :src="project.video"
            :poster="project.image"
            :aria-label="$t(`work.projects.${project.key}.title`)"
            :autoplay="!reduceMotion"
            :muted="true"
            controls
            loop
            playsinline
            preload="metadata"
            @error="videoFailed = true"
          />
          <img v-else :src="project.image" :alt="$t(`work.projects.${project.key}.title`)" />
        </div>

        <div class="modal-popup__desc">
          <h5 :id="`modal-title-${project.key}`">
            {{ $t(`work.projects.${project.key}.title`) }}
          </h5>
          <p>{{ $t(`work.projects.${project.key}.description`) }}</p>

          <ul class="modal-popup__cat">
            <li v-for="tag in $tm(`work.projects.${project.key}.tags`)" :key="tag">{{ tag }}</li>
          </ul>
        </div>

        <div v-if="project.link || project.demo" class="modal-popup__actions">
          <a
            v-if="project.link"
            :href="project.link"
            class="modal-popup__details--link"
            target="_blank"
            rel="noopener noreferrer"
          >
            {{ $t('work.projects.link') }}
          </a>
          <a
            v-if="project.demo"
            :href="project.demo"
            class="modal-popup__details--demo"
            target="_blank"
            rel="noopener noreferrer"
          >
            {{ $t('work.projects.demo') }}
          </a>
        </div>
      </div>
    </div>
  </Transition>
</template>

<style scoped>
.modal-overlay {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100vh;
  height: 100dvh;
  background: rgba(0, 0, 0, 0.9);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-close {
  inset-block-start: 4rem;
  inset-inline-end: 5rem;
}

.modal-popup {
  width: min(92vw, 90rem);
  max-width: none;
  max-height: 85vh;
  overflow-y: auto;
}

.modal-popup__media {
  aspect-ratio: 16 / 9;
  width: 100%;
  background: #000;
  overflow: hidden;
  flex-shrink: 0;
  margin-block-end: 2.4rem;
}

.modal-popup__media video,
.modal-popup__media img {
  display: block;
  width: 100%;
  height: 100%;
  margin: 0;
  object-fit: contain;
}

.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.25s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-active .modal-popup,
.modal-leave-active .modal-popup {
  transition:
    transform 0.25s ease,
    opacity 0.25s ease;
}

.modal-enter-from .modal-popup,
.modal-leave-to .modal-popup {
  transform: scale(0.96);
  opacity: 0;
}

.modal-popup__actions {
  position: absolute;
  inset-block-start: var(--vspace-1);
  inset-inline-start: var(--vspace-1);
  display: flex;
  gap: 0.8rem;
  z-index: 1;
}

.modal-popup .modal-popup__actions a {
  position: static;
  font-size: var(--text-xs);
  line-height: var(--vspace-1_25);
  padding: 0 1.2rem;
  color: #fff;
  background-color: rgba(0, 0, 0, 0.75);
}
</style>
