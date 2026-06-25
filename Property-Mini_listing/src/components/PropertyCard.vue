<script setup>
import { defineEmits, defineProps } from 'vue'

const props = defineProps({
  property: Object,
  bookmarked: Boolean
})

const emit = defineEmits(['toggle-bookmark'])

const toggle = () => emit('toggle-bookmark', props.property.id)
</script>

<template>
  <article class="card">
    <div class="media">
      <img :src="property.image" :alt="property.title" />
      <div v-if="!property.available" class="badge">Not Available</div>
      <button class="bookmark" @click="toggle" :aria-pressed="bookmarked">
        <span v-if="bookmarked">★</span>
        <span v-else>☆</span>
      </button>
    </div>

    <div class="body">
      <h3 class="title">{{ property.title }}</h3>
      <p class="meta">{{ property.location }} • {{ property.type }}</p>
      <p class="price">R {{ property.price.toLocaleString() }}</p>
    </div>
  </article>
</template>

<style scoped>
.card {
  background: #ffffff;
  border: 1px solid rgba(112, 88, 129, 0.12);
  border-radius: 24px;
  box-shadow: 0 18px 40px rgba(99, 64, 124, 0.08);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  min-height: 450px;
}
.media {
  position: relative;
  overflow: hidden;
}
.media img {
  width: 100%;
  height: 260px;
  object-fit: cover;
  display: block;
  transition: transform 0.4s ease;
}
.media:hover img {
  transform: scale(1.03);
}
.badge {
  position: absolute;
  left: 16px;
  top: 16px;
  background: rgba(79, 43, 96, 0.95);
  color: #fff;
  padding: 9px 14px;
  font-weight: 700;
  border-radius: 999px;
  letter-spacing: 0.02em;
  font-size: 0.85rem;
}
.bookmark {
  position: absolute;
  right: 16px;
  top: 16px;
  width: 42px;
  height: 42px;
  display: grid;
  place-items: center;
  background: rgba(255, 255, 255, 0.96);
  border: 1px solid rgba(112, 88, 129, 0.16);
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0 14px 26px rgba(55, 30, 77, 0.12);
  transition: transform 0.2s ease, background 0.2s ease;
}
.bookmark:hover {
  transform: translateY(-1px);
  background: #ffffff;
}
.body {
  padding: 24px;
}
.title {
  margin: 0;
  font-size: 1.25rem;
  line-height: 1.35;
  color: #271a33;
}
.meta {
  color: #7f6a8c;
  font-size: 0.95rem;
  margin: 12px 0 18px;
  letter-spacing: 0.01em;
}
.price {
  font-weight: 700;
  margin: 0;
  font-size: 1.15rem;
  color: #512e75;
}
</style>
