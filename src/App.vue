<template>
  <div>
    <div class="navbar-wrapper">
      <nav class="navbar border-bottom border-body" bg-body-tertiary>
        <div class="container-fluid">
          <form class="d-inline-flex p-2" role="search">
            <i class="search-icon bi bi-search"></i>
          </form>
        </div>
      </nav>
    </div>

    <div class="fab-container">
      <button 
        class="fab-main"
        :class="{ 'fab-shadow': activeItem !== null }"
        @click="toggleMenu"
      >
        <svg width="35" height="35" viewBox="0 0 24 24" fill="none">
          <path d="M13 2L4 14H12L11 22L20 10H12L13 2Z" fill="white" stroke="white" stroke-width="0"/>
        </svg>
      </button>

      <button 
        class="fab-item fab-item-message"
        :class="{
          'menu-hidden': !isMenuOpen && activeItem === null,
          'menu-visible': isMenuOpen && activeItem === null,
          'message-at-fab': activeItem === 'message',
          'message-at-side': activeItem === 'todo',
          'active-menu': activeItem === 'message'
        }"
        @click="selectMessage"
      >
        <svg width="23" height="23" viewBox="0 0 23 23" fill="none">
          <path fill-rule="evenodd" clip-rule="evenodd" 
          d="M15.5556 0H1.11111C0.5 0 0 0.5 0 1.11111V16.6667L4.44444 12.2222H15.5556C16.1667 12.2222 
          16.6667 11.7222 16.6667 11.1111V1.11111C16.6667 0.5 16.1667 0 15.5556 0ZM14.4445 2.22214V9.99992H3.52223L2.86668 
          10.6555L2.22223 11.2999V2.22214H14.4445ZM18.8889 4.44446H21.1111C21.7222 4.44446 22.2222 4.94446 22.2222 
          5.55558V22.2222L17.7778 17.7778H5.55555C4.94444 17.7778 4.44444 17.2778 4.44444 16.6667V14.4445H18.8889V4.44446Z" 
          fill="#8885FF"/>
        </svg>
      </button>

      <button 
        class="fab-item fab-item-todo"
        :class="{
          'menu-hidden': !isMenuOpen && activeItem === null,
          'menu-visible': isMenuOpen && activeItem === null,
          'todo-at-fab': activeItem === 'todo',
          'todo-at-side': activeItem === 'message',
          'active-menu': activeItem === 'todo'
        }"
        @click="selectTodo"
      >
        <svg width="25" height="19" viewBox="0 0 25 19" fill="none">
          <path fill-rule="evenodd" clip-rule="evenodd" 
            d="M2.22222 0H22.2222C23.4444 0 24.4444 1 24.4444 2.22222V16.6667C24.4444 17.8889 
            23.4444 18.8889 22.2222 18.8889H2.22222C1 18.8889 0 17.8889 0 16.6667V2.22222C0 1 1 0 2.22222 
            0ZM2.22222 2.22222V16.6667H11.1111V2.22222H2.22222ZM22.2222 16.6667H13.3333V2.22222H22.2222V16.6667ZM21.1111 
            6.11111H14.4444V7.77778H21.1111V6.11111ZM14.4444 8.88889H21.1111V10.5556H14.4444V8.88889ZM21.1111 11.6667H14.4444V13.3333H21.1111V11.6667Z" 
            fill="#F8B76B"/>
        </svg>
      </button>

      <div v-if="showMessaging" class="modal-overlay" @click="closeMessaging">
        <div class="modal-popover modal-popover-message" @click.stop>
          <div class="modal-popover-content">
            <div v-if="isLoadingMessages" class="loading-container">
              <div class="loading-spinner">
                <span></span>
                <span></span>
                <span></span>
              </div>
              <p class="loading-text">Loading chats...</p>
            </div>
            <Messages v-else />
          </div>
        </div>
      </div>

      <div v-if="showTodo" class="modal-overlay" @click="closeTodo">
        <div class="modal-popover modal-popover-todo" @click.stop>
          <div class="modal-popover-content">
            <div v-if="isLoadingToDo" class="loading-container">
              <div class="loading-spinner"></div>
              <p class="loading-text">Loading Task List...</p>
            </div>
            <ToDo v-else />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Messages from './components/Messages.vue' 
import ToDo from './components/ToDo.vue' 

const isMenuOpen = ref(false)
const showMessaging = ref(false)
const showTodo = ref(false)
const activeItem = ref(null)
const isLoadingMessages = ref(false);
const isLoadingToDo = ref(false);

const toggleMenu = () => {
  if (activeItem.value === null) {
    isMenuOpen.value = !isMenuOpen.value
  }
}

