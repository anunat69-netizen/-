<template>
  <!-- ดึงธีมสีจาก config.theme มาเป็น CSS Variables -->
  <div class="app-wrapper" :style="themeStyles">
    
    <!-- Header ร้าน -->
    <header class="shop-header">
      <div class="header-content">
        <h1>{{ config.shopName }}</h1>
        <p class="tagline">{{ config.tagline }}</p>
        <div class="shop-meta">
          <span>🕒 {{ config.openHours }}</span>
          <span>📞 {{ config.phone }}</span>
          <span v-if="config.lineOaId">💬 LINE: {{ config.lineOaId }}</span>
        </div>
        <p v-if="config.cateringNote" class="catering-note">
          ✨ {{ config.cateringNote }}
        </p>
      </div>
    </header>

    <main class="container">
      <!-- ช่องค้นหา -->
      <div class="search-box">
        <input
          v-model="searchQuery"
          type="text"
          :placeholder="config.labels?.searchPlaceholder || 'ค้นหาเมนู...'"
        />
      </div>

      <!-- รายการเมนู -->
      <div class="menu-grid">
        <div v-for="item in filteredMenus" :key="item.id" class="menu-card">
          <div class="menu-img-wrap">
            <img
              v-if="item.img"
              :src="item.img"
              :alt="item.name"
              class="menu-img"
            />
            <div v-else class="menu-emoji">
              {{ item.emoji || config.labels?.defaultEmoji || '🌶️' }}
            </div>
          </div>

          <div class="menu-info">
            <span class="menu-cat">{{ item.cat }}</span>
            <h3 class="menu-name">{{ item.name }}</h3>
            <p class="menu-desc">{{ item.desc }}</p>

            <div class="menu-footer">
              <span class="menu-price">{{ item.price }} บาท</span>

              <div class="qty-control">
                <button @click="decrease(item.id)" :disabled="!quantities[item.id]">-</button>
                <span class="qty-num">{{ quantities[item.id] || 0 }}</span>
                <button class="btn-add" @click="increase(item.id)">+</button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- แจ้งเตือนเมื่อค้นหาไม่เจอ -->
      <p v-if="filteredMenus.length === 0" class="empty-text">
        ไม่พบเมนูที่ค้นหาครับ
      </p>
    </main>

    <!-- แถบตะกร้าด้านล่าง (แสดงเมื่อมีการเลือกเมนู) -->
    <div v-if="totalItems > 0" class="cart-bar" @click="showModal = true">
      <div class="cart-bar-left">
        <span class="cart-badge">{{ totalItems }}</span>
        <span>{{ config.labels?.itemTotalLabel || 'รวมค่าอาหาร' }}</span>
      </div>
      <div class="cart-bar-right">
        <strong>{{ foodTotal.toLocaleString() }} บาท</strong>
        <span class="btn-checkout">ดูตะกร้า / สั่งซื้อ &rsaquo;</span>
      </div>
    </div>

    <!-- Modal สรุปคำสั่งซื้อ -->
    <div v-if="showModal" class="modal-overlay" @click.self="showModal = false">
      <div class="modal-content">
        <div class="modal-header">
          <h2>{{ config.labels?.modalTitle || '🛒 สรุปรายการสั่งซื้อ' }}</h2>
          <button class="btn-close" @click="showModal = false">✕</button>
        </div>

        <div class="modal-body">
          <!-- รายการที่เลือก -->
          <div v-for="item in cartItems" :key="item.id" class="cart-item-row">
            <div>
              <strong>{{ item.name }}</strong>
              <div class="muted-text">{{ item.price }} x {{ item.qty }}</div>
            </div>
            <div class="cart-item-right">
              <span>{{ (item.price * item.qty).toLocaleString() }} ฿</span>
            </div>
          </div>

          <hr class="divider" />

          <!-- คำนวณระยะทางค่าส่ง -->
          <div class="delivery-calc">
            <label>ระยะทางจัดส่งโดยประมาณ (กม.)</label>
            <input v-model.number="distanceKm" type="number" min="0" step="0.5" />
            <small class="muted-text">
              ส่งฟรี {{ config.freeKm }} กม. แรก / เริ่มต้น {{ config.baseFee }} บาท / กม. ละ {{ config.perKmFee }} บาท
            </small>
          </div>

          <!-- สรุปยอด -->
          <div class="summary-rows">
            <div class="summary-row">
              <span>{{ config.labels?.itemTotalLabel || 'รวมค่าอาหาร' }}</span>
              <span>{{ foodTotal.toLocaleString() }} บาท</span>
            </div>
            <div class="summary-row">
              <span>ค่าจัดส่ง ({{ distanceKm || 0 }} กม.)</span>
              <span>{{ deliveryFee === 0 ? 'ฟรี' : deliveryFee.toLocaleString() + ' บาท' }}</span>
            </div>
            <div class="summary-row total-row">
              <span>ยอดสุทธิ</span>
              <span class="price-highlight">{{ grandTotal.toLocaleString() }} บาท</span>
            </div>
          </div>

          <!-- ข้อมูลการโอนเงิน -->
          <div class="payment-box">
            <p><strong>ช่องทางชำระเงิน:</strong> {{ config.bankName }}</p>
            <p v-if="config.accName"><strong>ชื่อบัญชี:</strong> {{ config.accName }}</p>
            <p v-if="config.accNo"><strong>เลขบัญชี:</strong> {{ config.accNo }}</p>
            <img v-if="config.paymentQrImg" :src="config.paymentQrImg" alt="QR PromptPay" class="qr-img" />
          </div>

          <!-- ปุ่มคัดลอกออเดอร์ -->
          <button class="btn-submit" @click="copyOrderText">
            {{ copied ? '✅ คัดลอกออเดอร์แล้ว! นำไปวางใน LINE ได้เลย' : '📋 คัดลอกรายการสั่งซื้อ' }}
          </button>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
