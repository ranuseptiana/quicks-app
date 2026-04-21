<template>
  <div class="p-4">
    <div v-if="!showChatDetail">
      <div class="search-wrapper">
        <div class="search-box">
          <input type="text" placeholder="Search" class="search-input" />
          <i class="bi bi-search search-icon-inline"></i>
        </div>
      </div>

      <div class="message-list">
        <div
          v-for="msg in messages"
          :key="msg.id"
          class="message-item"
          :class="{ 'unread-message': msg.unread }"
          @click="openChatDetail(msg)"
        >
          <div
            class="profile-photo"
            :class="{ 'group-photo': msg.type === 'group' }"
          >
            <div v-if="msg.type === 'group'" class="group-avatars">
              <div class="avatar-back"><i class="bi bi-person"></i></div>
              <div class="avatar-front"><i class="bi bi-person"></i></div>
            </div>
            <div v-else class="personal-avatar">
              <i class="bi bi-person"></i>
            </div>
          </div>

          <div class="message-content">
            <div v-if="msg.type === 'group'" class="message-header">
              <div class="title-time">
                <span class="title" :class="{ 'unread-message': msg.unread }">{{
                  msg.title
                }}</span>
                <div class="timestamp-wrapper">
                  <span
                    class="timestamp"
                    :class="{ 'unread-text': msg.unread }"
                    >{{ msg.timestamp }}</span
                  >
                  <span v-if="msg.unread" class="unread-dot"></span>
                </div>
              </div>
              <span
                class="sender-name"
                :class="{ 'unread-text': msg.unread }"
                >{{ msg.sender }}</span
              >
              <span
                class="message-preview"
                :class="{ 'unread-text': msg.unread }"
                >{{ msg.preview }}</span
              >
            </div>

            <div v-else class="message-header">
              <div class="sender-time">
                <span
                  class="sender-name-large"
                  :class="{ 'unread-text': msg.unread }"
                  >{{ msg.sender }}</span
                >
                <div class="timestamp-wrapper">
                  <span
                    class="timestamp"
                    :class="{ 'unread-text': msg.unread }"
                    >{{ msg.timestamp }}</span
                  >
                  <span v-if="msg.unread" class="unread-dot"></span>
                </div>
              </div>
              <div
                class="message-preview-full"
                :class="{ 'unread-text': msg.unread }"
              >
                {{ msg.preview }}
              </div>
            </div>
          </div>
        </div>
        <hr
          v-for="msg in messages"
          :key="'hr' + msg.id"
          class="message-divider"
        />
      </div>
    </div>

    <div v-else class="chat-detail">
      <div class="chat-header">
        <button class="back-btn" @click="goBack">
          <i class="bi bi-arrow-left"></i>
        </button>
        <div class="chat-header-text">
          <h3>
            {{
              selectedChat?.type === "group"
                ? selectedChat?.title
                : selectedChat?.sender
            }}
          </h3>
          <span class="chat-subtitle">
            {{
              selectedChat?.type === "group"
                ? selectedChat?.participants
                  ? selectedChat?.participants + " Participants"
                  : "Group Chat"
                : "Personal Chat"
            }}
          </span>
        </div>
      </div>

      <div class="chat-messages">
        <template v-for="(item, idx) in groupedMessages" :key="idx">
          <div v-if="item.type === 'date'" class="date-divider">
            <span>{{ item.label }}</span>
          </div>

          <div
            v-else-if="item.type === 'new-message'"
            class="new-message-divider"
          >
            <span>New Messages</span>
          </div>

          <div
            v-else
            class="message-wrapper"
            :class="item.isMe ? 'my-message-wrapper' : 'other-message-wrapper'"
          >
            <span
              v-if="
                selectedChat?.type === 'group' &&
                !item.isMe &&
                shouldShowSenderName(idx)
              "
              class="sender-name-above"
              :style="{ color: getSenderNameColor(item.sender) }"
            >
              {{ item.sender }}
            </span>

            <div
              class="message-bubble-wrapper"
              :class="{ 'is-me': item.isMe, 'is-other': !item.isMe }"
            >
              <button
                v-if="item.isMe"
                class="message-menu-btn"
                @click.stop="openMessageMenu(idx)"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none">
                  <circle cx="12" cy="5" r="2" fill="currentColor" />
                  <circle cx="12" cy="12" r="2" fill="currentColor" />
                  <circle cx="12" cy="19" r="2" fill="currentColor" />
                </svg>
              </button>

              <div class="message-bubble">
                <div class="bubble-content" :style="getBubbleStyle(item)">
                  <p class="bubble-text">{{ item.text }}</p>
                  <span class="bubble-time">{{ item.time }}</span>
                </div>
              </div>

              <button
                v-if="!item.isMe"
                class="message-menu-btn"
                @click.stop="openMessageMenu(idx)"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none">
                  <circle cx="12" cy="5" r="2" fill="currentColor" />
                  <circle cx="12" cy="12" r="2" fill="currentColor" />
                  <circle cx="12" cy="19" r="2" fill="currentColor" />
                </svg>
              </button>

              <div
                v-if="showMenuForMessage === idx"
                class="message-popup-menu"
                :class="{ 'menu-right': item.isMe, 'menu-left': !item.isMe }"
              >
                <template v-if="item.isMe">
                  <button class="menu-item" @click="editMessage(idx)">
                    Edit
                  </button>
                  <button class="menu-item" @click="deleteMessage(idx)">
                    Delete
                  </button>
                </template>
                <template v-else>
                  <button class="menu-item" @click="deleteOtherMessage(idx)">
                    Delete
                  </button>
                </template>
              </div>
            </div>
          </div>
        </template>
      </div>

      <div
        v-if="showConnectingStatus && selectedChat?.id === 5"
        class="connecting-status"
      >
        <div class="status-icon">
          <svg
            width="24"
            height="24"
            viewBox="0 0 24 24"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
          >
            <circle
              cx="12"
              cy="12"
              r="10"
              stroke="#2F80ED"
              stroke-width="1.5"
              fill="none"
            />
            <path
              d="M12 6V12L16 14"
              stroke="#2F80ED"
              stroke-width="1.5"
              stroke-linecap="round"
            />
          </svg>
        </div>
        <div class="status-text">{{ statusMessage }}</div>
      </div>

      <div class="chat-input-wrapper">
        <div class="chat-input-box">
          <input
            type="text"
            v-model="newMessage"
            placeholder="Type a message..."
            @keyup.enter="sendMessage"
            class="chat-input"
          />
          <button class="send-btn" @click="sendMessage">Send</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from "vue";