const selectMessage = async () => {
  if (activeItem.value === null && isMenuOpen.value) {
    activeItem.value = 'message'
    isMenuOpen.value = false
  }

  showMessaging.value = true
  isLoadingMessages.value = true

  try {
    await new Promise(resolve => setTimeout(resolve, 1500))
  } finally {
    isLoadingMessages.value = false
  }
}

const selectTodo = async () => {
  if (activeItem.value === null && isMenuOpen.value) {
    activeItem.value = 'todo'
    isMenuOpen.value = false
  }

  showTodo.value = true
  isLoadingToDo.value = true

  try {
    await new Promise(resolve => setTimeout(resolve, 1500))
  } finally {
    isLoadingToDo.value = false
  }
}

const closeMessaging = () => {
  showMessaging.value = false
  activeItem.value = null
  isMenuOpen.value = false
}

const closeTodo = () => {
  showTodo.value = false
  activeItem.value = null
  isMenuOpen.value = false
}
</script>

<style scoped>
.search-icon {
  font-size: 20px;
  color: #6c757d;
  cursor: pointer;
}

.search-icon:hover {
  color: #2F80ED;
}

.fab-container {
  position: fixed;
  bottom: 24px;
  right: 24px;
  width: 56px;
  height: 56px;
  z-index: 100;
}

.fab-main {
  position: absolute;
  bottom: 0;
  right: 0;
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: #2F80ED;  
  border: none;
  cursor: pointer;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s cubic-bezier(0.34, 1.2, 0.64, 1);
  z-index: 3;
}

.fab-main:hover {
  transform: scale(1.05);
}

.fab-main:focus {
  outline: none;
}

.fab-main.fab-shadow {
  transform: scale(0.7) rotate(-45deg);
  opacity: 0.3;
  box-shadow: none;
}

.fab-item {
  position: absolute;
  bottom: 0;
  right: 0;
  width: 56px;
  height: 56px;
  border-radius: 50%;
  border: none;
  cursor: pointer;
  box-shadow: 0px 4px 4px rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s cubic-bezier(0.34, 1.2, 0.64, 1);
  pointer-events: auto;
}

.fab-item.menu-hidden {
  opacity: 0;
  transform: translateX(0);
  pointer-events: none;
}

.fab-item.menu-visible {
  opacity: 1;
  pointer-events: auto;
}

.fab-item-message.menu-visible {
  transform: translateX(-70px);
}

.fab-item-todo.menu-visible {
  transform: translateX(-140px);
}

.fab-item-message.message-at-fab {
  transform: translateX(0);
  opacity: 1;
  pointer-events: auto;
  z-index: 4;
}

.fab-item-todo.todo-at-side {
  transform: translateX(-76px);
  opacity: 1;
  pointer-events: auto;
}

.fab-item-todo.todo-at-fab {
  transform: translateX(0);
  opacity: 1;
  pointer-events: auto;
  z-index: 4;
}

.fab-item-message.message-at-side {
  transform: translateX(-76px);
  opacity: 1;
  pointer-events: auto;
}

.fab-item-message.active-menu {
  background: #8885FF !important;
}

.fab-item-message.active-menu svg path {
  fill: white !important;
}

.fab-item-todo.active-menu {
  background: #F8B76B !important;
}

.fab-item-todo.active-menu svg path {
  fill: white !important;
}

.fab-item-message {
  background: #F2F2F2;
}

.fab-item-todo {
  background: #F2F2F2;
}

.modal-popover {
  position: absolute;
  bottom: 70px;
  right: 0;
  width: 600px;
  max-width: 85vw;
  background: white;
  border-radius: 16px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
  z-index: 105;
  opacity: 0;
  transform: scale(0.9);
  animation: popoverFadeIn 0.2s ease forwards;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: transparent; 
  z-index: 104;
}

.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  gap: 16px;
  min-height: 300px;
}

.loading-spinner {
  width: 40px;
  height: 40px;
  border: 3px solid #e9ecef;
  border-top-color: #2F80ED;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.loading-text {
  font-size: 14px;
  color: #6c757d;
  margin: 0;
}

@keyframes popoverFadeIn {
  from {
    opacity: 0;
    transform: scale(0.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.modal-popover-message {
  bottom: 90px;
  right: 10px;
}

.modal-popover-todo {
  bottom: 70px;
  right: 10px;
}

.modal-popover-content {
  padding: 0;
  max-height: 80vh;
  overflow-y: auto;
  position: relative;
}

.modal-close {
  position: absolute;
  top: 12px;
  right: 12px;
  background: none;
  border: none;
  font-size: 18px;
  cursor: pointer;
  color: #999;
  z-index: 10;
}

.todo-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: 16px;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px;
  border: 1px solid #e9ecef;
  border-radius: 8px;
}

.todo-item input {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.todo-item span {
  flex: 1;
}

.todo-item span.done {
  text-decoration: line-through;
  color: #adb5bd;
}
</style>