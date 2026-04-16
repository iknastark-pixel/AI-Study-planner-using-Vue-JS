<template>
  <div class="app-shell">
    <header>
      <div>
        <h1>AI-Powered Study Planner</h1>
        <p>Create a smart study schedule, track progress, and stay motivated.</p>
      </div>
      <div class="status-chip">Study days left: {{ daysLeft }}</div>
    </header>

    <section class="planner-grid">
      <div class="panel">
        <SubjectEntry :items="subjects" @add-subject="addSubject" @remove-subject="removeSubject" />

        <div class="config-card">
          <label>
            Exam date
            <input type="date" v-model="examDate" />
          </label>
          <label>
            Study focus
            <select v-model="focus">
              <option value="Concept Review">Concept Review</option>
              <option value="Practice Problems">Practice Problems</option>
              <option value="Memory Boost">Memory Boost</option>
              <option value="Revision Plan">Revision Plan</option>
            </select>
          </label>
          <label>
            Progress (% completed)
            <input type="range" min="0" max="100" v-model.number="progress" />
          </label>
          <button class="action-btn" @click="generatePlan" :disabled="subjects.length === 0 || !examDate">
            Generate AI Plan
          </button>
        </div>
      </div>

      <div class="panel">
        <div class="summary-card">
          <h2>Study Summary</h2>
          <p class="summary-copy">{{ summaryText }}</p>
          <div class="pill-list">
            <span class="pill">Subjects: {{ subjects.length }}</span>
            <span class="pill">Total hours/week: {{ totalWeeklyHours }}</span>
            <span class="pill">Focus: {{ focus }}</span>
          </div>
        </div>

        <div v-if="plan.length" class="plan-list">
          <h3>AI Suggested Sessions</h3>
          <PlanCard v-for="session in plan" :key="session.day" :session="session" />
        </div>

        <div class="notes-card">
          <h3>Notes</h3>
          <textarea v-model="notes" placeholder="Write your study reminders here..."></textarea>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { reactive, ref, computed, watch } from 'vue'
import SubjectEntry from './components/SubjectEntry.vue'
import PlanCard from './components/PlanCard.vue'

const STORAGE_KEY = 'ai-study-planner-storage'
const saved = JSON.parse(localStorage.getItem(STORAGE_KEY) || 'null')

const subjects = reactive(saved?.subjects || [])
const examDate = ref(saved?.examDate || '')
const focus = ref(saved?.focus || 'Concept Review')
const notes = ref(saved?.notes || '')
const progress = ref(saved?.progress || 0)
const plan = ref(saved?.plan || [])

const totalWeeklyHours = computed(() => subjects.reduce((sum, subject) => sum + subject.hours, 0))
const daysLeft = computed(() => {
  if (!examDate.value) return 'Set date'
  const diff = Math.ceil((new Date(examDate.value) - new Date()) / (1000 * 60 * 60 * 24))
  return diff > 0 ? `${diff} days` : 'Exam day'
})

const summaryText = computed(() => {
  if (!subjects.length) return 'Add subjects and set your exam date to get your personalized study plan.'
  return `Your AI planner recommends a balanced focus on ${focus.value.toLowerCase()} with ${subjects.length} subjects and ${totalWeeklyHours.value} hours per week.`
})

function addSubject(subject) {
  subjects.push(subject)
}

function removeSubject(index) {
  subjects.splice(index, 1)
}

function generatePlan() {
  if (!examDate.value || subjects.length === 0) return

  const days = Math.max(1, Math.ceil((new Date(examDate.value) - new Date()) / (1000 * 60 * 60 * 24)))
  const sessions = []
  const dailyTarget = Math.max(1, Math.ceil(totalWeeklyHours.value / 7))

  const dayMap = Array.from({ length: Math.min(days, 14) }, (_, i) => ({ day: `Day ${i + 1}`, activities: [], hours: 0 }))

  let subjectQueue = subjects.map(subject => ({ ...subject, remaining: subject.hours * 2 }))

  let currentDay = 0
  while (subjectQueue.some(s => s.remaining > 0)) {
    const day = dayMap[currentDay % dayMap.length]
    const assignment = subjectQueue.find(s => s.remaining > 0)
    if (!assignment) break

    const allocate = Math.min(1.5, assignment.remaining, dailyTarget - day.hours || 1)
    day.activities.push({ name: assignment.name, hours: allocate })
    day.hours += allocate
    assignment.remaining -= allocate
    currentDay += 1
  }

  plan.value = dayMap.filter(day => day.activities.length)
}

watch(
  () => ({ subjects, examDate: examDate.value, focus: focus.value, notes: notes.value, progress: progress.value, plan: plan.value }),
  value => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(value))
  },
  { deep: true }
)
</script>

<style scoped>
:root {
  color-scheme: light;
}

html,
body,
#app {
  min-height: 100%;
  margin: 0;
  font-family: Inter, system-ui, sans-serif;
  background: #f8fafc;
}

.app-shell {
  max-width: 1120px;
  margin: 0 auto;
  padding: 32px 24px;
}

header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: 28px;
}

h1 {
  margin: 0;
  font-size: clamp(2rem, 2.3vw, 2.6rem);
  color: #0f172a;
}

header p {
  margin: 12px 0 0;
  color: #475569;
  max-width: 620px;
}

.status-chip {
  padding: 12px 18px;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 999px;
  color: #334155;
  font-weight: 600;
}

.planner-grid {
  display: grid;
  gap: 24px;
  grid-template-columns: 1.2fr 1fr;
}

.panel {
  display: flex;
  flex-direction: column;
  gap: 22px;
}

.config-card,
.summary-card,
.notes-card {
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 22px;
  padding: 24px;
  box-shadow: 0 18px 55px rgba(15, 23, 42, 0.04);
}

.config-card label,
.notes-card label {
  display: block;
  margin-bottom: 16px;
  font-weight: 600;
  color: #334155;
}

.config-card input,
.config-card select,
.notes-card textarea {
  width: 100%;
  margin-top: 8px;
  padding: 12px 14px;
  border: 1px solid #cbd5e1;
  border-radius: 14px;
  background: #f8fafc;
  color: #0f172a;
  font-size: 1rem;
}

.notes-card textarea {
  min-height: 120px;
  resize: vertical;
}

.action-btn {
  width: 100%;
  margin-top: 8px;
  padding: 14px 18px;
  border: none;
  border-radius: 14px;
  background: #2563eb;
  color: white;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.16s ease, background 0.16s ease;
}

.action-btn:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}

.action-btn:not(:disabled):hover {
  transform: translateY(-1px);
  background: #1d4ed8;
}

.summary-card h2,
.notes-card h3,
.plan-list h3 {
  margin: 0 0 14px;
  font-size: 1.2rem;
  color: #0f172a;
}

.summary-copy {
  margin: 0 0 18px;
  color: #475569;
  line-height: 1.65;
}

.pill-list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.pill {
  background: #eff6ff;
  color: #1d4ed8;
  padding: 10px 14px;
  border-radius: 999px;
  font-size: 0.95rem;
  font-weight: 600;
}

.plan-list {
  display: grid;
  gap: 16px;
}

@media (max-width: 920px) {
  .planner-grid {
    grid-template-columns: 1fr;
  }
}
</style>