const messages = ref([
  {
    id: 1,
    type: "group",
    title: "109220-Naturalization",
    timestamp: "01/01/2021 19:10",
    sender: "Cameron Philips :",
    preview: "Please check this out!",
    unread: true,
  },
  {
    id: 2,
    type: "group",
    title:
      "Jeannette Moraima Guaman Chamba (Hutto I-589) [ Hutto Follow Up - Brief Service ]",
    timestamp: "02/06/2021 10:45",
    sender: "Ellen :",
    preview: "Hey, please read.",
    unread: false,
  },
  {
    id: 3,
    type: "group",
    title: "8405-Diana SALAZAR MUNGUIA",
    timestamp: "01/06/2021 12:19",
    sender: "Cameron Philips :",
    preview:
      "I understand your initial concerns and thats very valid, Elizabeth. But you ...",
    participants: 3,
    unread: false,
  },
  {
    id: 4,
    type: "group",
    title: "I-589 - AMARKHIL, Obaidullah [Affirmative Filling with ZHN]",
    timestamp: "09/06/2021 19:32",
    sender: "Obaidullah Amarkhil :",
    preview: "Morning. I'll try to do them. Thanks",
    participants: 3,
    unread: true,
  },
  {
    id: 5,
    type: "personal",
    title: "FastVisa Support",
    timestamp: "01/06/2021 12:19",
    sender: "FastVisa Support",
    preview: "Hey there! Welcome to your inbox.",
    unread: false,
  },
]);

