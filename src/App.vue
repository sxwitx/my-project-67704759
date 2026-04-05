<template>
  <div class="page">
    <!-- Sidebar -->
    <div class="sidebar">
      <div class="logo">
        <span class="logo-icon">📦</span>
        <span class="logo-text">EQ System</span>
      </div>
      <div class="menu-label">เมนูหลัก</div>
      <div class="menu-item active">📋 รายการเบิกอุปกรณ์</div>
      <div class="menu-item">📊 รายงานสรุป</div>
      <div class="menu-item">⚙️ ตั้งค่า</div>
      <div class="sidebar-footer">
        <div class="user-box">
          <div class="user-avatar">ม</div>
          <div>
            <div class="user-name">มหาวิทยาลัยศรีปทุม</div>
            <div class="user-sub">วิทยาเขตชลบุรี</div>
          </div>
        </div>
      </div>
    </div>

    <!-- Main -->
    <div class="main">
      <!-- Top bar -->
      <div class="topbar">
        <div>
          <div class="page-title">รายการเบิกอุปกรณ์</div>
          <div class="page-sub">ICT49467 | ภาคเรียนที่ 2/2568</div>
        </div>
        <div class="topbar-right">
          <div class="date-badge">📅 {{ today }}</div>
        </div>
      </div>

      <!-- Stat cards -->
      <div class="stats">
        <div class="stat-card green">
          <div class="stat-icon">📋</div>
          <div>
            <div class="stat-num">{{ items.length }}</div>
            <div class="stat-label">รายการทั้งหมด</div>
          </div>
        </div>
        <div class="stat-card orange">
          <div class="stat-icon">🔢</div>
          <div>
            <div class="stat-num">{{ totalAmount }}</div>
            <div class="stat-label">จำนวนรวม</div>
          </div>
        </div>
        <div class="stat-card blue">
          <div class="stat-icon">📦</div>
          <div>
            <div class="stat-num">{{ uniqueEquip }}</div>
            <div class="stat-label">ประเภทอุปกรณ์</div>
          </div>
        </div>
        <div class="stat-card purple">
          <div class="stat-icon">👥</div>
          <div>
            <div class="stat-num">{{ uniqueNames }}</div>
            <div class="stat-label">ผู้เบิกทั้งหมด</div>
          </div>
        </div>
      </div>

      <!-- Table -->
      <div class="table-card">
        <div class="table-header">
          <h2>📋 ตารางรายการเบิกอุปกรณ์</h2>
          <span class="total-badge">ทั้งหมด {{ items.length }} รายการ</span>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>#</th>
                <th>ชื่อ-นามสกุล</th>
                <th>รายการอุปกรณ์</th>
                <th>จำนวน</th>
                <th>วันที่เบิก</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(item, index) in items" :key="index">
                <td><span class="num">{{ index + 1 }}</span></td>
                <td>
                  <div class="person">
                    <div class="avatar">{{ item.name?.charAt(0) }}</div>
                    <span class="person-name">{{ item.name }}</span>
                  </div>
                </td>
                <td><span class="badge">{{ item.equipment }}</span></td>
                <td><span class="amount">{{ item.amount }}</span></td>
                <td><span class="date-text">{{ item.date }}</span></td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'

const items = ref([])

const today = new Date().toLocaleDateString('th-TH', {
  year: 'numeric', month: 'long', day: 'numeric'
})

onMounted(async () => {
  const res = await fetch('http://localhost:5678/webhook/equipment')
  items.value = await res.json()
})

const totalAmount = computed(() =>
  items.value.reduce((sum, i) => sum + Number(i.amount || 0), 0)
)
const uniqueEquip = computed(() =>
  new Set(items.value.map(i => i.equipment)).size
)
const uniqueNames = computed(() =>
  new Set(items.value.map(i => i.name)).size
)
</script>

<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
html, body, #app { height: 100%; width: 100%; }

.page {
  display: flex;
  height: 100vh;
  width: 100vw;
  font-family: 'Segoe UI', sans-serif;
  background: #f0f4f8;
  overflow: hidden;
}

