<template>
  <div class="store-container">
    <!-- ส่วนเดิม: Title -->
    <h1>{{ configData.appTitle }}</h1>

    <!-- ส่วนเดิม: ข้อมูลติดต่อ -->
    <div class="contact-info">
      <h2>ติดต่อเรา</h2>
      <p>โทร: {{ configData.contact.phone }}</p>
      <p>อีเมล: {{ configData.contact.email }}</p>
      <p>LINE: {{ configData.contact.line }}</p>
    </div>

    <!-- ส่วนเดิม: Features -->
    <div class="features-list">
      <div v-for="item in configData.features" :key="item.id" class="card">
        <h3>{{ item.title }}</h3>
        <p>{{ item.desc }}</p>
      </div>
    </div>

    <!-- ส่วนที่เพิ่มต่อ: รายการสินค้าและคำนวณยอดขาย -->
    <div class="products-section">
      <h2>รายการสินค้า</h2>
      <div v-for="item in configData.products" :key="item.id" class="card">
        <h3>{{ item.name }} - {{ item.price }} บาท</h3>
        <button @click="decrease(item.id)">-</button>
        <span> จำนวน: {{ quantities[item.id] || 0 }} </span>
        <button @click="increase(item.id)">+</button>
      </div>

      <div class="summary">
        <h2>ยอดรวมทั้งหมด: {{ totalSales.toLocaleString() }} บาท</h2>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import config from './config.json'

const configData = ref(config)

// เก็บจำนวนสินค้าที่เลือกแยกตาม id เช่น { 1: 2, 2: 1 }
const quantities = ref({})

const increase = (id) => {
  quantities.value[id] = (quantities.value[id] || 0) + 1
}

const decrease = (id) => {
  if (quantities.value[id] > 0) {
    quantities.value[id]--
  }
}

// คำนวณยอดขายรวมอัตโนมัติทุกครั้งที่จำนวนเปลี่ยน
const totalSales = computed(() => {
  return configData.value.products.reduce((sum, item) => {
    const qty = quantities.value[item.id] || 0
    return sum + (item.price * qty)
  }, 0)
})
</script>