const chatData = {
  1: [
    {
      text: "Please check this out!",
      time: "19:10",
      date: "2024-06-01",
      sender: "Cameron Philips",
      isMe: false,
    },
  ],
  2: [
    {
      text: "Hey, please read.",
      time: "10:45",
      date: "2024-06-02",
      sender: "Ellen",
      isMe: false,
    },
  ],
  3: [
    {
      text: "I understand your initial concerns and thats very valid, Elizabeth. But you need to finish your task first.",
      time: "12:19",
      date: "2024-06-01",
      sender: "Cameron Philips",
      isMe: false,
    },
  ],
  4: [
    {
      text: "Just Fill me in for his updates yea?",
      time: "19:32",
      date: "2024-06-08",
      sender: "Mary Hilda",
      isMe: false,
    },
    {
      text: "No worrries. It will be completed ASAP. I've asked him yesterday.",
      time: "19:32",
      date: "2024-06-08",
      sender: "You",
      isMe: true,
    },
    {
      text: "Hello Obaidullah, I will be your case advisor for case #029290. I have assigned some homework for you to fill. Please keep up with the due dates. Should you have any questions, you can message me anytime. Thanks.",
      time: "19:32",
      date: "2024-06-09",
      sender: "Mary Hilda",
      isMe: false,
    },
    {
      text: "Please contact Mary for questions regarding the case because she will be managing your forms from now on! Thanks Mary.",
      time: "19:35",
      date: "2024-06-09",
      sender: "You",
      isMe: true,
    },
    {
      text: "Sure thing, Claren.",
      time: "19:32",
      date: "2024-06-09",
      sender: "Mary Hilda",
      isMe: false,
    },
    {
      text: "Morning. I'll try to do them. Thanks",
      time: "19:32",
      date: "2024-06-09",
      sender: "Obaidullah Amarkhil",
      isMe: false,
    },
  ],
  5: [
    {
      text: "Hey there! Welcome to your inbox! Contact us for more information and help about anything! We'll send you a response as soon as possible",
      time: "12:19",
      date: "2024-06-01",
      sender: "FastVisa Support",
      isMe: false,
    },
    {
      text: "Hi, I need help with something, can you help me?",
      time: "12:20",
      date: "2024-06-01",
      sender: "You",
      isMe: true,
    },
  ],
};

const getBubbleStyle = (msg) => {
  if (msg.isMe) {
    return { backgroundColor: "#EEDCFF", color: "white" };
  }
  if (selectedChat.value?.type === "group") {
    const colors = {
      "Mary Hilda": "#FCEED3",
      "Cameron Philips": "#E8FDE8",
      Ellen: "#FDE8E8",
      "Obaidullah Amarkhil": "#D2F2EA",
    };
    return { backgroundColor: colors[msg.sender] || "#F8F8F8", color: "#333" };
  }
  return { backgroundColor: "#F8F8F8", color: "#333" };
};

const getSenderNameColor = (sender) => {
  const colors = {
    "Mary Hilda": "#D4A373",
    "Cameron Philips": "#2E8B57",
    Ellen: "#E76F51",
    "Obaidullah Amarkhil": "#43B78D",
  };
  return colors[sender] || "#F8F8F8";
};

const showMenuForMessage = ref(null);
const showChatDetail = ref(false);
const selectedChat = ref(null);
const chatMessages = ref([]);
const newMessage = ref("");

const openChatDetail = (chat) => {
  const index = messages.value.findIndex((m) => m.id === chat.id);
  if (index !== -1 && messages.value[index].unread) {
    messages.value[index].unread = false;
  }

  selectedChat.value = chat;
  chatMessages.value = [...(chatData[chat.id] || [])];
  showChatDetail.value = true;

  scrollToBottom();
};

const goBack = () => {
  showChatDetail.value = false;
  selectedChat.value = null;
  chatMessages.value = [];
  newMessage.value = "";
};

const sendMessage = () => {
  if (newMessage.value.trim() === "") return;

  const now = new Date();
  const time = `${now.getHours()}:${now
    .getMinutes()
    .toString()
    .padStart(2, "0")}`;
  const date = now.toISOString().split("T")[0];

  chatMessages.value.push({
    text: newMessage.value,
    time: time,
    date: date,
    sender: "You",
    isMe: true,
  });

  if (selectedChat.value) {
    if (!chatData[selectedChat.value.id]) {
      chatData[selectedChat.value.id] = [];
    }
    chatData[selectedChat.value.id].push({
      text: newMessage.value,
      time: time,
      date: date,
      sender: "You",
      isMe: true,
    });
  }

  newMessage.value = "";

  scrollToBottom();
};

