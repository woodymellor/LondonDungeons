<template>
  <q-page padding>
    <div class="text-h5 q-mb-sm">Ability Cards</div>
    <div class="row q-col-gutter-sm q-mb-md">
      <q-input class="col-12" outlined dense v-model="search" label="Search abilities" clearable />
      <q-select class="col-6" outlined dense v-model="way" :options="ways" :option-label="wayLabel" :display-value="wayLabel(way)" label="Way" />
      <q-select class="col-6" outlined dense v-model="type" :options="types" label="Type" />
    </div>
    <div class="text-caption q-mb-sm">{{ filtered.length }} abilities · Original zone ranges</div>
    <div class="ability-grid">
      <q-card v-for="card in filtered" :key="card.id" bordered flat class="ability-card" :style="{ '--accent': palette[card.way] || '#b9a477' }">
        <q-card-section class="card-heading">
          <div v-if="card.aether !== null" class="aether-orb">{{ card.aether }}</div>
          <div class="way-symbol"><img v-if="!missingArt[card.way]" :src="artUrl(card.way)" :alt="wayLabel(card.way)" @error="missingArt[card.way] = true" /><svg v-else-if="customIcons[card.way]" viewBox="0 0 24 24" width="54" height="54" fill="currentColor" v-html="customIcons[card.way]" aria-hidden="true" /><q-icon v-else :name="symbols[card.way] || 'auto_awesome'" size="54px" /></div>
          <div class="text-caption">{{ wayLabel(card.way) }} · {{ card.type }}</div>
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
    const palette: Record<string, string> = { Arcane: '#a78bfa', Arrow: '#86b879', Bastion: '#a8b7c7', Blade: '#e0b47a', Death: '#a3b65d', Devastation: '#65c8dd', Elemental: '#e27965', Might: '#c99b64', Restoration: '#f0d98c', Ritual: '#ce94d6', Shadow: '#9b92b9', Time: '#73bfb5' };
    const symbols: Record<string, string> = { Arcane: 'auto_awesome', Arrow: 'gps_fixed', Bastion: 'shield', Blade: 'colorize', Death: 'dark_mode', Devastation: 'local_fire_department', Elemental: 'bolt', Might: 'fitness_center', Restoration: 'favorite', Ritual: 'flare', Shadow: 'visibility_off', Time: 'hourglass_top' };
    const customIcons: Record<string, string> = {"Death":"<path d=\"M12 2C6 2 3 6 3 11c0 4 2 6 5 7v4h8v-4c3-1 5-3 5-7 0-5-3-9-9-9Z\"/><circle cx=\"8\" cy=\"11\" r=\"2\" fill=\"#252a38\"/><circle cx=\"16\" cy=\"11\" r=\"2\" fill=\"#252a38\"/><path d=\"m12 13-1.5 3h3Z M10 19v3m4-3v3\" stroke=\"#252a38\" stroke-width=\"1.2\"/>","Arrow":"<path d=\"m3 21 15-15-5-1 10-4-4 10-1-4L4 22Z\"/><path d=\"m3 15 6-1-1 6-5 3 1-5Z\"/>","Blade":"<path d=\"m7 15 12-13 3 0 0 3L10 18Z\"/><path d=\"m4 13 7 7-2 2-7-7Z M5 18l-4 4 2 2 4-4Z\"/>","Devastation":"<path d=\"m12 1 2 7 6-5-2 7 6 2-7 3 4 7-8-4-3 6-2-7-7 3 4-7-5-4 8 1Z\"/>","Elemental":"<path d=\"M13 1c2 7-3 8 1 12 2-2 3-4 3-6 8 9 4 16-5 16C2 23 0 13 7 7c-1 5 1 6 2 7-1-6 4-8 4-13Z\"/><path d=\"M12 15c-5 5-2 7 0 7s5-2 0-7Z\" fill=\"#252a38\"/>","Might":"<path d=\"M5 11V6a2 2 0 0 1 4 0V4a2 2 0 0 1 4 0v1a2 2 0 0 1 4 0v2a2 2 0 0 1 4 0v7c0 4-3 5-4 8H8v-4L3 13a2 2 0 0 1 2-3l5 3\" stroke=\"currentColor\" stroke-width=\"1.6\" stroke-linejoin=\"round\"/><path d=\"M9 6v5m4-6v6m4-4v4\" stroke=\"#252a38\" stroke-width=\"1.2\"/>","Ritual":"<circle cx=\"12\" cy=\"12\" r=\"10.5\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"1.5\"/><path d=\"m12 2 6 18L2.5 9h19L6 20Z\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"1.4\" stroke-linejoin=\"round\"/>","Shadow":"<path d=\"M12 1C7 4 3 8 3 14l-2 7 11 2 11-2-2-7C21 8 17 4 12 1Z\"/><path d=\"M12 5 6 12l2 6 4 3 4-3 2-6Z\" fill=\"#252a38\"/><path d=\"m7 12 4 1-3 1m9-2-4 1 3 1\" stroke=\"currentColor\" stroke-width=\"1.2\" fill=\"none\"/>"};
    const wayLabel = (key: string) => key === 'All' ? 'All' : 'Way of ' + (key === 'Elemental' ? 'the Elements' : ['Arcane', 'Arrow', 'Bastion', 'Blade', 'Shadow'].includes(key) ? 'the ' + key : key);
    const missingArt = ref<Record<string, boolean>>({});
    const artUrl = (key: string) => '/LondonDungeons/' + key.toLowerCase() + '.webp';
    const cards: Ability[] = library.cards;
    const search = ref<string | null>('');
    const way = ref('All');
    const type = ref('All');
    const ways = ['All', ...Array.from(new Set(cards.map(card => card.way)))];
    const types = ['All', 'combat', 'prime', 'utility'];
    const filtered = computed(() => cards.filter(card =>
      (way.value === 'All' || card.way === way.value) &&
      (type.value === 'All' || card.type === type.value) &&
      [card.name, wayLabel(card.way), card.way, card.effect || ''].join(' ').toLowerCase().includes((search.value || '').toLowerCase())
    ));
    return { search, way, type, ways, types, filtered, palette, symbols, customIcons, wayLabel, missingArt, artUrl };
  },
});
</script>

