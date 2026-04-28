<template>
  <div class="p-4">
    <div class="task-header">
      <div class="task-dropdown">
        <button class="task-btn my-task-btn" @click="toggleDropdown">
          My Tasks
          <span class="dropdown-arrow" :class="{ rotated: showDropdown }">▼</span>
        </button>
        <div v-if="showDropdown" class="dropdown-menu">
          <button class="dropdown-item" @click="selectCategory('personal')">
            Personal Errands
          </button>
          <button class="dropdown-item" @click="selectCategory('urgent')">
            Urgent Todo
          </button>
        </div>
      </div>
      <button class="task-btn new-task-btn" @click="makeNewTask">
        New Tasks
      </button>
    </div>

    <div class="task-list">
      <!-- General Tasks -->
      <div v-if="!selectedCategory" class="category-section">
        <TaskItem
          v-for="task in generalTasks"
          :key="'g-' + task.id"
          :task="task"
          mode="view"
          @delete="handleDeleteGeneralTask"
          @update="handleUpdateTask"
        />
      </div>

      <!-- Personal Tasks -->
      <div v-if="selectedCategory === 'personal'" class="category-section">
        <h4 class="category-title">Personal Errands</h4>
        <TaskItem
          v-for="task in personalTasks"
          :key="'p-' + task.id"
          :task="task"
          mode="view"
          @delete="handleDeletePersonalTask"
          @update="handleUpdatePersonalTask"
        />
      </div>

      <!-- Urgent Tasks -->
      <div v-if="selectedCategory === 'urgent'" class="category-section">
        <h4 class="category-title">Urgent Todo</h4>
        <TaskItem
          v-for="task in urgentTasks"
          :key="'u-' + task.id"
          :task="task"
          mode="view"
          @delete="handleDeleteUrgentTask"
          @update="handleUpdateUrgentTask"
        />
      </div>

      <!-- New task -->
      <TaskItem
        v-if="isCreatingNewTask"
        :task="createNewTask"
        mode="create"
        @save="saveNewTask"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from "vue";
import flatpickr from "flatpickr";
import "flatpickr/dist/flatpickr.min.css";
import TaskItem from "./TaskItem.vue";

// State variables
const showDropdown = ref(false);
const selectedCategory = ref(null);
const isLoading = ref(false);
const fetchError = ref(null);

const editingNoteId = ref(null);
const editingNoteText = ref("");
const taskToDelete = ref(null);
const openTaskId = ref(null);
const newTasksList = ref([]);

// Flatpickr refs for new task form
const datePickers = {};
const newTaskDateRef = ref(null);
const showNewTaskForm = ref(false);
const newTaskTitle = ref("");
const newTaskNote = ref("");
const newTaskDate = ref("");

// Handlers for task updates and deletions
const handleDeleteGeneralTask = (id) => {
  generalTasks.value = generalTasks.value.filter((t) => t.id !== id);
};

const handleUpdateTask = ({ id, field, value }) => {
  const task = generalTasks.value.find(t => t.id === id);
  if (task) {
    if (field === 'note') task.note = value;
    if (field === 'date') {
      task.detailDate = value;
      task.date = value;
    }
  }
};

const handleDeletePersonalTask = (id) => {
  personalTasks.value = personalTasks.value.filter((t) => t.id !== id);
};

const handleUpdatePersonalTask = ({ id, field, value }) => {
  const task = personalTasks.value.find((t) => t.id === id);
  if (task) {
    if (field === "note") {
      task.note = value;
    } else if (field === "date") {
      task.detailDate = value;
      task.date = value;
    }
  }
};

const handleDeleteUrgentTask = (id) => {
  urgentTasks.value = urgentTasks.value.filter((t) => t.id !== id);
};

const handleUpdateUrgentTask = ({ id, field, value }) => {
  const task = urgentTasks.value.find((t) => t.id === id);
  if (task) {
    if (field === "note") {
      task.note = value;
    } else if (field === "date") {
      task.detailDate = value;
      task.date = value;
    }
  }
};

const isCreatingNewTask = ref(false);

const createNewTask = ref({
  id: null,
  title: "",
  completed: false,
  date: "",
  detailDate: "",
  note: "",
  isNew: true, 
});

const makeNewTask = () => {
  if (isCreatingNewTask.value) {
    isCreatingNewTask.value = false;
    createNewTask.value = { title: "" };
    return;
  }

  isCreatingNewTask.value = true;
  const now = new Date();
  const formattedDate = now.toISOString().split("T")[0];
  const displayDate = now.toLocaleDateString("en-GB", {
    day: "2-digit",
    month: "2-digit",
    year: "numeric",
  });

  createNewTask.value = {
    id: `temp-${Date.now()}`,
    title: "",
    completed: false,
    date: "",
    detailDate: "",
    note: "",
    isNew: true,
  };
};