// นำเข้าไฟล์ JSON จากโฟลเดอร์เดียวกัน
import shopData from './config.json'

// แยก config และ menus จากโครงสร้าง JSON ของคุณ
const config = ref(shopData.config)
const menus = ref(shopData.menus)

// ตัวแปรการทำงาน
const searchQuery = ref('')
const quantities = ref({})
const showModal = ref(false)
const distanceKm = ref(0)
const copied = ref(false)

// ผูกสีจาก config.theme เข้ากับ CSS Variables
const themeStyles = computed(() => {
  const t = config.value.theme || {}
  return {
    '--primary': t.primary || '#dc2626',
    '--primary-dark': t.primaryDark || '#b91c1c',
    '--primary-text': t.primaryText || '#ffffff',
    '--price-color': t.priceColor || '#dc2626',
    '--bg': t.bg || '#fafaf9',
    '--card-bg': t.cardBg || '#ffffff',
    '--text': t.text || '#1c1917',
    '--muted': t.muted || '#64748b',
    '--header-bg': t.headerBg || '#18181b',
    '--header-text': t.headerText || '#fef08a',
    '--border': t.border || '#e7e5e4',
    '--cart-bg': t.cartBg || '#18181b',
    '--cart-text': t.cartText || '#ffffff',
  }
})

// กรองเมนูตามช่องค้นหา
const filteredMenus = computed(() => {
  const q = searchQuery.value.trim().toLowerCase()
  if (!q) return menus.value
  return menus.value.filter(
    (m) =>
      m.name.toLowerCase().includes(q) ||
      m.cat.toLowerCase().includes(q) ||
      (m.desc && m.desc.toLowerCase().includes(q))
  )
})

// เพิ่ม / ลด จำนวนสินค้า
const increase = (id) => {
  quantities.value[id] = (quantities.value[id] || 0) + 1
}

const decrease = (id) => {
  if (quantities.value[id] > 0) {
    quantities.value[id]--
  }
}

// รายการที่อยู่ในตะกร้า
const cartItems = computed(() => {
  return menus.value
    .filter((m) => (quantities.value[m.id] || 0) > 0)
    .map((m) => ({
      ...m,
      qty: quantities.value[m.id],
    }))
})

// จำนวนชิ้นรวม
const totalItems = computed(() => {
  return cartItems.value.reduce((sum, item) => sum + item.qty, 0)
})

// รวมค่าอาหาร
const foodTotal = computed(() => {
  return cartItems.value.reduce((sum, item) => sum + item.price * item.qty, 0)
})

// คำนวณค่าส่งตาม freeKm, baseFee, perKmFee ใน JSON
const deliveryFee = computed(() => {
  const km = Number(distanceKm.value) || 0
  const freeKm = Number(config.value.freeKm) || 0
  if (km <= freeKm) return 0
  const extraKm = Math.ceil(km - freeKm)
  return (Number(config.value.baseFee) || 0) + extraKm * (Number(config.value.perKmFee) || 0)
})

// ยอดสุทธิ
const grandTotal = computed(() => foodTotal.value + deliveryFee.value)

// คัดลอกสรุปออเดอร์ไปส่งใน LINE
const copyOrderText = async () => {
  const lines = [
    `ออเดอร์จาก: ${config.value.shopName}`,
    '------------------',
    ...cartItems.value.map((i) => `- ${i.name} x${i.qty} = ${i.price * i.qty} บาท`),
    '------------------',
    `รวมค่าอาหาร: ${foodTotal.value} บาท`,
    `ค่าจัดส่ง (${distanceKm.value || 0} กม.): ${deliveryFee.value === 0 ? 'ฟรี' : deliveryFee.value + ' บาท'}`,
    `ยอดสุทธิ: ${grandTotal.value} บาท`,
  ]
  try {
    await navigator.clipboard.writeText(lines.join('\n'))
    copied.value = true
    setTimeout(() => (copied.value = false), 3000)
  } catch {
    alert(lines.join('\n'))
  }
}
</script>