const formatDateLabel = (dateStr) => {
  if (!dateStr) return "";
  const today = new Date().toISOString().split("T")[0];
  const date = new Date(dateStr);
  const options = { year: "numeric", month: "long", day: "numeric" };
  const formatted = date.toLocaleDateString("en-US", options);

  if (dateStr === today) {
    return `Today, ${formatted}`;
  }
  return formatted;
};

const shouldShowSenderName = (index) => {
  if (index === 0) return true;
  const currentItem = chatMessages.value[index];
  const prevItem = chatMessages.value[index - 1];
  if (!currentItem || !prevItem) return true;
  return prevItem.sender !== currentItem.sender;
};

const groupedMessages = computed(() => {
  if (!chatMessages.value.length) return [];

  const result = [];
  let lastDate = null;
  let newMessagesAdded = false;

  for (let i = 0; i < chatMessages.value.length; i++) {
    const msg = chatMessages.value[i];
    const currentDate = msg.date;

    if (currentDate !== lastDate) {
      result.push({
        type: "date",
        label: formatDateLabel(currentDate),
      });
      lastDate = currentDate;
      newMessagesAdded = false;
    }

    if (!newMessagesAdded && i === 5 && !msg.isMe) {
      result.push({
        type: "new-message",
      });
      newMessagesAdded = true;
    }

    result.push({ ...msg });
  }

  return result;
});

const openMessageMenu = (index) => {
  showMenuForMessage.value = showMenuForMessage.value === index ? null : index;
};

const editMessage = (index) => {
  const message = chatMessages.value[index];
  const newText = prompt("Edit message:", message.text);
  if (newText && newText.trim()) {
    chatMessages.value[index].text = newText.trim();

    if (selectedChat.value && chatData[selectedChat.value.id]) {
      const originalIndex = chatData[selectedChat.value.id].findIndex(
        (m) =>
          m.text === message.text &&
          m.time === message.time &&
          m.sender === message.sender
      );
      if (originalIndex !== -1) {
        chatData[selectedChat.value.id][originalIndex].text = newText.trim();
      }
    }
  }
  showMenuForMessage.value = null;
};

const deleteMessage = (index) => {
  if (confirm("Are you sure you want to delete this message?")) {
    const deletedMessage = chatMessages.value[index];
    chatMessages.value.splice(index, 1);

    if (selectedChat.value && chatData[selectedChat.value.id]) {
      const originalIndex = chatData[selectedChat.value.id].findIndex(
        (m) =>
          m.text === deletedMessage.text &&
          m.time === deletedMessage.time &&
          m.sender === deletedMessage.sender
      );
      if (originalIndex !== -1) {
        chatData[selectedChat.value.id].splice(originalIndex, 1);
      }
    }
  }
  showMenuForMessage.value = null;
};

const deleteOtherMessage = (index) => {
  if (confirm("Hapus pesan ini dari tampilan Anda?")) {
    chatMessages.value.splice(index, 1);
  }
  showMenuForMessage.value = null;
};

const scrollToBottom = () => {
  setTimeout(() => {
    const messagesContainer = document.querySelector(".chat-messages");
    if (messagesContainer) {
      messagesContainer.scrollTop = messagesContainer.scrollHeight;
    }
  }, 100);
};

const showConnectingStatus = ref(true);
const statusMessage = ref(
  "Please wait while we connect you with one of our team ..."
);

const handleClickOutside = (e) => {
  const isClickInsideMenu = e.target.closest(".message-popup-menu");
  const isClickOnButton = e.target.closest(".message-menu-btn");

  if (!isClickInsideMenu && !isClickOnButton) {
    showMenuForMessage.value = null;
  }
};

onMounted(() => {
  document.addEventListener("click", handleClickOutside);
});

onBeforeUnmount(() => {
  document.removeEventListener("click", handleClickOutside);
});
</script>