<style scoped>
.ability-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,240px),1fr)); gap:18px; }
.ability-card { overflow:hidden; background:#171b24; color:#eee9df; border:1px solid var(--accent); border-radius:14px; box-shadow:0 5px 14px #0005, inset 0 0 0 4px #ffffff08; transition:transform .18s, box-shadow .18s; }
.ability-card:hover { transform:translateY(-3px); box-shadow:0 8px 22px #0008; }
.card-heading { position:relative; text-align:center; padding:16px 12px 12px; background:radial-gradient(ellipse at 50% 35%,var(--accent) -100%,#252a38 55%,#171b24 100%); border-bottom:1px solid var(--accent); }
.way-symbol { color:var(--accent); height:90px; display:flex; align-items:center; justify-content:center; text-shadow:0 0 20px var(--accent); }
.way-symbol:has(img) { height: 145px; margin: -16px -12px 10px; overflow: hidden; }
.way-symbol img { width:100%; height:100%; object-fit:cover; }
.aether-orb { z-index:1; position:absolute; top:12px; left:12px; width:39px; height:39px; border-radius:50%; display:grid; place-items:center; font-size:21px; font-weight:800; color:#171b24; background:var(--accent); border:2px solid #f5e9ce; box-shadow:0 0 12px #0008; }
.card-heading .text-caption { color:var(--accent); text-transform:uppercase; letter-spacing:1.3px; font-size:10px; }
.card-name { font-family:Georgia,serif; font-size:19px; font-weight:bold; line-height:1.2; margin-top:7px; }
.card-rules { font-size:13px; line-height:1.55; padding:15px 17px; }
.card-rules b { color:var(--accent); }
.card-rules .text-caption { color:#a6a9b3; font-size:10px; }
</style>