/* Sidebar */
.sidebar {
  width: 240px;
  min-width: 240px;
  background: linear-gradient(180deg, #1a5c38 0%, #0f3d24 100%);
  display: flex;
  flex-direction: column;
  padding: 24px 16px;
  color: white;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 36px;
  padding: 0 8px;
}
.logo-icon { font-size: 28px; }
.logo-text { font-size: 20px; font-weight: 700; }

.menu-label {
  font-size: 11px;
  color: rgba(255,255,255,0.4);
  letter-spacing: 1.5px;
  text-transform: uppercase;
  padding: 0 8px;
  margin-bottom: 8px;
}

.menu-item {
  padding: 12px 16px;
  border-radius: 10px;
  font-size: 14px;
  color: rgba(255,255,255,0.7);
  cursor: pointer;
  margin-bottom: 4px;
  transition: all 0.2s;
}
.menu-item:hover { background: rgba(255,255,255,0.1); color: white; }
.menu-item.active { background: rgba(255,255,255,0.15); color: white; font-weight: 600; }

.sidebar-footer { margin-top: auto; }
.user-box {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px;
  background: rgba(255,255,255,0.08);
  border-radius: 12px;
}
.user-avatar {
  width: 36px; height: 36px;
  background: #2ecc71;
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-weight: 700; font-size: 16px;
}
.user-name { font-size: 13px; font-weight: 600; }
.user-sub { font-size: 11px; color: rgba(255,255,255,0.5); }

/* Main */
.main {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  padding: 24px;
  gap: 20px;
}

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.page-title { font-size: 24px; font-weight: 700; color: #1a1a2e; }
.page-sub { font-size: 13px; color: #888; margin-top: 2px; }
.date-badge {
  background: white;
  border-radius: 20px;
  padding: 8px 18px;
  font-size: 13px;
  color: #555;
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}

/* Stats */
.stats {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}

.stat-card {
  background: white;
  border-radius: 16px;
  padding: 20px;
  display: flex;
  align-items: center;
  gap: 16px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.06);
  border-left: 4px solid;
}
.stat-card.green { border-color: #2ecc71; }
.stat-card.orange { border-color: #f39c12; }
.stat-card.blue { border-color: #3498db; }
.stat-card.purple { border-color: #9b59b6; }

.stat-icon { font-size: 28px; }
.stat-num { font-size: 28px; font-weight: 700; color: #1a1a2e; line-height: 1; }
.stat-label { font-size: 12px; color: #888; margin-top: 4px; }

/* Table */
.table-card {
  background: white;
  border-radius: 16px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.06);
  display: flex;
  flex-direction: column;
  flex: 1;
  overflow: hidden;
}

.table-header {
  padding: 18px 24px;
  border-bottom: 1px solid #f0f0f0;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.table-header h2 { font-size: 16px; color: #1a1a2e; }
.total-badge {
  background: #e8f5e9;
  color: #2e7d32;
  padding: 4px 14px;
  border-radius: 20px;
  font-size: 13px;
  font-weight: 500;
}

.table-wrap { overflow-y: auto; flex: 1; }

table { width: 100%; border-collapse: collapse; }

thead tr { background: #fafafa; position: sticky; top: 0; z-index: 1; }

th {
  padding: 12px 20px;
  text-align: left;
  font-size: 12px;
  color: #999;
  text-transform: uppercase;
  letter-spacing: 1px;
  font-weight: 600;
  border-bottom: 1px solid #f0f0f0;
}

td {
  padding: 14px 20px;
  border-bottom: 1px solid #f8f8f8;
  font-size: 14px;
  color: #333;
}
tr:hover td { background: #f8fff9; }
tr:last-child td { border-bottom: none; }

.num {
  background: #f0f0f0;
  color: #666;
  width: 26px; height: 26px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center; justify-content: center;
  font-size: 12px; font-weight: 600;
}

.person { display: flex; align-items: center; gap: 10px; }
.avatar {
  width: 34px; height: 34px;
  background: linear-gradient(135deg, #2ecc71, #1a7a4a);
  color: white; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-weight: 700; font-size: 14px; flex-shrink: 0;
}
.person-name { font-weight: 500; }

.badge {
  background: #e8f5e9; color: #1b5e20;
  padding: 4px 12px; border-radius: 20px;
  font-size: 13px; font-weight: 500;
}

.amount {
  background: #fff3e0; color: #e65100;
  padding: 4px 12px; border-radius: 20px;
  font-size: 13px; font-weight: 700;
}

.date-text { color: #888; font-size: 13px; }
</style>