const saveNewTask = (newTask) => {
  if (!newTask) {
  isCreatingNewTask.value = false;
  return;
}

  if (!newTask.title || newTask.title.trim() === "") {
    isCreatingNewTask.value = false;
    return;
  }
  
  generalTasks.value.push({
    id: Date.now(),
    title: newTask.title,
    completed: newTask.completed || false,
    date: newTask.date || "",
    detailDate: newTask.detailDate || "",
    note: newTask.note || ""
  });
  
  isCreatingNewTask.value = false;
  createNewTask.value = { title: "" };
};

const cancelCreateNewTask = () => {
  isCreatingNewTask.value = false;
  createNewTask.value = { title: "" };
};

// API functions
const fetchTodos = async () => {
  isLoading.value = true;
  fetchError.value = null;

  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/todos?_limit=10",
    );

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    const data = await response.json();

    generalTasks.value = data.map((todo) => ({
      id: todo.id,
      title: todo.title,
      completed: todo.completed,
      date: new Date().toLocaleDateString("en-GB", {
        day: "2-digit",
        month: "2-digit",
        year: "numeric",
      }),
      note: todo.title,
      detailDate: new Date().toISOString().split("T")[0],
    }));
  } catch (err) {
    console.error("Failed to fetch todos:", err);
    fetchError.value = err.message;
  } finally {
    isLoading.value = false;
  }
};

const addNewTaskToAPI = async (taskData) => {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/todos", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        title: taskData.title,
        completed: false,
        userId: 1,
      }),
    });

    const newTodo = await response.json();

    return {
      id: newTodo.id,
      title: taskData.title,
      completed: false,
      date: taskData.displayDate,
      note: taskData.note || "",
      detailDate: taskData.formattedDate,
    };
  } catch (err) {
    console.error("POST failed:", err);
    return null;
  }
};
// End of API functions

// Dummy data for Personal and Urgent categories
const generalTasks = ref([
  {
    id: 1,
    title: "Close off Case #012920 - RODRIGUES, Amiguel",
    completed: false,
    date: "12/06/2021",
    note: "Closing off this case since this application has been cancelled. No one really understand how this case could possibly be cancelled. The options and the documents within this document were totally a guaranteed for a success!",
    detailDate: "12/06/2021",
  },
  {
    id: 2,
    title: "Cross-reference with Jeanne for Case #192813",
    completed: false,
    date: "12/06/2021",
    note: "",
    detailDate: "12/06/2021",
  },
  {
    id: 3,
    title:
      "Set up documentation report for several Cases: Case 145443, Case 192829, and Case 182203",
    completed: false,
    date: "14/06/2021",
    note: "All Cases must include all payment transactions, all documents and forms filled. All conversations in comments and messages in channels and emails should be provided as well in.",
    detailDate: "14/06/2021",
  },
  {
    id: 4,
    title: "Set up appointment with Dr Blake",
    completed: false,
    date: "22/06/2021",
    note: "",
    detailDate: "22/06/2021",
  },
  {
    id: 5,
    title: "Contact Mr Caleb - video conference?",
    completed: true,
    date: "03/06/2021",
    note: "Completed",
    detailDate: "03/06/2021",
  },
  {
    id: 6,
    title: "Assign 3 homework to client A",
    completed: true,
    date: "02/06/2021",
    note: "Homework sent",
    detailDate: "02/06/2021",
  },
  {
    id: 7,
    title: "Check and Revise Homework from Andre Gonzales ",
    completed: true,
    date: "11/06/2021",
    note: "Homeworks needed to be checked are as follows : Client Profile Questionnaire, Passport Requirements and Images, Personal Documents.",
    detailDate: "11/06/2021",
  },
  {
    id: 8,
    title: "Contact Andrew for Online Meeting and Conference",
    completed: true,
    date: "03/06/2021",
    note: "Completed",
    detailDate: "03/06/2021",
  },
]);

const personalTasks = ref([
  {
    id: 1,
    title: "Contact Dr Ray for an appointment",
    completed: false,
    date: "15/06/2021",
    note: "",
    detailDate: "15/06/2021",
  },
]);

