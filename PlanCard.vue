<template>
  <div class="plan-card">
    <div class="plan-header">
      <div>
        <div class="plan-day">{{ session.day }}</div>
        <div class="plan-hours">Total: {{ session.hours.toFixed(1) }} hrs</div>
      </div>
    </div>
    <div class="activity-list">
      <div class="activity-item" v-for="item in session.activities" :key="item.name">
        <span>{{ item.name }}</span>
        <span>{{ item.hours.toFixed(1) }}h</span>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  session: Object
})
</script>

<style scoped>
.plan-card {
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 20px;
  padding: 18px 20px;
}

.plan-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  margin-bottom: 14px;
}

.plan-day {
  font-weight: 700;
  color: #0f172a;
}

.plan-hours {
  color: #334155;
  font-size: 0.95rem;
}

.activity-list {
  display: grid;
  gap: 10px;
}

.activity-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 16px;
  border-radius: 14px;
  background: #f8fafc;
  color: #334155;
  font-size: 0.96rem;
}
</style>
