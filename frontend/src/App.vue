<template>
  <div
    class="h-[100dvh] max-h-[100dvh] min-h-0 overflow-hidden bg-gradient-to-br from-slate-950 via-slate-900 to-slate-950 text-white">
    <div class="mx-auto flex h-full max-w-7xl flex-col px-2 py-2 sm:px-4 sm:py-5">
      <header
        class="mb-2 flex flex-shrink-0 items-center justify-between rounded-2xl border border-white/10 bg-white/10 px-4 py-3 shadow-2xl backdrop-blur-xl sm:mb-5 sm:rounded-3xl sm:px-6 sm:py-4">
        <div class="flex items-center gap-2">
          <span class="inline-block h-3 w-3 animate-pulse rounded-full bg-blue-500"></span>
          <span class="text-sm font-medium text-slate-300">Ar AI</span>
        </div>

        <div class="flex items-center gap-2 sm:gap-3">
          <button type="button" @click="createNewConversation" :disabled="isCreatingConversation"
            class="flex items-center gap-2 rounded-2xl border border-blue-500/20 bg-blue-500/10 px-3 py-2 text-sm text-blue-300 transition hover:bg-blue-500/20 disabled:cursor-not-allowed disabled:opacity-60 sm:px-4">
            <i v-if="!isCreatingConversation" class="fa-solid fa-plus"></i>
            <i v-else class="fa-solid fa-spinner animate-spin"></i>
            <span class="hidden sm:inline">New Chat</span>
          </button>

          <!-- Mobile: Recent chats drawer toggle -->
          <button type="button" @click="isSidebarOpen = true"
            class="flex h-9 w-9 items-center justify-center rounded-2xl border border-white/10 bg-white/10 text-slate-200 transition hover:bg-white/20 lg:hidden"
            title="Recent chats">
            <i class="fa-solid fa-bars"></i>
          </button>
        </div>
      </header>

      <main class="flex min-h-0 flex-1 gap-6 lg:grid lg:grid-cols-4">
        <section
          class="flex h-full min-h-0 w-full min-w-0 flex-1 flex-col overflow-hidden rounded-2xl border border-white/10 bg-white/10 shadow-2xl backdrop-blur-xl sm:rounded-3xl lg:col-span-3">
          <div class="flex flex-shrink-0 items-center justify-between gap-3 border-b border-white/10 px-4 py-3 sm:px-6 sm:py-4">
            <div class="min-w-0">
              <h2 class="truncate text-base font-semibold sm:text-lg">
                <i class="fa-solid fa-comments mr-2 text-blue-400"></i>
                {{ activeConversationTitle }}
              </h2>
              <p class="hidden truncate text-xs text-slate-400 sm:block">
                Conversation ID:
                <span v-if="activeConversationId">{{ activeConversationId }}</span>
                <span v-else>Not selected</span>
              </p>
            </div>

            <div class="flex flex-shrink-0 items-center gap-2 sm:gap-3">
              <button v-if="activeConversationId && conversations.length > 0" type="button"
                @click="deleteActiveConversation"
                class="rounded-full border border-red-500/20 bg-red-500/10 px-3 py-1 text-xs text-red-300 transition hover:bg-red-500/20">
                <i class="fa-solid fa-trash sm:mr-1"></i>
                <span class="hidden sm:inline">Delete</span>
              </button>

              <div
                class="hidden rounded-full border border-emerald-500/20 bg-emerald-500/10 px-3 py-1 text-xs text-emerald-300 sm:block">
                <i class="fa-solid fa-circle mr-1 text-[8px]"></i>
                Online
              </div>
            </div>
          </div>

          <div ref="chatBody" @click="handleChatMarkdownClick"
            class="custom-scrollbar min-h-0 flex-1 space-y-5 overflow-y-auto overflow-x-hidden px-3 py-4 sm:space-y-6 sm:px-6 sm:py-6">
            <div v-if="messages.length === 0 && !isLoadingHistory"
              class="flex h-full flex-col items-center justify-center px-4 text-center">
              <div
                class="mb-4 flex h-16 w-16 items-center justify-center rounded-3xl border border-blue-400/20 bg-blue-600/20 sm:h-20 sm:w-20">
                <i class="fa-solid fa-robot text-3xl text-blue-300 sm:text-4xl"></i>
              </div>

              <h3 class="text-lg font-semibold sm:text-xl">
                Start this conversation
              </h3>

              <p class="mt-2 max-w-md text-sm text-slate-400">
                Send a message or upload an image. This conversation will be saved separately.
              </p>
            </div>

            <div v-if="isLoadingHistory" class="flex h-full items-center justify-center text-slate-400">
              <i class="fa-solid fa-spinner animate-spin mr-2"></i>
              Loading conversation...
            </div>

            <template v-for="message in messages" :key="message.id">
              <div v-if="message.role === 'user'" class="flex justify-end">
                <div class="min-w-0 max-w-[90%] sm:max-w-[78%]">
                  <div class="mb-2 flex items-center justify-end gap-2 text-xs text-slate-400">
                    <span>You</span>
                    <div class="flex h-7 w-7 items-center justify-center rounded-full bg-blue-600">
                      <i class="fa-solid fa-user text-xs"></i>
                    </div>
                  </div>

                  <div class="min-w-0 rounded-3xl rounded-tr-md bg-blue-600 px-4 py-3 shadow-lg shadow-blue-600/20 sm:px-5 sm:py-4">
                    <div class="chat-markdown chat-markdown-user" v-html="renderMarkdown(message.text)"></div>

                    <img v-if="message.imagePreview" :src="message.imagePreview"
                      class="mt-4 max-h-64 max-w-full rounded-2xl border border-white/20 shadow-lg" />

                    <div class="mt-3 text-right text-[11px] text-blue-100/80">
                      <i class="fa-regular fa-clock mr-1"></i>
                      {{ message.time }}
                    </div>
                  </div>
                </div>
              </div>

              <div v-else class="flex justify-start">
                <div class="min-w-0 max-w-[95%] sm:max-w-[78%]">
                  <div class="mb-2 flex items-center gap-2 text-xs text-slate-400">
                    <div class="flex h-7 w-7 items-center justify-center rounded-full bg-slate-700">
                      <i class="fa-solid fa-robot text-xs text-blue-300"></i>
                    </div>
                    <span>Ar AI</span>
                  </div>

                  <div class="min-w-0 rounded-3xl rounded-tl-md border border-white/10 bg-slate-800/90 px-4 py-3 shadow-xl sm:px-5 sm:py-4">
                    <div class="chat-markdown" v-html="renderMarkdown(message.text)"></div>

                    <a v-if="message.generatedImagePath" :href="message.generatedImagePath"
                      :download="getGeneratedImageFileName(message.generatedImagePath)"
                      class="mt-4 inline-flex items-center gap-2 rounded-2xl border border-emerald-500/20 bg-emerald-500/10 px-4 py-2 text-sm font-semibold text-emerald-300 transition hover:bg-emerald-500/20">
                      <i class="fa-solid fa-download"></i>
                      Download Image
                    </a>

                    <div class="mt-3 text-[11px] text-slate-500">
                      <i class="fa-regular fa-clock mr-1"></i>
                      {{ message.time }}
                    </div>
                  </div>
                </div>
              </div>
            </template>

            <div v-if="isSending" class="flex justify-start">
              <div class="rounded-3xl rounded-tl-md border border-white/10 bg-slate-800/90 px-5 py-4">
                <div class="flex items-center gap-2 text-slate-300">
                  <span class="h-2 w-2 animate-bounce rounded-full bg-blue-400"></span>
                  <span class="h-2 w-2 animate-bounce rounded-full bg-blue-400 [animation-delay:0.15s]"></span>
                  <span class="h-2 w-2 animate-bounce rounded-full bg-blue-400 [animation-delay:0.3s]"></span>
                  <span class="ml-2 text-sm">AI is thinking...</span>
                </div>
              </div>
            </div>
          </div>

          <div class="flex-shrink-0 border-t border-white/10 bg-slate-950/50 px-3 py-3 pb-[max(0.75rem,env(safe-area-inset-bottom))] sm:px-5 sm:py-4">
            <div v-if="errorMessage"
              class="mb-3 rounded-2xl border border-red-500/20 bg-red-500/10 px-4 py-3 text-sm text-red-300">
              {{ errorMessage }}
            </div>

            <form @submit.prevent="sendMessage">
              <textarea v-model="messageText" rows="2"
                class="w-full resize-none rounded-2xl border border-white/10 bg-white/10 px-4 py-3 text-base text-slate-100 placeholder:text-slate-500 focus:outline-none focus:ring-2 focus:ring-blue-500 sm:text-sm"
                placeholder="Type your message..."></textarea>

              <div class="mt-2 flex items-center gap-2 sm:gap-3">
                <label
                  class="min-w-0 flex-1 cursor-pointer truncate rounded-2xl border border-white/10 bg-white/10 px-4 py-2.5 text-sm text-slate-300 transition hover:bg-white/15">
                  <i class="fa-solid fa-image mr-2 text-blue-300"></i>
                  <span>{{ selectedFileName }}</span>
                  <input ref="fileInput" type="file" accept="image/*" class="hidden" @change="handleFileChange" />
                </label>

                <button type="submit" :disabled="isSending || !activeConversationId"
                  class="flex-shrink-0 rounded-2xl bg-blue-600 px-4 py-2.5 text-sm font-semibold shadow-lg shadow-blue-600/30 transition hover:bg-blue-700 disabled:cursor-not-allowed disabled:opacity-60 sm:px-6">
                  <span v-if="!isSending">
                    <span class="hidden sm:inline">Send</span>
                    <i class="fa-solid fa-paper-plane sm:ml-2"></i>
                  </span>
                  <span v-else>
                    <span class="hidden sm:inline">Sending</span>
                    <i class="fa-solid fa-spinner animate-spin sm:ml-2"></i>
                  </span>
                </button>
              </div>
            </form>
          </div>
        </section>

        <!-- Mobile backdrop -->
        <div v-if="isSidebarOpen" @click="isSidebarOpen = false"
          class="fixed inset-0 z-40 bg-black/60 backdrop-blur-sm lg:hidden"></div>

        <aside
          class="fixed inset-y-0 right-0 z-50 flex h-[100dvh] w-[85%] max-w-sm min-h-0 flex-col overflow-hidden bg-slate-950/95 p-3 transition-transform duration-300 lg:static lg:z-auto lg:h-full lg:w-auto lg:max-w-none lg:translate-x-0 lg:bg-transparent lg:p-0 lg:col-span-1"
          :class="isSidebarOpen ? 'translate-x-0' : 'translate-x-full'">
          <div class="mb-3 flex items-center justify-between lg:hidden">
            <span class="text-sm font-semibold text-slate-300">Menu</span>
            <button type="button" @click="isSidebarOpen = false"
              class="flex h-9 w-9 items-center justify-center rounded-2xl border border-white/10 bg-white/10 text-slate-200">
              <i class="fa-solid fa-xmark"></i>
            </button>
          </div>

          <div class="custom-scrollbar min-h-0 flex-1 space-y-5 overflow-y-auto">
            <div class="rounded-3xl border border-white/10 bg-white/10 p-5 shadow-2xl backdrop-blur-xl">
              <div class="mb-4 flex items-center justify-between gap-3">
                <h2 class="text-sm font-bold uppercase tracking-wider text-slate-400">
                  <i class="fa-solid fa-history mr-2 text-blue-400"></i>
                  Recent Chats
                </h2>

                <button type="button" @click="loadConversations(false)"
                  class="text-xs text-blue-300 hover:text-blue-200" title="Refresh">
                  <i class="fa-solid fa-rotate-right"></i>
                </button>
              </div>

              <div v-if="isLoadingConversations" class="py-4 text-center text-xs text-slate-400">
                <i class="fa-solid fa-spinner animate-spin mr-2"></i>
                Loading chats...
              </div>

              <div v-else-if="conversations.length === 0"
                class="rounded-xl border border-dashed border-white/5 py-2 text-center text-xs text-slate-500">
                No recent conversations
              </div>

              <div v-else class="space-y-2">
                <div v-for="conversation in conversations" :key="conversation.id"
                  class="group flex items-stretch gap-2">
                  <button @click="selectConversation(conversation)"
                    class="flex min-w-0 flex-1 items-center gap-2 rounded-xl border px-3 py-2.5 text-left text-xs transition"
                    :class="conversation.id === activeConversationId
                      ? 'bg-blue-500/15 border-blue-500/30'
                      : 'bg-white/5 hover:bg-white/10 border-white/5'">
                    <i class="fa-regular fa-message text-sm"
                      :class="conversation.id === activeConversationId ? 'text-blue-300' : 'text-slate-400'"></i>

                    <div class="min-w-0 flex-1 truncate">
                      <p class="truncate font-medium text-slate-200">{{ conversation.title }}</p>
                      <span class="block truncate text-[10px] text-slate-500">
                        {{ conversation.lastMessage || 'No messages yet' }}
                      </span>
                      <span class="text-[10px] text-slate-600">{{ formatTime(conversation.updatedAt) }}</span>
                    </div>
                  </button>

                  <button type="button" @click.stop="deleteConversation(conversation)"
                    class="flex w-10 flex-shrink-0 items-center justify-center rounded-xl border border-red-500/20 bg-red-500/10 text-red-300 transition hover:bg-red-500/20"
                    title="Delete conversation">
                    <i class="fa-solid fa-trash text-xs"></i>
                  </button>
                </div>
              </div>
            </div>

            <div class="rounded-3xl border border-white/10 bg-white/10 p-5 shadow-2xl backdrop-blur-xl">
              <h2 class="mb-2 text-sm font-bold uppercase tracking-wider text-slate-400">
                <i class="fa-solid fa-server mr-2 text-blue-300"></i>
                System Architecture
              </h2>

              <div class="mt-3 space-y-1 text-xs text-slate-400">
                <p><span class="font-medium text-slate-300">Backend:</span> ASP.NET Core API</p>
                <p><span class="font-medium text-slate-300">Database:</span> PostgreSQL</p>
                <p><span class="font-medium text-slate-300">Text AI:</span> Multi-provider fallback</p>
                <p><span class="font-medium text-slate-300">Vision AI:</span> Engine Based Models (Limited)</p>
                <p><span class="font-medium text-slate-300">Chats:</span> Conversation-based</p>
              </div>
            </div>
          </div>
        </aside>
      </main>
    </div>
  </div>
</template>