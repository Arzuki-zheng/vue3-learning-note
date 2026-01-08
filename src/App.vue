<script setup lang="ts">
import { reactive, ref, computed } from 'vue';
import ListItem from './components/ListItem.vue';
import ListInput from './components/ListInput.vue';

// --- 模式 A：你原本的寫法 (Reactive Array) ---
// 優點：寫起來最精簡
// 缺點：不能直接 cart = []，必須用 cart.length = 0 清空
const cart = reactive([
  { id: 1, name: 'Vue 3 實戰', price: 500 }
]);

/*
// --- 模式 B：Ref 寫法 (Ref Array) ---
// 優點：可以整組替換（例如從 API 抓資料回來時直接 cart.value = data）
// 缺點：在 JS 邏輯裡每一行都要加 .value，看起來比較雜
const cart = ref([
  { id: 1, name: 'Vue 3 實戰', price: 500 }
]);
*/

/*
// --- 模式 C：進階封裝寫法 (Reactive Object) ---
// 優點：最推薦！兼具 reactive 的直觀與 ref 的靈活性，方便擴充其他狀態（如讀取中）
const state = reactive({
  list: [{ id: 1, name: 'Vue 3 實戰', price: 500 }],
  isLoading: false 
});
*/

// ---------------------------------------------
// 邏輯修改展示 (以模式 A 為主，註解處顯示其他模式差異)
// ---------------------------------------------

const handleAdd = (data: { name: string, price: number }) => {
  const newItem = { id: Date.now(), ...data };
  
  cart.push(newItem);              // 模式 A
  // cart.value.push(newItem);     // 模式 B (多了 .value)
  // state.list.push(newItem);     // 模式 C (多了 .list)
};

const handleDelete = (id: number) => {
  // 模式 A 的寫法
  const index = cart.findIndex(i => i.id === id);
  if (index !== -1) cart.splice(index, 1);

  /* 模式 B (Ref)
  const index = cart.value.findIndex(i => i.id === id);
  if (index !== -1) cart.value.splice(index, 1);
  */

  /* 模式 C (封裝)
  const index = state.list.findIndex(i => i.id === id);
  if (index !== -1) state.list.splice(index, 1);
  */
};

const total = computed(() => {
  return cart.reduce((s, i) => s + i.price, 0);       // 模式 A
  // return cart.value.reduce((s, i) => s + i.price, 0); // 模式 B
  // return state.list.reduce((s, i) => s + i.price, 0); // 模式 C
});

// 清空功能示範
const clearCart = () => {
  cart.length = 0;      // 模式 A：特殊操作
  // cart.value = [];   // 模式 B：直接賦值 (直觀)
  // state.list = [];   // 模式 C：屬性賦值 (最直觀且安全)
};
</script>

<template>
  <div class="app">
    <h1>🛒 模組化購物清單</h1>
    
    <ListItem 
      v-for="item in cart" 
      :key="item.id" 
      :item="item" 
      @delete="handleDelete" 
    />

    <ListInput @add="handleAdd" />

    <div class="summary">
      <h2>總計：${{ total }}</h2>
      <button @click="clearCart">清空購物車</button>
    </div>
  </div>
</template>