<style scoped>
.app-wrapper {
  min-height: 100vh;
  background-color: var(--bg);
  color: var(--text);
  font-family: 'Sarabun', sans-serif, system-ui;
  padding-bottom: 90px;
}

.shop-header {
  background-color: var(--header-bg);
  color: var(--header-text);
  padding: 24px 16px;
  text-align: center;
}
.shop-header h1 {
  margin: 0 0 8px;
  font-size: 1.8rem;
}
.tagline {
  margin: 0 0 12px;
  color: #f8fafc;
  font-size: 0.95rem;
}
.shop-meta {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 12px;
  font-size: 0.85rem;
  color: #e2e8f0;
}
.catering-note {
  margin-top: 10px;
  font-size: 0.85rem;
  background: rgba(255, 255, 255, 0.1);
  display: inline-block;
  padding: 4px 12px;
  border-radius: 99px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
  padding: 16px;
}

.search-box input {
  width: 100%;
  box-sizing: border-box;
  padding: 12px 16px;
  border: 1px solid var(--border);
  border-radius: 12px;
  font-size: 1rem;
  margin-bottom: 20px;
  background: var(--card-bg);
}

.menu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 16px;
}

.menu-card {
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 14px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.menu-img-wrap {
  height: 160px;
  background: #f1f5f9;
  display: flex;
  align-items: center;
  justify-content: center;
}
.menu-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.menu-emoji {
  font-size: 3rem;
}

.menu-info {
  padding: 14px;
  display: flex;
  flex-direction: column;
  flex: 1;
}
.menu-cat {
  font-size: 0.75rem;
  color: var(--muted);
}
.menu-name {
  margin: 4px 0;
  font-size: 1.1rem;
}
.menu-desc {
  margin: 0 0 12px;
  font-size: 0.85rem;
  color: var(--muted);
  flex: 1;
}

.menu-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.menu-price {
  font-weight: bold;
  font-size: 1.1rem;
  color: var(--price-color);
}

.qty-control {
  display: flex;
  align-items: center;
  gap: 8px;
}
.qty-control button {
  width: 28px;
  height: 28px;
  border-radius: 8px;
  border: 1px solid var(--border);
  background: #fff;
  cursor: pointer;
  font-weight: bold;
}
.qty-control .btn-add {
  background: var(--primary);
  color: var(--primary-text);
  border-color: var(--primary);
}
.qty-control button:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
.qty-num {
  min-width: 18px;
  text-align: center;
  font-weight: bold;
}

.empty-text {
  text-align: center;
  color: var(--muted);
  margin-top: 40px;
}

/* Cart Bar */
.cart-bar {
  position: fixed;
  bottom: 16px;
  left: 50%;
  transform: translateX(-50%);
  width: calc(100% - 32px);
  max-width: 868px;
  background: var(--cart-bg);
  color: var(--cart-text);
  padding: 14px 20px;
  border-radius: 14px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
}
.cart-bar-left, .cart-bar-right {
  display: flex;
  align-items: center;
  gap: 10px;
}
.cart-badge {
  background: var(--primary);
  color: var(--primary-text);
  padding: 2px 8px;
  border-radius: 99px;
  font-weight: bold;
  font-size: 0.85rem;
}
.btn-checkout {
  font-size: 0.9rem;
  opacity: 0.9;
}

/* Modal */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 16px;
  z-index: 100;
}
.modal-content {
  background: var(--card-bg);
  width: 100%;
  max-width: 460px;
  border-radius: 16px;
  overflow: hidden;
  max-height: 90vh;
  display: flex;
  flex-direction: column;
}
.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 18px;
  border-bottom: 1px solid var(--border);
}
.modal-header h2 {
  margin: 0;
  font-size: 1.1rem;
}
.btn-close {
  border: none;
  background: transparent;
  font-size: 1.2rem;
  cursor: pointer;
}
.modal-body {
  padding: 18px;
  overflow-y: auto;
}
.cart-item-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
}
.muted-text {
  color: var(--muted);
  font-size: 0.85rem;
}
.divider {
  border: none;
  border-top: 1px solid var(--border);
  margin: 14px 0;
}
.delivery-calc {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 14px;
}
.delivery-calc input {
  padding: 8px 12px;
  border: 1px solid var(--border);
  border-radius: 8px;
  font-size: 1rem;
}
.summary-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 6px;
}
.total-row {
  font-weight: bold;
  font-size: 1.15rem;
  margin-top: 8px;
}
.price-highlight {
  color: var(--price-color);
}
.payment-box {
  background: #f8fafc;
  padding: 12px;
  border-radius: 10px;
  margin: 14px 0;
  font-size: 0.9rem;
}
.payment-box p {
  margin: 4px 0;
}
.qr-img {
  max-width: 180px;
  margin-top: 8px;
  border-radius: 8px;
}
.btn-submit {
  width: 100%;
  padding: 12px;
  background: var(--primary);
  color: var(--primary-text);
  border: none;
  border-radius: 10px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
}
.btn-submit:hover {
  background: var(--primary-dark);
}
</style>