<style scoped>
.search-wrapper {
  margin-bottom: 20px;
  border-bottom: 1px solid #e9ecef;
  padding-bottom: 16px;
}

.search-box {
  display: flex;
  align-items: center;
  gap: 8px;
  background: #f5f5f5;
  padding: 8px 16px;
  border-radius: 8px;
}

.search-icon-inline {
  font-size: 18px;
  color: #adb5bd;
}

.search-input {
  border: none;
  background: transparent;
  flex: 1;
  outline: none;
  font-size: 14px;
}

.search-input::placeholder {
  color: #adb5bd;
}

.message-list {
  display: flex;
  flex-direction: column;
}

.message-item {
  display: flex;
  gap: 12px;
  padding: 12px 0;
}

.profile-photo {
  flex-shrink: 0;
  position: relative;
  width: 50px;
  height: 50px;
}

.personal-avatar {
  width: 48px;
  height: 48px;
  background: #2f80ed;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.personal-avatar i {
  font-size: 28px;
  color: white;
}

.group-avatars {
  position: relative;
  width: 48px;
  height: 48px;
}

.avatar-back {
  position: absolute;
  top: 0;
  left: 0;
  width: 32px;
  height: 32px;
  background: #adb5bd;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1;
}

.avatar-back i {
  font-size: 18px;
  color: white;
}

.avatar-front {
  position: absolute;
  bottom: 0;
  right: 0;
  width: 32px;
  height: 32px;
  background: #2f80ed;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2;
  border: 2px solid white;
}

.avatar-front i {
  font-size: 18px;
  color: white;
}

.message-content {
  flex: 1;
  min-width: 0;
}

.message-header {
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 0;
}

.title-time {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 8px;
  width: 100%;
}

.title {
  font-weight: 600;
  color: #2f80ed;
  font-size: 14px;
  flex: 1;
  word-break: break-word;
  white-space: normal;
  line-height: 1.4;
}

.sender-time {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 8px;
  min-width: 0;
  width: 100%;
}

.sender-name-large {
  font-weight: 600;
  font-size: 14px;
  color: #2f80ed;
}

.message-item.unread {
  background: #f0f7ff;
  border-radius: 12px;
}

.unread-text {
  font-weight: 700 !important;
  color: #1a1a1a !important;
}

.timestamp-wrapper {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-shrink: 0;
}

.unread-dot {
  width: 8px;
  height: 8px;
  background-color: #ff4444;
  border-radius: 50%;
  display: inline-block;
  flex-shrink: 0;
}

.timestamp {
  font-size: 11px;
  color: #adb5bd;
  flex-shrink: 0;
  white-space: nowrap;
  margin-top: 2px;
}

.sender-name {
  font-weight: 500;
  color: #333;
  font-size: 13px;
  margin-bottom: 2px;
}

.message-preview {
  color: #4f4f4f;
  font-size: 13px;
  line-height: 1.4;
  word-break: break-word;
  white-space: normal;
}

.message-preview-full {
  color: #4f4f4f;
  font-size: 13px;
}

.message-divider {
  margin: 0;
  border-color: #e9ecef;
}

.chat-detail {
  display: flex;
  flex-direction: column;
  height: 70vh;
  max-height: 600px;
}

.chat-header {
  display: flex;
  align-items: center;
  gap: 16px;
  padding-bottom: 16px;
  border-bottom: 1px solid #e9ecef;
  margin-bottom: 16px;
}

.back-btn {
  background: none;
  border: none;
  font-size: 14px;
  color: #1c1c1c;
  cursor: pointer;
  padding: 8px 12px;
  border-radius: 8px;
  transition: background 0.2s;
}

.back-btn:hover {
  background: #f0f0f0;
}

.chat-header-info {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
}

.chat-header-text h3 {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: #2f80ed;
}

.chat-header-text span {
  font-size: 12px;
  color: #adb5bd;
}

.chat-messages {
  flex: 1;
  overflow-y: auto;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 8px;
  max-height: calc(70vh - 120px);
}

.message-wrapper {
  display: flex;
  flex-direction: column;
  max-width: 70%;
}

.my-message-wrapper {
  align-self: flex-end;
}

.other-message-wrapper {
  align-self: flex-start;
}

