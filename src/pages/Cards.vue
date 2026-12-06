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
      <q-card v-for="card in filtered" :key="card.id" bordered flat class="ability-card" :style="{ '--accent': palette[card.way] || '#b9a477' }">
        <q-card-section class="card-heading">
          <div v-if="card.aether !== null" class="aether-orb">{{ card.aether }}</div>
          <div class="way-symbol"><q-icon :name="symbols[card.way] || 'auto_awesome'" size="54px" /></div>
          <div class="text-caption">Way of {{ card.way }} · {{ card.type }}</div>
          <div class="card-name">{{ card.name }}</div>
        </q-card-section>
        <q-card-section class="card-rules">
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
    const palette: Record<string, string> = { Arcane: '#a78bfa', Arrow: '#86b879', Bastion: '#a8b7c7', Blade: '#e0b47a', Death: '#a3b65d', Devastation: '#e27965', Elemental: '#65c8dd', Might: '#c99b64', Restoration: '#f0d98c', Ritual: '#ce94d6', Shadow: '#9b92b9', Time: '#73bfb5' };
    const symbols: Record<string, string> = { Arcane: 'auto_awesome', Arrow: 'gps_fixed', Bastion: 'shield', Blade: 'colorize', Death: 'dark_mode', Devastation: 'local_fire_department', Elemental: 'bolt', Might: 'fitness_center', Restoration: 'favorite', Ritual: 'flare', Shadow: 'visibility_off', Time: 'hourglass_top' };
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
    return { search, way, type, ways, types, filtered, palette, symbols };
  },
});
</script>

<style scoped>
.ability-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,240px),1fr)); gap:18px; }
.ability-card { overflow:hidden; background:#171b24; color:#eee9df; border:1px solid var(--accent); border-radius:14px; box-shadow:0 5px 14px #0005, inset 0 0 0 4px #ffffff08; transition:transform .18s, box-shadow .18s; }
.ability-card:hover { transform:translateY(-3px); box-shadow:0 8px 22px #0008; }
.card-heading { position:relative; text-align:center; padding:16px 12px 12px; background:radial-gradient(ellipse at 50% 35%,var(--accent) -100%,#252a38 55%,#171b24 100%); border-bottom:1px solid var(--accent); }
.way-symbol { color:var(--accent); height:90px; display:flex; align-items:center; justify-content:center; text-shadow:0 0 20px var(--accent); }
.aether-orb { position:absolute; top:12px; left:12px; width:39px; height:39px; border-radius:50%; display:grid; place-items:center; font-size:21px; font-weight:800; color:#171b24; background:var(--accent); border:2px solid #f5e9ce; box-shadow:0 0 12px #0008; }
.card-heading .text-caption { color:var(--accent); text-transform:uppercase; letter-spacing:1.3px; font-size:10px; }
.card-name { font-family:Georgia,serif; font-size:19px; font-weight:bold; line-height:1.2; margin-top:7px; }
.card-rules { font-size:13px; line-height:1.55; padding:15px 17px; }
.card-rules b { color:var(--accent); }
.card-rules .text-caption { color:#a6a9b3; font-size:10px; }
</style>
