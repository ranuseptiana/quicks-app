<template>
  <div class="task-wrapper">
    <div v-if="mode === 'create'">
      <div class="task-item" @click="toggleCreateDetail">
        <input type="checkbox" v-model="task.completed" @click.stop />

        <input
          v-model="task.title"
          placeholder="Type task title..."
          class="task-title-input"
          ref="titleInput"
          @blur="autoSave"
          @keyup.enter="autoSave"
          @click.stop
        />

        <div class="task-right">
          <div class="task-date-wrapper">
            <span class="task-date">{{ task.date || "Set Date" }}</span>
            <svg
              class="task-arrow"
              :class="{ rotated: isDetailOpen }"
              width="10"
              height="10"
              viewBox="0 0 24 24"
              @click.stop="toggleCreateDetail"
            >
              <path
                d="M6 9L12 15L18 9"
                stroke="currentColor"
                stroke-width="2"
              />
            </svg>
          </div>
          <button class="task-menu-btn" @click.stop="cancelCreate">✕</button>
        </div>
      </div>

      <div v-if="isDetailOpen" class="task-detail" @click.stop>
        <div class="detail-row">
          <div class="detail-icon">
            <i class="bi bi-clock"></i>
          </div>
          <div class="detail-date-box">
            <input
              type="date"
              v-model="task.detailDate"
              class="detail-date-input"
              @change="updateDateFromPicker"
              @click.stop
            />
          </div>
        </div>

        <div class="detail-row note-row">
          <div class="detail-icon edit-icon" :class="{ 'no-note': !task.note }">
            <i class="bi bi-pencil"></i>
          </div>
          <div class="detail-note-content">
            <textarea
              v-model="task.note"
              class="note-edit-input"
              @blur="autoSave"
              @click.stop
              placeholder="No Description"
              rows="2"
            ></textarea>
          </div>
        </div>
      </div>
    </div>

    <template v-else>
      <div class="task-item" @click="toggleTaskDetail(task.id)">
        <input type="checkbox" v-model="task.completed" @click.stop />
        <span :class="{ done: task.completed }" class="task-title">
          {{ task.title }}
        </span>
        <div class="task-right">
          <div class="task-date-wrapper">
            <span class="task-date">{{ task.date }}</span>
            <span v-if="daysLeft !== null" class="reminder">
              {{
                daysLeft < 0
                  ? `${Math.abs(daysLeft)} days overdue`
                  : daysLeft === 0
                    ? "Due today"
                    : `${daysLeft} days left`
              }}
            </span>
            <svg
              class="task-arrow"
              :class="{ rotated: openTaskId === task.id }"
              width="10"
              height="10"
              viewBox="0 0 24 24"
              @click.stop="toggleTaskDetail(task.id)"
            >
              <path
                d="M6 9L12 15L18 9"
                stroke="currentColor"
                stroke-width="2"
              />
            </svg>
          </div>
          <div class="task-menu-wrapper">
            <button
              class="task-menu-btn"
              @click.stop="showDeleteMenu(task.id, $event)"
            >
              ⋮
            </button>
            <div
              v-if="taskToDelete === task.id"
              class="delete-popup"
              @click.stop
            >
              <div class="delete-popup-buttons">
                <button @click="confirmDeleteTask(task.id)" class="delete-btn">
                  Delete
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div v-if="openTaskId === task.id" class="task-detail">
        <div class="detail-row">
          <div class="detail-icon">
            <i class="bi bi-clock"></i>
          </div>
          <div class="detail-date-box">
            <span class="detail-date-text">{{
              task.detailDate || task.date
            }}</span>
            <input
              type="text"
              class="date-picker-hidden"
              :ref="(el) => setDatePickerRef(el, task.id, task.detailDate)"
            />
            <i
              class="bi bi-calendar date-calendar-icon"
              @click.stop="openDatePicker(task.id)"
            ></i>
          </div>
        </div>

        <div class="detail-row note-row">
          <div class="detail-icon edit-icon" :class="{ 'no-note': !task.note }">
            <i class="bi bi-pencil"></i>
          </div>
          <div class="detail-note-content">
            <textarea
              v-if="editingNoteId === task.id"
              v-model="editingNoteText"
              class="note-edit-input"
              @blur="saveNote(task.id)"
              @keyup.escape="cancelEditNote"
              rows="2"
            ></textarea>
            <span
              v-else
              class="detail-value editable-note"
              @click="startEditNote(task.id, task.note)"
            >
              {{ task.note || "No Description" }}
            </span>
          </div>
        </div>
      </div>
    </template>
  </div>
</template>

<script setup>
import { ref, nextTick, watch, computed } from "vue";
import flatpickr from "flatpickr";
import "flatpickr/dist/flatpickr.min.css";

const props = defineProps({
  task: Object,
  mode: {
    type: String,
    default: "view",
  },
});

const emit = defineEmits(["delete", "update", "save"]);

// Create mode state
const titleInput = ref(null);
const isSaving = ref(false);
const isDetailOpen = ref(false);
// View mode state
const openTaskId = ref(null);
const editingNoteId = ref(null);
const editingNoteText = ref("");
const taskToDelete = ref(null);
const datePickers = {};

watch(
  () => props.mode,
  async (newMode) => {
    if (newMode === "create") {
      await nextTick();
      titleInput.value?.focus();
    }
  },
);

const toggleCreateDetail = () => {
  isDetailOpen.value = !isDetailOpen.value;
};

