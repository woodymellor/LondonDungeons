<template>
<q-page padding>
 <div class="text-h5 q-mb-md">Loadout</div>
 <q-select outlined dense multiple emit-value map-options v-model="selected" :options="ways"  :max-values="2" label="Starting Ways (choose two)" @update:model-value="prune" />
 <div class="text-h6 q-mt-md">Loadout · {{ deck.length }}/12</div>
 <q-linear-progress :value="deck.length/12" color="positive" class="q-my-sm"/>
 <div class="slots">
 <div v-for="n in 12" :key="n" class="slot">
 <span class="text-caption">{{ n }}</span>
 <template v-if="deck[n-1]"><span>{{ lookup(deck[n-1]).name }}</span><q-btn flat dense round icon="close" size="sm" @click="deck.splice(n-1,1)" /></template>
 <span v-else class="text-grey">Empty</span>
 </div></div>
 <div class="row items-center q-my-md"><div class="text-caption col">{{ message }}</div><q-btn flat label="Clear loadout" @click="deck=[]" :disable="!deck.length"/></div>
 <div class="text-h6">Ability pool</div>
 <div class="text-caption q-mb-sm">Select known abilities before adding them to your loadout. {{ known.length }} known.</div>
 <q-input outlined dense clearable v-model="search" label="Search abilities" class="q-mb-md"/>
 <div v-if="!selected.length" class="q-pa-md">Choose your Ways to begin.</div>
 <div class="cards">
 <q-card v-for="card in available" :key="card.id" flat bordered class="ability">
 <img :src="art(card.way)" :alt="label(card.way)" />
 <q-card-section class="q-pa-sm">
 <div class="text-caption">{{ label(card.way) }} · {{ card.type }} <span v-if="card.aether!==null">· {{ card.aether }} Aether</span></div>
 <div class="name">{{ card.name }}</div>
 <div class="text-caption" v-if="card.range">Range: {{ card.range }}</div>
 <div class="q-mt-sm">{{ card.effect }}</div>
 </q-card-section>
 <q-card-actions class="justify-between">
 <q-checkbox dense :model-value="known.includes(card.id)" @update:model-value="toggleKnown(card.id)" label="Known"/>
 <template v-if="card.type!=='utility'"><q-btn flat dense round icon="remove" :disable="count(card.id)===0" @click="remove(card.id)"/><span>{{ count(card.id) }}/3</span><q-btn flat dense round icon="add" :disable="!known.includes(card.id)||count(card.id)>=3||deck.length>=12" @click="add(card.id)"/></template>
 <span v-else class="text-caption">Utility</span>
 </q-card-actions>
 </q-card>
 </div>
</q-page>
</template>
<script>
/* eslint-disable @typescript-eslint/no-unsafe-assignment, @typescript-eslint/no-unsafe-member-access, @typescript-eslint/no-unsafe-call, @typescript-eslint/no-unsafe-return, @typescript-eslint/no-unsafe-argument */
import { defineComponent, ref, computed, watch } from 'vue';
import library from '../data/ways-abilities.json';
import { useConfig } from 'src/store/config';
export default defineComponent({
 setup(){
 const config=useConfig();
 const cards=library.cards;
 const label=(w)=>{const name=String(w);return `Way of ${name==='Elemental'?'the Elements':['Arcane','Arrow','Bastion','Blade','Shadow'].includes(name)?`the ${name}`:name}`;};
 const ways=Array.from(new Set(cards.map(c=>c.way))).map(value=>({value,label:label(value)}));
 const selected=ref([]), known=ref([]), deck=ref([]);
 const search=ref('');
 const message=ref('Saved locally on this device.');
 const key=computed(()=> 'LondonDungeons.loadout.v1.'+String(config.data.current));
 const lookup=(id)=>cards.find(c=>c.id===id)||{name:'Unknown ability'};
 const eligible=(id)=>cards.some(c=>c.id===id&&selected.value.includes(c.way));
 const prune=()=>{selected.value=selected.value.slice(0,2);known.value=known.value.filter(eligible);deck.value=deck.value.filter(id=>known.value.includes(id));};
 const stringList=(value)=>Array.isArray(value)?value.filter(item=>typeof item==="string"):[];
 watch(key,()=>{try{const data=JSON.parse(localStorage.getItem(key.value)||'{}');selected.value=stringList(data.selected);known.value=stringList(data.known);deck.value=stringList(data.deck);prune();}catch{selected.value=[];known.value=[];deck.value=[];}},{immediate:true});
 watch([selected,known,deck],()=>{try{localStorage.setItem(key.value,JSON.stringify({selected:selected.value,known:known.value,deck:deck.value}));message.value='Saved locally on this device.';}catch{message.value='Unable to save locally.';}},{deep:true});
 const count=(id)=>deck.value.filter(x=>x===id).length;
 const add=(id)=>{if(known.value.includes(id)&&eligible(id)&&deck.value.length<12&&count(id)<3&&cards.some(c=>c.id===id&&c.type!=='utility'))deck.value.push(id);};
 const remove=(id)=>{const i=deck.value.lastIndexOf(id);if(i>=0)deck.value.splice(i,1);};
 const toggleKnown=(id)=>{if(known.value.includes(id)){known.value=known.value.filter(x=>x!==id);deck.value=deck.value.filter(x=>x!==id);}else if(eligible(id))known.value.push(id);};
 const disableWay=(opt)=>selected.value.length>=2&&!selected.value.includes(opt.value);
 const available=computed(()=>cards.filter(c=>selected.value.includes(c.way)&&[c.name,c.effect,label(c.way)].join(' ').toLowerCase().includes((search.value||'').toLowerCase())));
 const art=(w)=>`/LondonDungeons/${String(w).toLowerCase()}.webp`;
 return {selected,known,deck,search,message,ways,label,lookup,prune,count,add,remove,toggleKnown,disableWay,available,art};
 }
});
</script>
<style scoped>
.slots{display:grid;grid-template-columns:repeat(auto-fit,minmax(155px,1fr));gap:6px}.slot{display:flex;align-items:center;gap:8px;background:#252a38;color:#eee9df;padding:7px;border-radius:6px;min-height:48px}.slot span:nth-child(2){flex:1;font-size:12px}.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,230px),1fr));gap:12px}.ability{background:#171b24;color:#eee9df;border-color:#75664d;overflow:hidden;display:flex;flex-direction:column}.ability img{width:100%;height:120px;object-fit:cover}.ability .q-card__section{flex:1;font-size:13px}.name{font-family:Georgia,serif;font-weight:bold;font-size:17px;color:#e2cda4}
</style>