.sender-name-above {
  font-size: 13px;
  font-weight: 600;
  margin-bottom: 4px;
  margin-left: 8px;
}

.message-bubble {
  display: flex;
  flex-direction: column;
}

.bubble-content {
  padding: 10px 14px;
  border-radius: 18px;
  position: relative;
}

.bubble-text {
  margin: 0;
  font-size: 14px;
  line-height: 1.4;
  word-break: break-word;
  color: #4f4f4f;
}

.bubble-time {
  font-size: 10px;
  opacity: 0.7;
  display: block;
  margin-top: 4px;
  text-align: right;
  color: #4f4f4f;
}

.chat-input-wrapper {
  margin-top: 16px;
  padding-top: 16px;
  border-top: 1px solid #e9ecef;
}

.chat-input-box {
  display: flex;
  gap: 12px;
  align-items: center;
}

.chat-input {
  flex: 1;
  padding: 12px 16px;
  border: 1px solid #e9ecef;
  border-radius: 5px;
  outline: none;
  font-size: 14px;
}

.chat-input:focus {
  border-color: #2f80ed;
}

.send-btn {
  background: #2f80ed;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.2s;
}

.send-btn:hover {
  background: #1e6bc7;
}

.date-divider {
  text-align: center;
  margin: 0;
  position: relative;
}

.date-divider::before {
  content: "";
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 1px;
  background: #e9ecef;
  z-index: 0;
}

.date-divider span {
  background: white;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 11px;
  color: #6c757d;
  display: inline-block;
  position: relative;
  z-index: 1;
}

.new-message-divider {
  text-align: center;
  margin: 16px 0;
  position: relative;
}

.new-message-divider::before {
  content: "";
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 1px;
  background: #ff4444;
  z-index: 0;
}

.new-message-divider span {
  background: white;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 11px;
  color: #ff4444;
  font-weight: 600;
  position: relative;
  z-index: 1;
  border: 1px solid #ff4444;
}

.message-bubble-wrapper {
  display: flex;
  align-items: flex-end;
  gap: 8px;
  position: relative;
}

.message-bubble-wrapper.is-me {
  flex-direction: row;
  justify-content: flex-start;
}

.message-bubble-wrapper.is-other {
  flex-direction: row;
  justify-content: flex-end;
}

.message-menu-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  color: #adb5bd;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.2s;
  border-radius: 50%;
  flex-shrink: 0;
}

.message-bubble-wrapper:hover .message-menu-btn {
  opacity: 1;
}

.message-menu-btn:hover {
  background: #f0f0f0;
  color: #333;
}

.message-popup-menu {
  position: absolute;
  top: 100%;
  margin-top: 8px;
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  z-index: 1000;
  min-width: 120px;
  animation: menuFadeIn 0.15s ease;
}

.message-popup-menu.menu-right {
  left: 0;
  right: auto;
}

.message-popup-menu.menu-left {
  right: 0;
  left: auto;
}

.message-popup-menu.menu-right::after {
  content: "";
  position: absolute;
  bottom: 100%;
  left: 8px;
  border-width: 6px;
  border-style: solid;
  border-color: transparent transparent white transparent;
}

.message-popup-menu.menu-left::after {
  content: "";
  position: absolute;
  bottom: 100%;
  right: 8px;
  border-width: 6px;
  border-style: solid;
  border-color: transparent transparent white transparent;
}

@keyframes menuFadeIn {
  from {
    opacity: 0;
    transform: scale(0.95);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.menu-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 16px;
  width: 100%;
  border: none;
  background: white;
  cursor: pointer;
  font-size: 13px;
  color: #333;
  text-align: left;
  transition: background 0.2s;
}

.menu-item:hover {
  background: #f5f5f5;
}

.menu-item:first-child {
  border-bottom: 1px solid #e9ecef;
}

.connecting-status {
  display: flex;
  flex-direction: row;
  align-items: center;
  padding: 10px;
  gap: 11px;
  background: #e9f3ff;
  border-radius: 5px;
}

.status-icon {
  width: 34px;
  height: 34px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.status-text {
  font-size: 12px;
  color: #4f4f4f;
  line-height: 1.4;
  flex: 1;
}
</style>