const urgentTasks = ref([
  {
    id: 1,
    title: "Meeting with client at 4pm",
    completed: false,
    date: "Today",
    note: "Must do today",
    detailDate: "15/06/2021",
  },
]);
// End of dummy data

const openDatePicker = (taskId) => {
  const instance = datePickers[taskId];
  if (instance) {
    instance.open();
  }
};

// Initialize flatpickr for date inputs
const setDatePickerRef = (el, taskId, currentDate) => {
  if (!el) return;
  if (datePickers[taskId]) return;

  datePickers[taskId] = flatpickr(el, {
    dateFormat: "d/m/Y",
    defaultDate: parseDate(currentDate),
    onChange: (_, dateStr) => {
      updateTaskDate(taskId, dateStr);
    },
  });
};

const parseDate = (dateStr) => {
  if (!dateStr) return null;

  if (dateStr === "Today") return new Date();

  if (dateStr.includes("/")) {
    const [day, month, year] = dateStr.split("/");
    return new Date(`${year}-${month}-${day}`);
  }

  return new Date(dateStr);
};
// End of flatpickr initialization

const selectCategory = (category) => {
  selectedCategory.value = category;
  showDropdown.value = false;
};

// Functions for updating task date
const updateTaskDate = (taskId, newDateStr) => {
  const updateDate = (task) => {
    if (task.id === taskId) {
      task.detailDate = newDateStr;
      task.date = newDateStr;
      return true;
    }
    return false;
  };

  let found = generalTasks.value.some(updateDate);
  if (!found) found = personalTasks.value.some(updateDate);
  if (!found) found = urgentTasks.value.some(updateDate);
  if (!found) newTasksList.value.some(updateDate);
};

const handleClickOutside = (event) => {
  if (!event.target.closest(".task-dropdown")) {
    showDropdown.value = false;
  }
  if (!event.target.closest(".task-menu-wrapper")) {
    taskToDelete.value = null;
  }
};

const toggleTaskDetail = (taskId) => {
  openTaskId.value = openTaskId.value === taskId ? null : taskId;
};

const toggleDropdown = () => {
  showDropdown.value = !showDropdown.value;
};

onMounted(() => {
  document.addEventListener("click", handleClickOutside);
  fetchTodos();
});

onBeforeUnmount(() => {
  document.removeEventListener("click", handleClickOutside);
});
</script>

<style scoped>
.task-header {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  border-bottom: 1px solid #e9ecef;
  padding-bottom: 12px;
  position: relative;
}

.task-btn {
  padding: 8px 20px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.2s;
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.my-task-btn {
  background: transparent;
  color: #2f80ed;
  border: 1px solid #2f80ed;
}

.new-task-btn {
  background: #2f80ed;
  color: white;
  border: 1px solid #2f80ed;
}

.task-btn:hover {
  opacity: 0.8;
}

.dropdown-arrow {
  font-size: 10px;
  transition: transform 0.2s ease;
  display: inline-block;
}

.dropdown-arrow.rotated {
  transform: rotate(180deg);
}

.task-dropdown {
  position: relative;
  z-index: 1000;
}

.dropdown-menu {
  position: absolute;
  top: 100%;
  left: 0;
  margin-top: 8px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  min-width: 160px;
  z-index: 9999;
  overflow: visible;
  display: block;
}

.dropdown-item {
  display: block;
  width: 100%;
  padding: 10px 16px;
  border: none;
  background: white;
  text-align: left;
  cursor: pointer;
  font-size: 13px;
  color: #333;
  transition: background 0.2s;
}

.dropdown-item:hover {
  background: #f0f7ff;
  color: #2f80ed;
}

.category-title {
  font-size: 13px;
  font-weight: 600;
  color: #2f80ed;
  margin-bottom: 12px;
  padding-bottom: 4px;
  border-bottom: 1px solid #e9ecef;
}

/* .category-section {
  margin-bottom: 24px;
} */

.task-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.task-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border-bottom: 1px solid #e9ecef;
  transition: box-shadow 0.2s;
  cursor: pointer;
}

.task-item:hover {
  background: #f8f9fa;
  border-radius: 8px;
}

.task-item input {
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
  display: inline-block;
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
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.2s;
}

.task-item:hover .task-menu-btn {
  opacity: 1;
}

.task-menu-btn:hover {
  color: #2f80ed;
}