const updateDateFromPicker = () => {
  if (props.task.detailDate) {
    const [year, month, day] = props.task.detailDate.split("-");
    props.task.date = `${day}/${month}/${year}`;
  }
  autoSave();
};

const autoSave = () => {
  if (isSaving.value) return;

  if (props.task.title && props.task.title.trim() !== "") {
    isSaving.value = true;
    emit("save", { ...props.task });
    isSaving.value = false;
  }
};

const cancelCreate = () => {
  emit("save", null);
};

const toggleTaskDetail = (taskId) => {
  openTaskId.value = openTaskId.value === taskId ? null : taskId;
};

const showDeleteMenu = (taskId, event) => {
  event.stopPropagation();
  taskToDelete.value = taskToDelete.value === taskId ? null : taskId;
};

const confirmDeleteTask = (taskId) => {
  emit("delete", taskId);
  taskToDelete.value = null;
};

const cancelDelete = () => {
  taskToDelete.value = null;
};

const startEditNote = async (taskId, currentNote) => {
  editingNoteId.value = taskId;
  editingNoteText.value = currentNote || "";
  await nextTick();
  document.querySelector(".note-edit-input")?.focus();
};

const saveNote = (taskId) => {
  emit("update", { id: taskId, field: "note", value: editingNoteText.value });
  editingNoteId.value = null;
  editingNoteText.value = "";
};

const cancelEditNote = () => {
  editingNoteId.value = null;
};

const openDatePicker = (taskId) => {
  datePickers[taskId]?.open();
};

const setDatePickerRef = (el, taskId, currentDate) => {
  if (!el || datePickers[taskId]) return;

  datePickers[taskId] = flatpickr(el, {
    dateFormat: "d/m/Y",
    defaultDate: currentDate,
    onChange: (_, dateStr) => {
      emit("update", { id: taskId, field: "date", value: dateStr });
    },
  });
};

const daysLeft = computed(() => {
  if (!props.task.detailDate) return null;
  const today = new Date();
  today.setHours(0, 0, 0, 0);
  const due = new Date(props.task.detailDate);
  due.setHours(0, 0, 0, 0);
  const diff = Math.ceil((due - today) / (1000 * 60 * 60 * 24));
  return diff;
});
</script>

<style scoped>
.detail-date-input {
  width: 100%;
  padding: 5px;
  border: none;
  font-size: 12px;
  background: white;
}

.task-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border-bottom: 1px solid #e9ecef;
  cursor: pointer;
}

.task-item:hover {
  background: #f8f9fa;
  border-radius: 8px;
}

.task-item input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
  flex-shrink: 0;
  accent-color: #adb5bd;
}

.task-title {
  flex: 1;
  font-size: 14px;
  color: #333;
  font-weight: 600;
}

.task-title.done {
  font-weight: 300;
  text-decoration: line-through;
  color: #adb5bd;
}

.task-title-input {
  flex: 1;
  font-size: 14px;
  font-weight: 600;
  color: #333;
  border: none;
  outline: none;
  background: transparent;
  padding: 0;
}

.task-title-input::placeholder {
  color: #adb5bd;
  font-weight: 400;
}

.task-right {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-shrink: 0;
}

.task-date-wrapper {
  display: flex;
  align-items: center;
  gap: 6px;
}

.task-date {
  font-size: 11px;
  color: #adb5bd;
  white-space: nowrap;
}

.task-arrow {
  font-size: 10px;
  color: #adb5bd;
  transition: transform 0.2s ease;
  cursor: pointer;
}

.task-arrow.rotated {
  transform: rotate(180deg);
}

.task-menu-btn {
  background: none;
  border: none;
  font-size: 18px;
  color: #adb5bd;
  cursor: pointer;
  padding: 0 4px;
  opacity: 0;
  transition: opacity 0.2s;
}

.task-item:hover .task-menu-btn {
  opacity: 1;
}

.task-detail {
  padding: 12px 12px 12px 40px;
  animation: slideDown 0.3s ease;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.detail-row {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
}

.detail-icon {
  width: 32px;
  font-size: 16px;
  color: #2f80ed;
  text-align: center;
  flex-shrink: 0;
}

.detail-date-box {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: white;
  border: 1px solid #4f4f4f;
  border-radius: 8px;
  padding: 8px 12px;
  flex: 1;
  max-width: 180px;
}

.detail-date-text {
  font-size: 12px;
  color: #4f4f4f;
}

.date-calendar-icon {
  font-size: 14px;
  color: #434343;
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
}

.edit-icon {
  width: 32px;
  font-size: 16px;
  text-align: center;
  flex-shrink: 0;
}

.edit-icon.no-note {
  color: #adb5bd;
}

.detail-note-content {
  flex: 1;
}

.note-edit-input {
  width: 100%;
  padding: 8px;
  border: 1px solid #2f80ed;
  border-radius: 6px;
  font-size: 12px;
  font-family: inherit;
  resize: vertical;
  background: white;
  outline: none;
}

.date-picker-hidden {
  position: absolute;
  opacity: 0;
  pointer-events: none;
  width: 0;
  height: 0;
}

.task-menu-wrapper {
  position: relative;
}

.delete-popup {
  position: absolute;
  top: 100%;
  right: 0;
  margin-top: 8px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  z-index: 1000;
  min-width: 140px;
  overflow: hidden;
}

.delete-btn {
  color: #eb5757;
  border: none;
  background: none;
  padding: 1rem;
}

.delete-btn:hover {
  font-weight: 600;
}

.reminder {
  font-size: 10px;
  margin-left: 6px;
  padding: 2px 6px;
  color: #eb5757;
}
</style>
