<template>
  <div class="subject-card">
    <div class="subject-header">
      <div>
        <h2>Add Study Subject</h2>
        <p>Enter your subject name and weekly study hours.</p>
      </div>
      <span class="tag">Smart input</span>
    </div>

    <form @submit.prevent="submitSubject" class="subject-form">
      <label>
        Subject name
        <input v-model="subjectName" type="text" placeholder="e.g. Physics" />
      </label>
      <label>
        Hours per week
        <input v-model.number="hoursPerWeek" type="number" min="1" placeholder="e.g. 6" />
      </label>
      <div class="form-actions">
        <button type="submit" :disabled="!canAdd">Add subject</button>
      </div>
    </form>

    <div v-if="items.length" class="subject-list">
      <div class="subject-row" v-for="(subject, index) in items" :key="subject.name + index">
        <div>
          <div class="subject-title">{{ subject.name }}</div>
          <div class="subject-meta">{{ subject.hours }} hrs / week</div>
        </div>
        <button class="delete-btn" @click="remove(index)">Remove</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, defineEmits, defineProps } from 'vue'

const emits = defineEmits(['add-subject'])
const props = defineProps({ items: Array })

const subjectName = ref('')
const hoursPerWeek = ref(2)

const canAdd = computed(() => subjectName.value.trim().length > 1 && hoursPerWeek.value > 0)

function submitSubject() {
  if (!canAdd.value) return
  emits('add-subject', {
    name: subjectName.value.trim(),
    hours: Number(hoursPerWeek.value)
  })
  subjectName.value = ''
  hoursPerWeek.value = 2
}

function remove(index) {
  emits('remove-subject', index)
}
</script>

<style scoped>
.subject-card {
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 22px;
  padding: 24px;
  box-shadow: 0 18px 55px rgba(15, 23, 42, 0.04);
}

.subject-header {
  display: flex;
  justify-content: space-between;
  gap: 16px;
  align-items: flex-start;
  margin-bottom: 22px;
}

.subject-header h2 {
  margin: 0;
  font-size: 1.35rem;
}

.subject-header p {
  margin: 8px 0 0;
  color: #475569;
}

.tag {
  background: #eff6ff;
  color: #1d4ed8;
  padding: 10px 14px;
  border-radius: 999px;
  font-size: 0.85rem;
  font-weight: 700;
}

.subject-form label {
  display: block;
  margin-bottom: 16px;
  font-weight: 600;
  color: #334155;
}

.subject-form input {
  margin-top: 10px;
  width: 100%;
  padding: 12px 14px;
  border: 1px solid #cbd5e1;
  border-radius: 14px;
  background: #f8fafc;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
}

button {
  border: none;
  border-radius: 14px;
  padding: 12px 18px;
  font-weight: 700;
  background: #2563eb;
  color: white;
  cursor: pointer;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.subject-list {
  margin-top: 22px;
  display: grid;
  gap: 12px;
}

.subject-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 14px 16px;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  background: #f8fafc;
}

.subject-title {
  font-weight: 700;
  color: #0f172a;
}

.subject-meta {
  color: #64748b;
  margin-top: 4px;
}

.delete-btn {
  background: #f8d7da;
  color: #b91c1c;
  border-radius: 12px;
  padding: 10px 14px;
}
</style>
