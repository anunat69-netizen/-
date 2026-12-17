<template>
  <div class="store-container">
    <!-- แสดงผล Title -->
    <h1>{{ config.appTitle }}</h1>

    <div class="contact-info">
      <h2>ติดต่อเรา</h2>
      <p>โทร: {{ config.contact.phone }}</p>
      <p>อีเมล: {{ config.contact.email }}</p>
    </div>

    <!-- แสดงรายการ Features แบบลูป -->
    <div class="features-list">
      <div v-for="item in config.features" :key="item.id" class="card">
        <h3>{{ item.title }}</h3>
        <p>{{ item.desc }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
// นำเข้าไฟล์ JSON จากภายนอก
import config from './config.json'

// ใช้ ref ครอบเพื่อให้ข้อมูลพร้อมทำงาน
const configData = ref(config)
</script>

### ข้อดีของวิธีนี้
* **เราแก้คนเดียว:** ถ้าจะเปลี่ยนเบอร์, เปลี่ยนเมสเซจ หรือเพิ่มโปรโมชั่น เข้าไปแก้ที่ไฟล์ `config.json` ตัวเดียวจบเลย ไม่ต้องไปแตะไฟล์ Vue
* **ปลอดภัยสำหรับลูกค้า:** ลูกค้าจะเอาโค้ดไปรันได้ แต่เข้าไปแก้ Logic หลักของระบบไม่เป็น ไม่เผลอทำโค้ดพังแน่นอน ครับ

คุณสามารถก๊อปปี้โครงสร้างนี้ไปปรับใช้ในโปรเจกต์ของคุณได้เลยครับ
