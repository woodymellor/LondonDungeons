<template>
  <q-page padding>
    <div class="text-h5 q-mb-sm">Ability Cards</div>
    <div class="row q-col-gutter-sm q-mb-md">
      <q-input class="col-12" outlined dense v-model="search" label="Search abilities" clearable />
      <q-select class="col-6" outlined dense v-model="way" :options="ways" label="Way" />
      <q-select class="col-6" outlined dense v-model="type" :options="types" label="Type" />
    </div>
    <div class="text-caption q-mb-sm">{{ filtered.length }} abilities · Original zone ranges</div>
    <div class="ability-grid">
      <q-card v-for="card in filtered" :key="card.id" bordered flat class="ability-card">
        <q-card-section class="bg-secondary text-white">
          <div class="text-caption">Way of {{ card.way }} · {{ card.type }}</div>
          <div class="text-subtitle1 text-weight-bold">{{ card.name }}</div>
        </q-card-section>
        <q-card-section>
          <div v-if="card.aether !== null"><b>Aether:</b> {{ card.aether }}</div>
          <div v-if="card.otherCost"><b>Cost:</b> {{ card.otherCost }}</div>
          <div v-if="card.range"><b>Range:</b> {{ card.range }}</div>
          <div v-if="card.action"><b>Action:</b> {{ card.action }}</div>
          <div v-if="card.defense"><b>Defence:</b> {{ card.defense }}</div>
          <q-separator class="q-my-sm" />
          <div v-if="card.effect">{{ card.effect }}</div>
          <div v-else class="text-grey">Effect summary pending.</div>
          <div class="text-caption q-mt-sm">Riftbreakers 2e · p. {{ card.sourcePage }}</div>
        </q-card-section>
      </q-card>
    </div>
    <div v-if="!filtered.length">No matching abilities.</div>
  </q-page>
</template>

<script lang="ts">
import { defineComponent, computed, ref } from 'vue';
import library from '../data/ways-abilities.json';

interface Ability {
  id: string;
  way: string;
  name: string;
  type: string;
  aether: number | null;
  otherCost?: string;
  range: string | null;
  action: string | null;
  defense: string | null;
  effect?: string;
  sourcePage: number;
}

export default defineComponent({
  setup() {
    const cards: Ability[] = library.cards;
    const search = ref<string | null>('');
    const way = ref('All');
    const type = ref('All');
    const ways = ['All', ...Array.from(new Set(cards.map(card => card.way)))];
    const types = ['All', 'combat', 'prime', 'utility'];
    const filtered = computed(() => cards.filter(card =>
      (way.value === 'All' || card.way === way.value) &&
      (type.value === 'All' || card.type === type.value) &&
      [card.name, card.way, card.effect || ''].join(' ').toLowerCase().includes((search.value || '').toLowerCase())
    ));
    return { search, way, type, ways, types, filtered };
  },
});
</script>

<style scoped>
.ability-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 230px), 1fr)); gap: 12px; }
.ability-card { overflow: hidden; }
</style>
