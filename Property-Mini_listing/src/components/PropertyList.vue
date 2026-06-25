<script setup>
import { ref, computed, onMounted } from 'vue'
import PropertyCard from './PropertyCard.vue'

const properties = ref([
  { id: 1, title: 'Sea View Loft', location: 'Sea Point, Cape Town', price: 3200, type: 'Loft', image: 'https://images.unsplash.com/photo-1507089947368-19c1da9775ae?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=2', available: false },
  { id: 2, title: 'City Centre Studio', location: 'Cape Town CBD', price: 2100, type: 'Studio', image: 'https://images.unsplash.com/photo-1493809842364-78817add7ffb?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=3', available: true },
  { id: 3, title: 'Garden Cottage', location: 'Constantia, Cape Town', price: 3800, type: 'House', image: 'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=4', available: true },
  { id: 4, title: 'Sunset Penthouse', location: 'Bantry Bay, Cape Town', price: 6200, type: 'Penthouse', image: 'https://images.unsplash.com/photo-1494526585095-c41746248156?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=6', available: true },
  { id: 5, title: 'Mountain View Villa', location: 'Camps Bay, Cape Town', price: 5400, type: 'Villa', image: 'https://images.unsplash.com/photo-1505693416388-ac5ce068fe85?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=7', available: true },
  { id: 6, title: 'Riverfront Loft', location: 'Observatory, Cape Town', price: 2700, type: 'Loft', image: 'https://images.unsplash.com/photo-1512917774080-9991f1c4c750?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=8', available: false },
  { id: 7, title: 'Garden Studio', location: 'Rondebosch, Cape Town', price: 2400, type: 'Studio', image: 'https://images.unsplash.com/photo-1494526585095-c41746248156?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=9', available: true }
])

const searchQuery = ref('')
const sortOrder = ref('asc')
const selectedType = ref('all')
const availability = ref('all')
const bookmarks = ref(new Set())

onMounted(() => {
  const saved = localStorage.getItem('bookmarks')
  if (saved) bookmarks.value = new Set(JSON.parse(saved))
})

function toggleBookmark(id){
  if (bookmarks.value.has(id)) bookmarks.value.delete(id)
  else bookmarks.value.add(id)
  localStorage.setItem('bookmarks', JSON.stringify(Array.from(bookmarks.value)))
}

const types = computed(() => {
  const unique = new Set(properties.value.map(p => p.type))
  return ['all', ...Array.from(unique).sort()]
})

const filteredAndSorted = computed(() => {
  const q = searchQuery.value.trim().toLowerCase()
  let list = properties.value.filter(p => {
    if (q && !p.title.toLowerCase().includes(q) && !p.location.toLowerCase().includes(q)) {
      return false
    }
    if (selectedType.value !== 'all' && p.type !== selectedType.value) {
      return false
    }
    if (availability.value === 'available' && !p.available) return false
    if (availability.value === 'unavailable' && p.available) return false
    return true
  })

  list = list.slice().sort((a,b) => sortOrder.value === 'asc' ? a.price - b.price : b.price - a.price)
  return list
})

const activeCount = computed(() => filteredAndSorted.value.length)

</script>

<template>
  <section class="listings">
    <header class="top">
      <div>
        <h1>ZAH's Decor</h1>
        <p class="subtitle">Curated interior listings with premium finishes and modern comfort.</p>
        <p class="count">{{ activeCount }} properties</p>
      </div>

      <div class="controls">
        <input v-model="searchQuery" placeholder="Search by title or location" />
        <select v-model="selectedType" aria-label="Filter by type">
          <option value="all">All types</option>
          <option v-for="type in types" :key="type" :value="type" v-if="type !== 'all'">{{ type }}</option>
        </select>
        <select v-model="availability" aria-label="Filter by availability">
          <option value="all">All availability</option>
          <option value="available">Available only</option>
          <option value="unavailable">Unavailable only</option>
        </select>
        <select v-model="sortOrder" aria-label="Sort by price">
          <option value="asc">Price: Low → High</option>
          <option value="desc">Price: High → Low</option>
        </select>
      </div>
    </header>

    <div class="grid">
      <PropertyCard
        v-for="p in filteredAndSorted"
        :key="p.id"
        :property="p"
        :bookmarked="bookmarks.has(p.id)"
        @toggle-bookmark="toggleBookmark"
      />
    </div>
  </section>
</template>

<style scoped>
.top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 2rem;
  flex-wrap: wrap;
  gap: 20px;
  text-align: center;
  justify-content: center;
}
.top h1 {
  margin: 0;
  font-size: 2.4rem;
  font-family: 'Cormorant Garamond','Playfair Display', serif;
  font-weight: 500;
  letter-spacing: -0.5px;
  color: #000000;
  border-block: 2px solid #8ecef1;
  border: 2px solid #feffff;
  padding-bottom: 6px;
  border-radius: 4px;
  box-shadow: 0 6px 0 #dcdada;
}
.subtitle {
  margin: 12px 0 0;
  color: #6e5c7e;
  max-width: 560px;
  line-height: 1.6;
  font-size: 1.25rem;
}
.count {
  color: #8f7d99;
  margin: 14px 0 0;
  font-size: 0.95rem;
}
.controls {
  display: flex;
  gap: 14px;
  align-items: center;
  flex-wrap: wrap;
}
.controls input,
.controls select {
  padding: 14px 18px;
  border-radius: 16px;
  border: 1px solid rgba(112, 88, 129, 0.14);
  background: #ffffff;
  color: #3f2e4d;
  box-shadow: 0 12px 30px rgba(98, 64, 124, 0.08);
  min-width: 220px;
}
.controls input {
  width: 300px;
}
.controls select {
  width: 240px;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 28px;
}
</style>
