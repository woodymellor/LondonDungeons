<template>
<q-page padding>
 <div class="text-h5 q-mb-md">Loadout</div>
 <q-select outlined dense multiple emit-value map-options v-model="selected" :disable="active" :options="ways"  :max-values="2" label="Starting Ways (choose two)" @update:model-value="prune" />
 <div class="text-h6 q-mt-md">Loadout · {{ deck.length }}/12</div>
 <q-linear-progress :value="deck.length/12" color="positive" class="q-my-sm"/>
 <div class="slots">
 <div v-for="n in 12" :key="n" class="slot" :style="slotStyle(deck[n-1])">
 <span class="text-caption">{{ n }}</span>
 <template v-if="deck[n-1]"><span>{{ lookup(deck[n-1]).name }}</span><q-btn flat dense round icon="close" size="sm" :disable="active" @click="deck.splice(n-1,1)" /></template>
 <span v-else class="text-grey">Empty</span>
 </div></div>
 <div class="row items-center q-my-md"><div class="text-caption col">{{ message }}</div><q-btn flat icon="casino" label="Random loadout" :disable="active||selected.length!==2" @click="randomLoadout"/><q-btn flat label="Clear loadout" @click="deck=[]" :disable="active||!deck.length"/></div>
 <section class="combat-panel q-my-md q-pa-md">
 <div class="row items-center justify-between"><div class="text-h6">Combat hand <span v-if="active">· Round {{ round }}</span></div><q-btn v-if="!active" color="primary" label="Start combat" :disable="deck.length!==12" @click="startCombat"/><q-btn v-else flat label="End combat" @click="endCombat"/></div>
 <div v-if="!active" class="text-caption">Fill all 12 slots to start a practice encounter.</div>
 <template v-else>
 <div class="row items-center q-my-sm"><div class="text-subtitle1 col">Aether {{ aether }}/10</div><q-btn color="primary" label="Next round" :disable="pending!==null" @click="nextRound"/></div>
 <q-linear-progress :value="aether/10" color="cyan" class="q-mb-md"/>
 <div class="q-mb-md">
 <div class="row items-center q-gutter-sm"><div class="text-subtitle1 col">Hero · {{ hero.hp }}/{{ hero.max }} HP</div><q-btn flat dense icon="remove" @click="adjustHP(hero,-1)"/><q-btn flat dense icon="add" @click="adjustHP(hero,1)"/><q-btn flat label="Set HP" @click="setHeroHP"/></div>
 <q-linear-progress :value="hero.hp/hero.max" color="red-5" class="q-mb-sm"/>
 <div class="row items-center q-gutter-sm q-mb-sm"><q-select dense outlined class="col" v-model="monster" :options="monsterOptions" option-label="name" label="Bestiary monster"/><q-btn color="secondary" label="Add monster" :disable="!monster" @click="addMonster"/></div><div class="row items-center q-gutter-sm"><q-input dense outlined v-model="foeName" label="Enemy name" class="col"/><q-input dense outlined type="number" v-model.number="foeHP" label="HP" style="width:90px"/><q-btn color="secondary" label="Add enemy" @click="addFoe"/></div>
 <div v-for="foe in foes" :key="foe.id" class="q-my-sm q-pa-sm" style="border:1px solid #75664d;border-radius:6px">
 <div class="row items-center"><div class="col">{{ foe.name }} · {{ foe.hp }}/{{ foe.max }} HP <span v-if="!foe.hp">· Defeated</span></div><q-btn flat dense icon="remove" @click="adjustHP(foe,-1)"/><q-btn flat dense icon="add" @click="adjustHP(foe,1)"/><q-btn flat dense icon="close" @click="foes=foes.filter(x=>x.id!==foe.id)"/></div>
 <q-linear-progress :value="foe.hp/foe.max" color="red-5"/>
 <div v-if="foe.source" class="text-caption">Combat {{ foe.source.combatSkill }} · Protection {{ foe.source.protection }} · Move {{ foe.source.move }} · Parry {{ foe.source.parry }} · Evasion {{ foe.source.evasion }} · PDF p. {{ foe.source.page }}</div><q-input dense v-model="foe.actions" label="AI actions (one per line, optional)" type="textarea" autogrow/>
 <q-btn flat dense icon="casino" label="Roll AI" :disable="!foe.hp" @click="rollAI(foe)"/> <span>{{ foe.result }}</span>
 </div>
 <div class="row items-center q-gutter-xs q-mt-sm"><q-btn v-for="die in [4,6,8,10,12,20,100]" :key="die" flat dense :label="'D'+die" @click="rollDie(die)"/><span class="text-subtitle2">{{ diceResult }}</span></div>
 <div v-if="foes.length && foes.every(x=>x.hp===0)" class="text-positive q-mt-sm">Encounter cleared.</div>
 <div v-if="hero.hp===0" class="text-negative">Hero defeated.</div>
 </div><div class="hand-grid">
 <q-card v-for="slot in hand" :key="slot" flat bordered class="ability" :class="{ spent: spent.includes(slot) }">
 <img :key="combatCard(slot).way" :src="art(combatCard(slot).way || 'Blade')" :alt="combatCard(slot).name"/>
 <q-card-section class="q-pa-sm"><div class="text-caption">{{ combatCard(slot).type }} · {{ combatCard(slot).aether }} Aether</div><div class="name">{{ combatCard(slot).name }}</div><div class="text-caption">Range: {{ combatCard(slot).range || '—' }}</div><div class="q-mt-sm">{{ combatCard(slot).effect }}</div></q-card-section>
 <q-card-actions><q-btn flat color="cyan" label="Play" :disable="spent.includes(slot)||pending!==null||aether<combatCard(slot).aether" @click="play(slot)"/><q-btn flat label="Discard" :disable="spent.includes(slot)||pending!==null" @click="discard(slot)"/></q-card-actions>
 </q-card>
 </div>
 <div v-if="pending!==null" class="q-pa-sm q-mt-sm">Prime ability outcome: <q-btn flat color="positive" label="Success" @click="resolvePrime(true)"/><q-btn flat color="negative" label="Failure" @click="resolvePrime(false)"/></div>
 <div class="text-caption q-mt-sm">{{ combatLog }}</div>
 </template>
 </section>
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
 <q-checkbox dense :disable="active" :model-value="known.includes(card.id)" @update:model-value="toggleKnown(card.id)" label="Known"/>
 <template v-if="card.type!=='utility'"><q-btn flat dense round icon="remove" :disable="active||count(card.id)===0" @click="remove(card.id)"/><span>{{ count(card.id) }}/3</span><q-btn flat dense round icon="add" :disable="active||!known.includes(card.id)||count(card.id)>=3||deck.length>=12" @click="add(card.id)"/></template>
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
import bestiary from '../data/bestiary.json';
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
 const palette={Arcane:"#a78bfa",Arrow:"#86b879",Bastion:"#a8b7c7",Blade:"#e0b47a",Death:"#a3b65d",Devastation:"#65c8dd",Elemental:"#e27965",Might:"#c99b64",Restoration:"#f0d98c",Ritual:"#ce94d6",Shadow:"#9b92b9",Time:"#73bfb5"};
 const slotStyle=(id)=>{const card=cards.find(c=>c.id===id);const color=card&&palette[card.way];return color?{backgroundImage:`linear-gradient(${color}38,${color}38)`,boxShadow:`inset 3px 0 ${color}99`}:{};};
 const lookup=(id)=>cards.find(c=>c.id===id)||{name:'Unknown ability'};
 const eligible=(id)=>cards.some(c=>c.id===id&&selected.value.includes(c.way));
 const prune=()=>{selected.value=selected.value.slice(0,2);known.value=known.value.filter(eligible);deck.value=deck.value.filter(id=>known.value.includes(id));};
 const stringList=(value)=>Array.isArray(value)?value.filter(item=>typeof item==="string"):[];
 watch(key,()=>{try{const data=JSON.parse(localStorage.getItem(key.value)||'{}');selected.value=stringList(data.selected);known.value=stringList(data.known);deck.value=stringList(data.deck);prune();}catch{selected.value=[];known.value=[];deck.value=[];}},{immediate:true});
 watch([selected,known,deck],()=>{try{localStorage.setItem(key.value,JSON.stringify({selected:selected.value,known:known.value,deck:deck.value}));message.value='Saved locally on this device.';}catch{message.value='Unable to save locally.';}},{deep:true});
 const randomLoadout=()=>{if(active.value||selected.value.length!==2)return;const pool=cards.filter(c=>selected.value.includes(c.way)&&c.type!=='utility');const knownPool=pool.filter(c=>known.value.includes(c.id));const choices=knownPool.length>=4?knownPool:pool;const slots=choices.flatMap(c=>[c.id,c.id,c.id]);const result=[];while(result.length<12&&slots.length){const i=Math.floor(Math.random()*slots.length);result.push(slots.splice(i,1)[0]);}if(result.length!==12)return;known.value=Array.from(new Set([...known.value,...result]));deck.value=result;};
 const count=(id)=>deck.value.filter(x=>x===id).length;
 const add=(id)=>{if(known.value.includes(id)&&eligible(id)&&deck.value.length<12&&count(id)<3&&cards.some(c=>c.id===id&&c.type!=='utility'))deck.value.push(id);};
 const remove=(id)=>{const i=deck.value.lastIndexOf(id);if(i>=0)deck.value.splice(i,1);};
 const toggleKnown=(id)=>{if(known.value.includes(id)){known.value=known.value.filter(x=>x!==id);deck.value=deck.value.filter(x=>x!==id);}else if(eligible(id))known.value.push(id);};
 const disableWay=(opt)=>selected.value.length>=2&&!selected.value.includes(opt.value);
 const available=computed(()=>cards.filter(c=>selected.value.includes(c.way)&&[c.name,c.effect,label(c.way)].join(' ').toLowerCase().includes((search.value||'').toLowerCase())));
 const art=(w)=>`/LondonDungeons/${String(w).toLowerCase()}.webp`;
 const active=ref(false), round=ref(0), aether=ref(10), hand=ref([]), combatDeck=ref([]), pending=ref(null), combatLog=ref('');
 const hero=ref({hp:22,max:22}), foes=ref([]), foeName=ref(''), foeHP=ref(12), diceResult=ref('');let foeSerial=0;
 const monster=ref(null), monsterOptions=bestiary.monsters;
 const addMonster=()=>{const m=monster.value;if(!m)return;const names=m.actions;const weighted=names.length===4?[names[0],names[0],names[1],names[1],names[2],names[3]]:[];foes.value.push({id:++foeSerial,name:m.name,hp:m.hp,max:m.hp,source:m,actions:weighted.join("\n"),result:""});};
 const adjustHP=(unit,delta)=>{unit.hp=Math.max(0,Math.min(unit.max,unit.hp+delta));};
 const setHeroHP=()=>{const raw=window.prompt('Maximum hero HP',String(hero.value.max));if(raw===null)return;const n=Math.floor(Number(raw));if(Number.isFinite(n)&&n>0)hero.value={hp:n,max:n};};
 const addFoe=()=>{const n=Math.floor(Number(foeHP.value));if(!Number.isFinite(n)||n<1)return;foes.value.push({id:++foeSerial,name:String(foeName.value||'Enemy'),hp:n,max:n,actions:'',result:''});foeName.value='';};
 const rollDie=(die)=>{diceResult.value=`D${die}: ${Math.floor(Math.random()*die)+1}`;};
 const rollAI=(foe)=>{const actions=String(foe.actions||'').split('\n').map(x=>x.trim()).filter(Boolean);const n=Math.floor(Math.random()*(actions.length||6));foe.result=actions.length?`${n+1}: ${actions[n]}`:`D6: ${n+1} — consult enemy table`;};
 const spent=ref([]), snapshots=ref({});
 const weapon={name:'Weapon Strike',way:'Blade',type:'combat',aether:3,range:'Weapon range',effect:'Resolve using your equipped weapon. Cost provisional until equipment integration.'};
 const liveCard=(slot)=>combatDeck.value[slot]==='__weapon__'?weapon:cards.find(c=>c.id===combatDeck.value[slot])||weapon;
 const combatCard=(slot)=>snapshots.value[slot]||liveCard(slot);
 const draw=()=>{while(hand.value.length<5){const availableSlots=combatDeck.value.map((id,index)=>index).filter(index=>combatDeck.value[index]!==null&&!hand.value.includes(index));if(!availableSlots.length)break;hand.value.push(availableSlots[Math.floor(Math.random()*availableSlots.length)]);}};
 const startCombat=()=>{if(deck.value.length!==12)return;combatDeck.value=[...deck.value];hand.value=[];spent.value=[];snapshots.value={};round.value=1;aether.value=10;pending.value=null;active.value=true;draw();combatLog.value='Combat started. Draw five cards.';};
 const endCombat=()=>{active.value=false;pending.value=null;hand.value=[];spent.value=[];snapshots.value={};combatDeck.value=[];};
 const discard=(slot)=>{if(spent.value.includes(slot))return;snapshots.value[slot]=liveCard(slot);spent.value.push(slot);};
 const play=(slot)=>{const card=combatCard(slot);if(spent.value.includes(slot)||pending.value!==null||!hand.value.includes(slot)||aether.value<card.aether)return;aether.value-=card.aether;discard(slot);combatLog.value=String(card.name)+' played.';if(card.type==='prime')pending.value=slot;};
 const resolvePrime=(success)=>{if(pending.value===null)return;const slot=pending.value,id=combatDeck.value[slot];if(success){combatDeck.value=combatDeck.value.map(x=>x===id?'__weapon__':x);combatLog.value='Prime succeeded: all copies replaced by Weapon Strike.';}else{combatDeck.value[slot]=null;combatLog.value='Prime failed: one copy removed for this combat.';}pending.value=null;};
 const nextRound=()=>{if(pending.value!==null)return;hand.value=hand.value.filter(slot=>!spent.value.includes(slot));spent.value=[];snapshots.value={};round.value+=1;aether.value=10;draw();combatLog.value='Aether restored; hand replenished.';};
 watch(key,endCombat);
 return {monster,monsterOptions,addMonster,hero,foes,foeName,foeHP,diceResult,adjustHP,setHeroHP,addFoe,rollDie,rollAI,slotStyle,randomLoadout,selected,known,deck,search,message,ways,label,lookup,prune,count,add,remove,toggleKnown,disableWay,available,art,active,round,aether,hand,spent,pending,combatLog,combatCard,startCombat,endCombat,discard,play,resolvePrime,nextRound};
 }
});
</script>
<style scoped>
.slots{display:grid;grid-template-columns:repeat(auto-fit,minmax(155px,1fr));gap:6px}.slot{display:flex;align-items:center;gap:8px;background:#252a38;color:#eee9df;padding:7px;border-radius:6px;min-height:48px}.slot span:nth-child(2){flex:1;font-size:12px}.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,230px),1fr));gap:12px}.ability{background:#171b24;color:#eee9df;border-color:#75664d;overflow:hidden;display:flex;flex-direction:column}.ability img{width:100%;height:120px;object-fit:cover}.ability .q-card__section{flex:1;font-size:13px}.name{font-family:Georgia,serif;font-weight:bold;font-size:17px;color:#e2cda4}
.combat-panel{border:1px solid #75664d;border-radius:8px;background:#222733}.hand-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,180px),1fr));gap:8px}
.ability.spent{filter:grayscale(1);opacity:.45;}.ability.spent .q-card__actions{pointer-events:none;}
</style>