.task-detail {
  padding: 12px 12px 12px 40px;
  background: none;
  border-radius: 8px;
  margin-top: 4px;
  margin-bottom: 8px;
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

.new-task-title-input {
  flex: 1;
  border: none;
  outline: none;
  font-size: 14px;
  font-weight: 600;
  background: transparent;
  color: #333;
}

.new-task-title-input::placeholder {
  color: #adb5bd;
}

.detail-row {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
}

.detail-row:last-child {
  margin-bottom: 0;
}

.detail-icon {
  width: 32px;
  font-size: 16px;
  color: #2f80ed;
  text-align: center;
  flex-shrink: 0;
}

.edit-icon {
  width: 32px;
  font-size: 16px;
  text-align: center;
  flex-shrink: 0;
  transition: color 0.2s ease;
}

.edit-icon.has-note {
  color: #2f80ed;
}

.edit-icon.no-note {
  color: #adb5bd;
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
  color: #333;
}

.detail-note-content {
  flex: 1;
}

.editable-note {
  cursor: pointer;
  transition: background 0.2s;
  padding: 4px 8px;
  border-radius: 4px;
  margin: -4px -8px;
  display: inline-block;
}

.editable-note:hover {
  background: #e9ecef;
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

.note-edit-input:focus {
  border-color: #2f80ed;
  box-shadow: 0 0 0 2px rgba(47, 128, 237, 0.1);
}

.date-picker-input {
  border: none;
  background: transparent;
  font-size: 10px;
  color: #333;
  padding: 0;
  margin: 0;
  outline: none;
  font-family: inherit;
  width: 80px;
}

.date-picker-input::-webkit-calendar-picker-indicator {
  display: none;
}

.date-picker-hidden {
  position: absolute;
  opacity: 0;
  pointer-events: none;
  width: 0;
  height: 0;
}

.flatpickr-calendar {
  font-size: 12px !important;
  width: 260px !important;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1) !important;
  border-radius: 8px !important;
}

.date-calendar-icon {
  font-size: 14px;
  color: #434343;
  cursor: pointer;
  transition: color 0.2s;
  padding: 4px;
  border-radius: 4px;
}

.date-calendar-icon:hover {
  color: #2f80ed;
  background: #f0f7ff;
}

.date-calendar-icon.calendar-active {
  color: #2f80ed;
  background: #e9ecef;
}

.detail-row:last-child {
  margin-bottom: 0;
}

.detail-label {
  font-size: 12px;
  font-weight: 600;
  color: #2f80ed;
  width: 45px;
}

.detail-value {
  font-size: 12px;
  color: #555;
  flex: 1;
}

.new-task-form {
  padding: 12px;
  animation: slideDown 0.3s ease;
}

.close-form-btn {
  border: none;
  background: none;
  font-size: 16px;
  cursor: pointer;
  color: #999;
}

.close-form-btn:hover {
  color: #2f80ed;
}

.form-input-clean {
  flex: 1;
  border: none;
  border-bottom: 1px solid #e9ecef;
  outline: none;
  font-size: 14px;
  padding: 6px 0;
  background: transparent;
}

.form-input-clean:focus {
  border-color: #2f80ed;
}

.form-textarea-clean {
  width: 100%;
  border: none;
  border-bottom: 1px solid #e9ecef;
  outline: none;
  font-size: 13px;
  resize: none;
  background: transparent;
  padding: 6px 0;
}

.form-textarea-clean:focus {
  border-color: #2f80ed;
}

.form-date-clean {
  border: 1px solid #4f4f4f;
  border-radius: 8px;
  padding: 6px 10px;
  font-size: 12px;
}

.add-btn {
  padding: 8px 20px;
  background: #2f80ed;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 13px;
  color: white;
}

.add-btn:hover {
  background: #1e6bc7;
}

.cancel-btn {
  padding: 8px 16px;
  background: transparent;
  border: 1px solid #e9ecef;
  border-radius: 6px;
  cursor: pointer;
  font-size: 13px;
  color: #666;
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

.note-edit-input:focus {
  border-color: #2f80ed;
  box-shadow: 0 0 0 2px rgba(47, 128, 237, 0.1);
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
  animation: fadeIn 0.15s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: scale(0.95);
  }

  to {
    opacity: 1;
    transform: scale(1);
  }
}

.delete-popup-content {
  padding: 12px;
}

.delete-popup-content p {
  margin: 0 0 12px 0;
  font-size: 13px;
  color: #333;
}

.delete-popup-buttons {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
}

.cancel-delete-btn {
  padding: 6px 12px;
  background: transparent;
  border: 1px solid #e9ecef;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
}

.confirm-delete-btn {
  padding: 6px 12px;
  background: #ff4444;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  color: white;
}

.confirm-delete-btn:hover {
  background: #cc0000;
}
</style>
